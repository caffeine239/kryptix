# VIP program

The VIP modal, home progress panel and profile tier read persisted wager-derived progress. VIP roles are no longer used as a substitute for a calculated tier. Open the modal through the account menu, the home progress card, the footer VIP link, or `/?vip=open`.

## Published rules

The defaults follow the Stake.us public program for SC/GC. Configured cryptocurrency play adds its wager-time USD value, using the same tier thresholds as Stake.com.

| Level | Required SC equivalent |
| --- | ---: |
| Bronze | 10,000 |
| Silver | 50,000 |
| Gold | 100,000 |
| Platinum I | 250,000 |
| Platinum II | 500,000 |
| Platinum III | 1,000,000 |
| Platinum IV | 2,500,000 |
| Platinum V | 5,000,000 |
| Platinum VI | 10,000,000 |
| Diamond I | 25,000,000 |
| Diamond II | 50,000,000 |
| Diamond III | 100,000,000 |
| Diamond IV | 250,000,000 |
| Diamond V | 500,000,000 |
| Obsidian | 1,000,000,000 |

SC and GC combine: 2,000,000 GC = 1 SC equivalent. Progress within a tier is `(points − current threshold) / (next threshold − current threshold)`. For example, 1,646,650 points is Platinum III at 43.11% toward Platinum IV. Zero, pending, cancelled and refunded rounds add no settled progress.

From Bronze, rakeback is `eligible stake × saved house edge × 0.035`, paid in the wager currency. The game configuration's house edge and crypto USD rate are captured at wager time; later edits do not change accrued rewards. Wager additions for blackjack split/double are included in the final stake. A missing current crypto quote contributes no USD points; the game can still run. Rakeback is recorded once per settled bet, including shared Crash rounds.

Weekly release boundaries are Saturday 12:30 UTC. Platinum I–III daily reload durations are 14, 28 and 42 days respectively. Platinum IV unlocks dedicated host assignment and renewable, up-to-seven-day reload grants at hourly, six-hourly or daily intervals. Diamond and Obsidian are supported in the rank ladder and reward policies.

## Operator policy and administration

Stake's exact personalized bonus coefficients and individual support/host awards are not public. No claim is made that this application knows those private amounts. `/admin/vip` implements:

* Per-tier level-up GC/SC rewards and daily reload amounts.
* Weekly and monthly GC/SC base awards, plus configurable shares of theoretical house edge and net losses in the original wager currency.
* Scheduled campaigns with immutable snapshots of those policies, release and activity windows, claim expiry, and verified-email/marketing eligibility.
* Member rewards, reload grants and renewals, revocation, dedicated host name and HTTPS contact link, milestones and claim history.
* A manual processing action alongside the automatic background worker, and audit records for administrator changes.

Unpublished reward amounts default to zero until the operator configures a policy or grants a member reward. Weekly campaigns are generated automatically when a weekly policy is enabled. Monthly campaigns are scheduled by an administrator, with at most one release per calendar month. The distribution window considers eligible settled activity; historical imports do not produce retrospective bonuses.

Manual member changes require an audit reason. An administrator cannot award themselves or assign their own host. Platinum I–III reload grants enforce the corresponding published duration and daily interval. Platinum IV+ grants support the renewable seven-day cycle. Renewing a reload revokes the previous active grant while preserving its claim records.

The VIP modal also exposes the existing daily bonus and low-balance GC top-up. These use the same wallet service and cooldown records as the Wallet modal, preventing duplicate claims across the two surfaces.

## Claims and delivery

Claims lock the same user database row used by games and withdrawals. They atomically credit the wallet and create a confirmed Bonus transaction. Each entitlement has a unique source key; a campaign retry cannot create another award. Claims preserve sub-unit rakeback in a new residual entitlement when a currency's precision prevents full transfer. Expired or already-claimed rewards cannot be paid again.

Monthly streaks count consecutive claimed calendar-month releases. Marketing consent is explicit in the VIP monthly panel. Eligible monthly notifications use `AccountEmail:Host`, `Port`, `From`, `Username`, `Password`, `EnableSsl` and `PublicOrigin`. The persistent reward outbox retries delivery failures; missing SMTP configuration leaves rewards available in the modal and does not pretend an email was sent. Email content links back to the site's own VIP modal and contains no automatic claim token.

## Migration and verification

The migration adds independent VIP account, play, milestone, policy, reward, reload and campaign records. Existing settled SC/GC history is imported once under a user lock, preserving earned progression without minting retroactive rewards. Historical crypto play cannot be valued without a stored wager-time USD quote and therefore contributes no invented USD value. Existing balances are preserved.

`Kryptix.WalletTests` includes disposable-database integration checks for tier boundaries, combined currency progress, exact rakeback, one-time concurrent claims, zero/pending wager exclusion, reload durations and cooldowns, campaign replay, monthly eligibility, expiry, streaks and wager-time quotes. The API/browser checks cover the modal, home progress, claims, admin policies and host gates, and responsive layouts.

Public references checked during implementation:

* [Stake.us VIP program overview](https://help.stake.us/en/articles/6790075-stake-us-vip-program-overview)
* [Stake.com VIP requirements](https://help.stake.com/en/articles/4793501-what-is-the-stake-vip-program)
* [Stake.us reload intervals and durations](https://help.stake.us/en/articles/7999235-what-is-a-reload-how-it-works-and-what-are-the-ways-to-get-it)
* [Stake.us monthly bonus eligibility](https://help.stake.us/en/articles/6789279-everything-you-need-to-know-about-stake-monthly-bonuses)

## Shared footer

The footer is rendered once from the shared layout, including game pages, account pages, fairness and the active admin console. Its operator details, legal notice, support/press contacts, social URLs, privacy/terms/affiliate copy and genuine certification image/link are managed in **Admin → Settings → Footer**. Text is HTML-encoded and external image/social links require HTTPS. The application does not copy Stake's corporate identity or assert its certification. The previous fairness-only footer has been removed.
