# SGHIR CV Studio + Admin — handover state (2 January 2027)

Everything here is the working, deployed state. Nothing in this file is aspirational.

## Where things live

| Thing | Location |
| --- | --- |
| Receiver app (CV Studio) | https://sghir-tv-config.github.io/cv-studio/SGHIR_CV_Studio_1.5.4_test.apk (versionCode 10, package `com.sghir.cvstudio.test13`, debug-signed) |
| Sender app (CV Admin) | https://sghir-tv-config.github.io/cv-studio/SGHIR_CV_Admin_1.0.3_test.apk (versionCode 4, package `com.sghir.cvadmin.dev`, debug-signed) |
| Privacy, receiver | https://sghir-tv-config.github.io/cv-studio/privacy.html |
| Privacy, admin | https://sghir-tv-config.github.io/cv-studio/privacy-admin.html |
| Sender web page (browser) | https://sghir-tv-config.github.io/cv-studio/send.html |
| Web app (CV Studio standalone) | https://sghir-tv-config.github.io/cv-studio/ |
| GitHub repo | https://github.com/sghir-tv-config/cv-studio (branch `main`, Pages from root) |
| Backend (feed + push) | Cloudflare Worker `sghir-send` (account, KV namespace and keys: private Drive copy) |
| Worker URL | https://sghir-send.ap-sghir1-6f8.workers.dev |
| Owner publish key | stored in the private Drive copy only, never in this repo (header `X-Sghir-Publisher`) |
| Namespace / app id | `<namespace>` (private Drive copy) / `cv` |

Nothing uses a third party: no ntfy, no Firebase, no ChatGPT-hosted site. The old ntfy account (`sghirpush26`) and the two `*.adaptablerice8.chatgpt.site` hosts are unused and can be deleted.

## Architecture in one paragraph

Admin writes an announcement, presses publish, the app POSTs it to the worker's `/api/v1/publish` with the owner key. The worker stores it in KV as a feed item (`f:<ns>:item:<id>`, TTL = the number of days chosen) and as a push message (`m:<ns>:cv:<time>:<id>`, TTL 48 h). The CV Studio app reads the same feed (`/api/v1/news`, format `SGHIR-CV-NEWS/1`): the bell and list update in the app, and a foreground listener turns each new item into a phone notification — heads-up for all, full-screen for `important`, plus a full-screen update notice with a Play button on next launch. A 15-minute alarm re-reads the feed so a killed service never loses a message.

## Secrets

This file is public. The worker publish key, the Cloudflare API key, the KV namespace id, the admin send code and any password live only in the private archive in his Google Drive (account ap.sghir1@gmail.com, file `SGHIR_CV_handover_2027-01-02.zip`). Read them there, never here. The KV namespace id and the account id are also in that private copy.

## Worker endpoints

- `GET /api/v1/news` — public feed. Items: `{id (uuid v4), title, body, category: info|important|update, version, days, store: 0|1, created, expires}`.
- `POST /api/v1/publish` — header `X-Sghir-Publisher`. Body `{action: publish|remove|history, id, title, body, category, version, days, store}`.
- `POST /send` — simple push (used by the browser sender page).
- `GET /listen?ns=&app=&since=` — NDJSON stream of push messages.

## Build

- JDK 17 (`/tmp/sdk/jdk-17.0.21.1+2` in the sandbox; any JDK 17 works), Android SDK 36, Gradle wrapper included in each project.
- Receiver: `cd receiver && python3 build.py` (needs `fonttools`) then `cd android && ./gradlew :app:assembleDebug :app:bundleRelease`. `build.py` reads the feed URL from `feed-url.txt` and writes `NewsAddress.java` — change it there, not in Java.
- Admin: `cd admin && python3 build.py` then `cd android && ./gradlew :app:assembleDebug`.
- Off-device tests: receiver `qa/news.py` (Playwright + Chromium, needs `CV_CHROMIUM`), `qa/FullScreenTest.java`, `qa/FreshTest.java`; admin `qa/ui.py` (Playwright).
- Both debug builds use a `.test13` / `.dev` package suffix so they install beside a Play build.

## Signing (only he can do this)

Release builds are unsigned. For Play he signs with his own upload key:
`jarsigner -keystore <his keystore> app-release.aab <alias>` or upload the AAB to Play with Play App Signing.
The debug APKs above are signed with the Android debug key and are only for testing.
`store/Sign_AAB_Windows.cmd` in the receiver project documents the Windows path.

## Pending work

1. **Acceptance test — "ركبت"**: he installed 1.5.4 and admin 1.0.3. The test he demanded: publish three real announcements a few minutes apart and watch them arrive. Nothing has been published since his last two messages (19:28 "NEW", update 1.5.7; 18:47 "Cv", info). To run it: publish three items through `/api/v1/publish` with distinct text, wait, then ask him what arrived. Delete the test items afterwards with `action: remove`.
2. **His report "LMOCHKIL f admin"** (there is a problem in the admin app) — not yet diagnosed. Next step: get one sentence on what he sees (which screen, what happens), then reproduce in `admin/qa/ui.py` before touching code.
3. Real-device notification delivery has never been observed from here. The Settings screen in the receiver answers it: "Listening now" vs "Connecting…", plus the last message received. Ask for those two facts first.

## Known limits and decisions

- `USE_FULL_SCREEN_INTENT` is declared and used only for `important`. Android 14+ may refuse it; the code checks `canUseFullScreenIntent()` and falls back to a loud heads-up. Play restricts this permission to calling/alarm apps — if Play objects, delete the permission line and nothing else breaks.
- Update announcements: the receiver now shows every update from the admin; only a genuinely newer version opens the full-screen prompt. The admin pre-fills 1.6.0 and refuses a version ≤ the current release.
- The 4-digit PIN in the admin is asked once; afterwards the app reopens with a key in the Android Keystore.
- Data: messages live 1–90 days in the feed and 48 h in the push stream. Nothing else is stored server-side.

## File map in this archive

- `receiver/` — CV Studio 1.5.4 project (feed build + notification layer, tests, APK + AAB under `store/`)
- `admin/` — SGHIR CV Admin 1.0.3 project (4-digit PIN, publishes to the worker, tests, APK under `store/`)
- `worker/worker.js` — the exact script deployed as `sghir-send`
- `sender/send.html` — the browser sender page served at `/cv-studio/send.html`
- `privacy/privacy.html`, `privacy/privacy-admin.html`
