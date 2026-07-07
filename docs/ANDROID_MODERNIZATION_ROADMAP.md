# MGit Android Modernization Roadmap

Goal: produce a version of MGit that **installs and runs correctly on current Android releases**
(Android 12 through 16), can be kept releasable going forward, and fixes the class of storage
failures that make the app unusable for many users on Android 11+.

Status of this document: planning. Written against `master` at v1.7.0 (`versionCode 240`).

---

## 1. Where the app stands today

| Area | Current state | Problem |
|------|---------------|---------|
| `compileSdk` / `targetSdk` | 31 (Android 12) | Play Store requires targetSdk 35 for updates; OS warns on install; new storage/permission behavior never adopted |
| `minSdk` | 21 | Fine — no change required |
| Build stack | Gradle 7.0.2, AGP 7.0.4, Kotlin 1.5.31 | Won't build with a modern JDK/IDE; blocks every other change |
| Kotlin plugins | `kotlin-android-extensions` (synthetics), `kapt` | Extensions plugin was removed in Kotlin 1.8 — hard blocker for Kotlin upgrade |
| Git engine | JGit **3.7.1 (April 2015)** | 10+ years old: no protocol v2, known clone/pack bugs (upstream #714, #722, #732), long-unpatched CVEs |
| SSH | `com.github.mwiede:jsch:0.2.0` | Works, but pre-dates several server-side algorithm deprecations; needs routine bumps |
| TLS | Conscrypt 2.5.2 + BouncyCastle 1.70 | Sound approach; just needs version bumps |
| Storage | `MANAGE_EXTERNAL_STORAGE` + all-files-access dialog on Android 11+, `requestLegacyExternalStorage`, raw `java.io.File` everywhere | Partially done; gating logic has a hole (see §3), Play policy forbids the permission, `android/data` is unreachable on 11+ |
| Dead dependencies | universal-image-loader, secure-preferences-lib, Stetho, lifecycle-extensions | All unmaintained; some pull in insecure/obsolete code |

### A note on upstream issue #260

Upstream `maks/MGit` issue **#260** ("Enable logging about TLS errors back into logcat") is a
**closed 2018 issue** about GitHub dropping weak TLS on old Android — it is *not* a blocker for
newer Android, and the Conscrypt dependency already addresses that era of problem. The actual
critical roadblock on newer Android is **scoped storage**, tracked upstream primarily as
**#620** ("No longer recognizing untracked files", Android 12) plus the cluster **#681, #706,
#708, #713, #727** ("Operation not permitted" / files invisible / `android/data` unreachable).
This roadmap treats the storage cluster as the critical path.

---

## 2. Phase 0 — Reproducible baseline & CI

*Nothing else can be verified without this. Small, do first.*

- Document and pin the last-known-good toolchain (JDK 11, Gradle 7.0.2, AGP 7.0.4) so the
  current tree builds at all on a modern machine.
- Add a GitHub Actions workflow: assemble debug APK + run unit tests on every push/PR.
- Record a manual smoke-test script (clone via HTTPS, clone via SSH, stage, commit, push,
  pull, view diff) and run it once on emulators at API 31 and API 35/36 to capture the
  baseline set of failures. These become the regression checklist for every later phase.

**Exit criteria:** CI is green on `master`; the failure list on API 35/36 is written down.

## 3. Phase 1 — Toolchain modernization (build blockers)

*No behavior change intended; keep `targetSdk 31` during this phase so storage behavior stays fixed while the build moves.*

1. Gradle 7.0.2 → 8.x, AGP 7.0.4 → 8.x, JDK 17.
   - AGP 8 requires a `namespace` in `build.gradle` instead of `package` in the manifest.
     Careful here: the manifest package is `me.sheimi.sgit` while `applicationId` is
     `com.manichord.mgit` — the namespace must stay `me.sheimi.sgit` or every generated
     `R`/`BuildConfig` import breaks.
2. Kotlin 1.5.31 → 1.9.x (2.x once everything compiles).
   - Remove `kotlin-android-extensions`: only **one** synthetics usage exists
     (`com.manichord.mgit.dialogs.ErrorDialog`) — migrate it to view binding. No
     `@Parcelize` usages exist, so nothing else depends on the plugin.
   - Keep data binding (used by `RepoListActivity` etc.); migrate `kapt` → KSP where
     supported.
3. `compileSdk` 31 → 36; fix the deprecation fallout it surfaces.
4. Dependency housekeeping needed just to compile: replace
   `androidx.lifecycle:lifecycle-extensions:2.2.0` with `lifecycle-runtime-ktx` /
   `lifecycle-viewmodel-ktx`; drop the `kapt` lifecycle-compiler.

**Exit criteria:** CI builds with JDK 17 / AGP 8 / Kotlin ≥1.9; app behaves identically to the
Phase 0 baseline on an API 31 emulator.

## 4. Phase 2 — Storage overhaul + targetSdk 35/36 (the critical path)

This is the phase that fixes the #620-class breakage and makes the app honest on Android 11+.

### 4.1 Fix the permission-gating hole (small, high value — can ship early)

`PermissionsHelper.canReadStorage()` treats a granted `READ_EXTERNAL_STORAGE` as sufficient on
Android 11+. On Android 13+ that permission is a no-op, and even on 11/12 it does not grant
*write* access outside app-specific dirs. Result: the all-files-access dialog in
`SheimiFragmentActivity.checkAndRequestRequiredPermissions()` never appears for many users, and
MGit silently can't see files other apps (Obsidian, Markor) created — exactly the #620 report.
Fix: on API ≥ 30, only `Environment.isExternalStorageManager()` counts; otherwise prompt or
fall back to app-specific storage.

### 4.2 Storage strategy (decision)

Support two modes, chosen in settings, defaulting to (a):

- **(a) App-specific external storage** (`Context.getExternalFilesDir()`): needs **no
  permission on any Android version**, survives every future policy change, and is the only
  mode a Google Play build could ship. Downside: other apps can't see the repos (unless they
  use SAF), and files are deleted on uninstall — the UI must say so.
