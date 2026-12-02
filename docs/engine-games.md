# Kryptix Engine games

Open **Admin → Games → Add Game → Only on Kryptix**. External-provider integration is disabled. Enter the game name (the slug is generated automatically), bet limits and description, then select the math folder, production front-end folder and tile. Upload and Validate saves an inactive draft and starts a persistent validation job. The job continues after leaving the page and resumes after an application restart. Preview the validated build, then select Publish Game.

The math folder follows the [Engine math format](https://stake-engine.com/docs/math/math-file-format): `index.json` declares each mode's name, cost, lookup CSV and `.jsonl.zst` event book. Each CSV row contains integer ID, weight and payout. Payouts are integers in hundredths of the base amount. Event books contain `id`, `events` and a matching integer `payoutMultiplier` for every outcome. Empty lines are skipped. Weights may be zero, but each mode needs a positive total weight and weighted paying outcomes. The importer checks every payout, limits rounds to 1 MiB, accepts at most 20 modes and enforces 96.0%–96.7% RTP per mode, following the current [publishing requirements](https://stake-engine.com/docs/faq).

Select a complete static production build, with `index.html` at its root and relative asset references (for Vite, `base: './'`). Both math and front-end pickers select a complete folder in one action; uploads preserve paths beneath the selected folder. The math folder has index.json, its CSVs and event books at the root. Tiles support PNG, JPEG, WebP and AVIF. SVG is used for the Kryptix brand wordmark and favicon; game-tile uploads use the supported raster formats.

The folder uploader shows live transferred bytes and file counts, retries interrupted transfers, and lets you cancel while keeping the draft. Retrying the same selection keeps files already completed in that form. Uploads cannot queue behind a running validation job; Files & Versions follows validation automatically.

Validated and published files cannot be overwritten. Files & Versions lets an administrator upload and preview another version before switching the live front end or tile. Published math and game names are locked. Retuned math belongs in a new game. Historical versions remain available for proof and replay, and unfinished rounds retain the package they started with.

## Runtime

Every game launch shows the animated Only on Kryptix SVG brand intro inside the game area before starting the uploaded studio build. The intro stays visible for at least three seconds in every mode. The branded splash uses the same animation and timing under either operating-system motion setting. A quiet, three-second whoosh/chime follows the logo reveal. Its speaker button remembers mute preferences; direct links that need browser permission can enable sound with a click. Sound stops before the game loader and on navigation. Slow launches retain a loading indicator and failed launches offer Retry.

Launches pass `sessionID`, `rgs_url`, `lang`, `currency`, `device`, `social` and `demo` to the front end. [Engine wallet endpoints](https://stake-engine.com/docs/rgs/wallet) are available at `/wallet/authenticate`, `/wallet/balance`, `/wallet/play`, `/wallet/end-round` and `/bet/event`. Authenticate first. Amounts are integer millionths, with GC/SC represented as XGC/XSC in the RGS display protocol. Their underlying wallet currencies remain GC/SC; enabled blockchain currencies retain their configured codes. The returned bet levels and currency steps determine valid amounts. A common maximum also ensures every mode's cost and potential payout fit the API's safe integer range.

The play call debits the base amount multiplied by mode cost. Zero-payout rounds close immediately. Paying rounds remain active until end-round credits their predetermined payout. User-row locking serializes debits, credits and seed consumption. End-round is idempotent; play also accepts an optional requestID for retries. A new launch resumes the game's active round, including its currency, package and recorded animation cursor. Demo sessions have a separate balance and create no member ledger entries. Completed real rounds feed existing game history, statistics, VIP, challenges, raffles and affiliates.

Uploaded code runs in an iframe sandbox without same-origin access to the platform. Its storage/cookie fallback is private to the frame; the game cannot read the platform's authentication storage. A transport bridge adjusts the documented HTTPS RGS host to HTTP for local development and notifies the parent to refresh wallet balances. Deployed HTTPS launches use HTTPS normally. Front-end builds must bundle their assets; the frame's content policy limits network access to the local operator origin.

## Fairness

Every member/game combination has its own active and next seed commitments. Server seeds contain 32 random bytes encoded as 43 base64url characters; client seeds contain 8 base64url characters. A round uses a nonce starting at 1. The HMAC is SHA256 with the server-seed text as the key and `clientSeed:nonce` as the message. The first 16 digest bytes form an unsigned big-endian integer; its remainder modulo total weight selects the first cumulative weight greater than that remainder.

Rotation requires the previously shown next commitment and no unfinished round in that game. It reveals the old seed and resets that game's nonce. The Verify tab supports published version/mode selection, shows the selected event and weight interval, and generates independent Node.js verification code. Published lookup tables and compressed books are downloadable with SHA-256 commitments. Event books remain standard Zstandard files, composed of independently compressed frames for indexed access.

Public replays use `/bet/replay/{gameUuid}/{version}/{mode}/{event}` with the [Engine replay response](https://stake-engine.com/docs/approval-guidelines/game-replay-requirements). The host accepts `replay=true`, `version`, `mode`, `event`, `currency` and `amount`; replay launches have no member session or wagering controls. Uploaded front ends must implement their own event animations and replay UI.

The host implements compatible package and RGS contracts locally. Uploading to Kryptix does not register, submit or distribute a game through the external Engine network.

## Existing installation

`Kryptix.sln`, the application and test project names use Kryptix. Existing database storage and data-protection identities are retained so account records, wallet secrets, seed encryption and signed referral cookies remain readable. Signed tokens from the previous issuer continue to validate with the same signing key. `PersistedIdentity` contains these internal compatibility identifiers; they are not displayed as branding. Back up the database and `App_Data/engine` together. The migration does not offer a destructive downgrade of financial/version history.

Provider / Studio is required when adding an Engine game. Choose an active provider or create a studio inline. The association is saved with the game and appears in game insights and followed publisher lists; a published game keeps its provider.

## Site branding

Admin Settings controls the public site name, including headers, footer, login, exclusive-game labels and the game splash. The default logo and favicon are generated as SVG for the saved name. A custom logo URL takes precedence; clear it to use automatic branding. Saving settings refreshes the persistent shell without a document reload; navigation and returning to the tab also refresh branding. Internal project names, saved financial records and provider studio names stay independent of the public site name.
