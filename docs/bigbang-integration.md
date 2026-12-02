# BigBang integration

The previous aggregator's runtime, routes, credentials, catalog mappings, diagnostics, and tunnel helpers have been removed. Historical accounting remains in archived provider tables. Matching game records preserve saved-game links.

## Current setup

- Site: http://localhost:5041
- Admin: /admin/aggregator
- Sweet Bonanza 1000: /games/sweet-bonanza-1000
- Imported: 3,984 Core games visible to the supplied sandbox key.
- API key: encrypted with the existing application data-protection keys; never returned to the browser.
- Practice mode: enabled. Sandbox keys always force demo play, even if a client requests paid play.

BigBang Core is its in-house/emulated catalog. Premium, Enterprise, and Sports require an appropriate live key. The current account reports sandbox, USDT, suspended, and zero operator credit. Demo launch and the game-page response succeed with this key; external paid play has not been enabled or tested.

## Catalog and launch

The backend sends X-API-Key to https://api.bigbangcasino.bet/api/v1. Providers come from /categories; games are paged through /games with portrait tiles. Numeric provider game IDs are separate from platform IDs. The existing game-card, search, provider-filter, saved-game, responsive iframe, theatre, and fullscreen components are reused. Catalog refreshes preserve uploaded tiles and game blocking.

BigBang HTTP 401/403 responses become platform HTTP 502 responses with `PROVIDER_AUTH_FAILED` / `PROVIDER_ACCESS_DENIED`. They concern the configured provider key and must not invalidate a user's site login. The shared authentication helper checks the site's `/api/auth/me` before clearing a session after any other endpoint's 401. Network failures and server errors preserve the session; responses for an older token cannot clear a newer login.

POST /games/launch creates a fresh signed game URL. Practice requests send demo:true without a player token. Paid requests use a random user_token scoped to the user, native wallet, and API key. Seamless user_data auto-provisions the remote player; there are no transfer-wallet deposits. Returned launch URLs must use HTTPS and cannot contain the plaintext API key.

Signed-in practice requests still carry the platform authentication token so successful launches can be remembered in Continue Playing. This is separate from the remote player token and does not use a wallet. One library visit per user/game is updated on a successful launch; failed or anonymous launches create no visit. Recent lists combine these visits with existing bets and sort by the latest activity. My Game Play remains a record of actual wallet-backed bets; demo visits create no financial result or reward.

Admin settings manage the masked API key, launch enable switch, practice-only switch, return origin, callback origin, provider currency, USD conversion, and confirmation that both wallet URLs are saved at BigBang. Account status, imported game counts, recent movements, and rounds needing review are shown there.

## Seamless wallet URLs

Save both URLs on the API key in BigBang Dashboard > API Keys when enabling wallet-backed play. BigBang has no API for saving these settings. Demos do not need them.

- GET https://common-words-lay.loca.lt/bigbang/wallet/user_data
- POST https://common-words-lay.loca.lt/bigbang/wallet/balance_change

The local bridge binds 127.0.0.1:5043 and exposes only these paths. It preserves success responses and 4xx refusals; other paths, including admin, return 404. Restart it with .local-runtime/start-bigbang-wallet-tunnel.ps1. The relay reconnects automatically after failures. Production needs a stable public HTTPS callback origin.

Callbacks require X-Timestamp, X-Nonce and X-Signature, with a 60-second clock allowance and persistent nonce uniqueness. balance_change also verifies X-Body-Signature over the raw JSON plus the field signature over username + JS-formatted amount + game + game_category + transaction_id. Unknown extra fields are ignored; the whole body remains authenticated.

The wallet change, movement record, and round updates share one database transaction under a user lock. Transaction IDs are unique per key. Changed duplicate payloads are rejected. Successful duplicates return the original recorded balance, as required by BigBang. Sandbox-key traffic and signed sandbox movements affect only virtual balances, never real wallets, real bets, VIP, or affiliate rewards.

## Money and rounds

Provider amounts are numeric currency units, not integer cents. Negative amounts debit, positive amounts credit, and zero-value closes are accepted. Insufficient funds return HTTP 400 with an error containing "insufficient".

Native balances remain authoritative: 1 SC = 1 USD, 2,000,000 GC = 1 USD; native crypto uses a fresh stored USD quote at launch. Admin configures the USD value of a provider unit, currently 1 for USDT. Each round retains its conversion rate for later wins and refunds.

Player conversion changes are refused while that player's rounds remain open, and a previously used player token cannot switch to a different provider currency. Admin currency-conversion edits are also blocked while rounds remain open. Use the provider's separately configured currency halls when adding provider currencies.

Core net movements use supplied bet_amount/win_amount for gross turnover. Missing turnover is not guessed or rewarded. Linked bets, wins, and refunds aggregate by player and round ID. round_end closes the round and confirmed stakes settle rewards once. Refunds restore the wallet and remove refunded turnover. Unexpected late adjustments are credited and flagged for review without awarding the same rewards twice.

Known gross stakes and payouts appear as separate wallet-history entries even when the provider sends one net movement. Their net effect is applied to the wallet once. Partial catalog responses are rejected before any catalog changes are applied; custom local and external tile URLs are preserved on sync.

Disabled games, banned accounts, maintenance, and practice-only mode refuse new paid bets. Already-owed wins and refunds remain payable.

## Verification

- Kryptix.WalletTests --bigbang-integration: disposable players, actual signed local callbacks, sandbox isolation, field/body HMAC, timestamp/nonce rejection, concurrent duplicates, original duplicate replies, refunds, zero closes, gross/net outcomes, SC/GC conversion, bans, owed wins, admin authorization/settings, and mocked provider launches.
- BIGBANG_CALLBACK_TEST_ORIGIN points the same suite through the public relay. Both endpoints were verified this way.
- Amount signature vectors were independently generated using Node.js String(number) and HMAC-SHA256.
- .local-runtime/bigbang-ui-tests.mjs verifies practice launch, sign-in and currency switching, iframe cleanup, and masked admin settings.
- Kryptix.WalletTests --bigbang-check-launch verifies an actual Sweet Bonanza demo launch and game-page HTTP response without placing a provider bet.
- Kryptix.WalletTests --bigbang-auth-boundary verifies upstream authentication failures are not forwarded as platform authentication challenges. `.local-runtime/auth-session-tests.mjs` covers provider failures, genuine expired sessions, transient failures, concurrent checks, and in-flight responses after a new login.
- Kryptix.WalletTests --bigbang-recent-play verifies signed-in demo visits appear in Continue Playing in recency order, without duplicates, failed-launch visits, fake bets, wallet changes, or rewards. Provider launches are mocked and the disposable account is removed afterward.

Native browser automation could not initialize in this environment. Demo launch, game-page response, application UI behavior, and public callbacks were verified separately.

Reference: https://api.bigbangcasino.bet/docs/