- **(b) Shared storage via all-files access** (`MANAGE_EXTERNAL_STORAGE`): keeps today's
  interop workflow (repo in `Documents/`, edited by other apps). Acceptable for F-Droid,
  GitHub releases, and sideloading; **prohibited by Play policy** for an app like this.

Plus a one-time **migration assistant** for existing users whose repos live in legacy paths,
and an explicit block-with-explanation for `Android/data` paths, which the OS makes
unreachable on 11+ regardless of permissions (upstream #706 — not fixable, only documentable).

### 4.3 Manifest/permission cleanup for targetSdk 35/36

- Drop `requestLegacyExternalStorage` (ignored when targeting ≥30) and cap
  `WRITE_EXTERNAL_STORAGE` with `maxSdkVersion="29"`.
- Replace `Environment.getExternalStorageDirectory()` in the three explorer activities
  (`ExploreFileActivity`, `ExploreRootDirActivity`, `ImportRepositoryActivity`) with roots
  derived from the chosen storage mode; optionally add the system SAF picker for choosing the
  repo root (upstream #717).
- Per-version checklist for the 31→35/36 bump — this app is unusually lucky:
  - `android:exported` — already set on the only intent-filtered activity. ✅
  - `PendingIntent` mutability flags, `POST_NOTIFICATIONS`, foreground-service types — **no
    notifications, PendingIntents, or services in the codebase**, nothing to do. ✅
  - Android 15/16 **edge-to-edge enforcement** — the old `AppTheme` predates insets handling;
    audit every activity for content drawing under system bars and apply
    `WindowInsets` padding (or `enableEdgeToEdge()` + fitsSystemWindows where adequate).

**Exit criteria:** targetSdk 35 (or 36), clean install + full smoke test on API 30, 33, 35,
36 emulators; a file created by another app in a shared-storage repo shows as untracked
(#620 repro fixed); migration assistant verified with a real legacy repo.

## 5. Phase 3 — Git engine & security stack

Independent of Phase 2; highest technical risk, so it gets its own phase and its own release.

1. **JGit 3.7.1 → 5.13.x** (the last line built for Java 8 — the safe target). JGit 6+
   (Java 11) and 7+ (Java 17) are *not impossible* on Android, but they raise the bar: modern
   D8/AGP 8 can consume the newer class files, yet the JDK APIs those releases lean on
   (`java.nio.file` and friends) only exist from **API 26+**, with the remainder needing core
   library desugaring — and anything JGit touches that isn't desugared fails only at runtime,
   on whichever obscure code path hits it. Upgrading to 6.x therefore implies a minSdk 21→26
   bump plus a wide test matrix, so it's staged as a follow-up after 5.13 lands (see §8).
   ~32 source files call JGit APIs; expect churn in `Repository`/`Git` builders, transport
   config, and `ProgressMonitor`. Payoff: git wire protocol v2, a decade of pack/GC/shallow-
   clone fixes (likely resolves upstream #714 "Inflater has been closed", #722 reset --hard,
   and the #732 performance report), and all intervening security fixes. Upstream closed
   #721 (JGit upgrade request) as a duplicate — this remains the community's top ask.
   - Evaluate JGit's supported SSH transport (Apache MINA sshd) vs. keeping the existing
     JSch `TransportConfigCallback`; keep JSch if MINA's Android compatibility disappoints.
2. **JSch (mwiede fork) 0.2.0 → latest 0.2.x** for current host-key and KEX algorithms
   (rsa-sha2-256/512, ed25519) — GitHub/GitLab have dropped SHA-1 ssh-rsa signatures.
3. Bump **Conscrypt** and **BouncyCastle** to current; re-verify TLS to GitHub/GitLab on
   API 21 (minSdk) since Conscrypt is what keeps old devices connecting.
4. Replace `com.scottyab:secure-preferences-lib:0.1.7` (unmaintained, obfuscation-not-
   encryption) with Android-Keystore-backed encryption for stored credentials/passphrases;
   include silent migration of existing stored secrets.

**Exit criteria:** clone/pull/push over HTTPS and SSH against github.com and gitlab.com on
API 21, 30, and 35/36 emulators; existing on-device repos open without corruption; stored
credentials survive the upgrade.

## 6. Phase 4 — Dependency hygiene & UX polish (non-blocking)

- Replace universal-image-loader (dead since 2015; used for avatars) with Coil.
- Remove Stetho (dead); update ACRA, Material Components, ConstraintLayout, etc.
- Adaptive/monochrome launcher icon (Android 13 themed icons), predictive back opt-in
  (Android 14+), per-app language support.
- Robolectric 3.5 → current, so the unit-test suite runs under the new toolchain.

## 7. Phase 5 — Release & distribution

- Version bump (suggest **1.8.0**), changelog, F-Droid metadata update; F-Droid remains the
  primary channel since mode (b) uses `MANAGE_EXTERNAL_STORAGE`.
- If Play distribution is wanted, it must be a **separate flavor** restricted to storage mode
  (a) with the permission stripped from the manifest.
- Regression matrix: API 21 (minSdk floor), 29 (legacy storage), 30/33 (scoped storage), 35,
  36; both fresh install and upgrade-from-1.7.0 paths.

---

## 8. Sequencing, risk, and issue mapping

**Order matters:** Phase 1 unblocks everything (nothing ships until it builds on a current
toolchain); Phase 2 is the user-facing roadblock and should ship as its own release before
the riskier JGit swap; Phase 3 is where regressions can corrupt user data, so it ships alone
behind the Phase 0 smoke-test matrix.

Biggest risks:
1. **JGit API churn across 10 years** (Phase 3) — mitigate by upgrading in steps
   (3.7 → 4.11 → 5.13) if a direct jump proves too noisy, and by leaning on the smoke tests.
2. **Repo migration data loss** (Phase 2) — copy-then-verify-then-delete, never move-in-place;
   prompt users to push before migrating.
3. **Namespace vs. applicationId mismatch** (Phase 1) — one-line mistake breaks every import.

Upstream issue coverage:

| Upstream issue | Phase |
|---|---|
| #620 untracked files invisible (Android 11+ scoped storage) | 2 |
| #681, #708, #713, #727 "operation not permitted" / path failures | 2 |
| #706 `android/data` unreachable | 2 (document as OS restriction) |
| #717 use system file picker | 2 (optional) / 4 |
| #714 "Inflater has been closed", #722 reset --hard, #732 slow commit | 3 |
| #721 upgrade JGit (closed as duplicate) | 3 |
| #260 TLS logging (closed, 2018) | already addressed by Conscrypt; no action |
