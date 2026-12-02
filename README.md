# Kryptix -- Stake.com Casino Clone

Live Demo:
https://kryptix.duckdns.org/

USE THIS DROP CODE FOR TESTING:
```https://kryptix.duckdns.org/settings/offers?type=drop&code=BetaTest&currency=sweeps&modal=redeemBonus```

Full Source Code:
https://square.link/u/OFBkBbB6

**Your world of play.** Kryptix is a customizable social casino platform with Originals, uploadable slot games, player wallets, affiliate campaigns, VIP rewards, live chat, and a full administration panel.

**Implemented features**

- **Games:** Plinko, Dice, Limbo, Mines, Keno, Blackjack, Hilo, Crash, Slide, Wheel, Packs, and more. Includes animations, autoplay on supported games, saved settings, live statistics, bet history, and result replays.
- **Only on Kryptix:** Upload frontend and math folders, validate and publish game versions, replace tile images, and launch games inside responsive frames with theatre/fullscreen controls and a skippable branded intro.
- **Fairness:** Client/server seeds, hashed commitments, seed rotation, revealed-seed details, and game verification tools.
- **Provider integration:** BigBang catalog import, demo/live launches, signed seamless-wallet callbacks, and admin connection settings. Provider access and title availability depend on the connected account.
- **Wallets:** Built-in GC/SC balances, vault storage and verified retrieval, transaction history, currency search, and USD-based wager limits. Configurable Bitcoin-compatible and EVM/ERC-20 integrations support deposits, withdrawal reviews, and treasury management.
- **VIP and promotions:** Wager-based progress, rank icons, rakeback, configurable level rewards deposited into vaults, daily bonuses, bonus codes, challenges, raffles, and race features.
- **Affiliates:** Default referral links, custom campaigns, referral attribution, campaign statistics, referred-player summaries, commission transfers, and CSV exports. Welcome offers use affiliate codes.
- **Player experience:** Dynamic navigation without full-page reloads, responsive game grids, search/filter/sort, saved games, publisher following, and Continue Playing.
- **Community:** Live chat, replies, VIP badges, clickable shared bet results, and administrator mute/delete controls.
- **Administration:** Edit usernames and display names, manage roles, ban/unban accounts, mute chat, adjust wallet/vault balances, manage games/providers/groups, configure rewards and system settings, and review audit logs.
- **Branding and accounts:** Configurable site name, SVG branding, themes, animated notifications, registration/login, account settings, and two-factor authentication.

**Technology and setup**

Built with **ASP.NET Core 8, C#, Razor, Entity Framework Core, MySQL, SignalR, and JavaScript**. Application code is in `Kryptix/`; integration checks are in `Kryptix.WalletTests/`.

Install the .NET 8 SDK, MySQL, and the EF CLI. Configure `ConnectionStrings__DefaultConnection` and `Jwt__Key` through environment variables or local secrets, then run:

```powershell
dotnet build Kryptix.sln
dotnet ef database update --project Kryptix
dotnet run --project Kryptix
```

For deployment, configure the host's production settings and persistent data-protection keys. Provider accounts, blockchain RPC/signing services, game content, and hosting are supplied/configured separately.

Implementation guides: [Engine uploads](docs/engine-games.md) · [Crypto wallets](docs/crypto-wallet.md) · [Provider integration](docs/bigbang-integration.md) · [VIP](docs/vip-system.md) · [Dynamic navigation](docs/dynamic-navigation.md).


## Screenshots

<!-- kryptix-screenshots:start -->

![Kryptix screenshot 1](screens/final-00.jpg)

![Kryptix screenshot 2](screens/final-01.jpg)

![Kryptix screenshot 3](screens/final-02.jpg)

![Kryptix screenshot 4](screens/final-03.jpg)

![Kryptix screenshot 5](screens/final-04.jpg)

![Kryptix screenshot 6](screens/final-05.jpg)

![Kryptix screenshot 7](screens/final-06.jpg)

![Kryptix screenshot 8](screens/final-08.jpg)

![Kryptix screenshot 9](screens/final-09.jpg)

![Kryptix screenshot 10](screens/final-10.jpg)

![Kryptix screenshot 11](screens/final-11.jpg)

![Kryptix screenshot 12](screens/final-12.jpg)

![Kryptix screenshot 13](screens/final-13.jpg)

![Kryptix engine review](screens/engine-review.jpg)

<!-- kryptix-screenshots:end -->
