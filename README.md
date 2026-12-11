# Loadout

A Windows desktop dashboard for PC gamers: game deals and price history, upcoming releases with a calendar, your Steam library and wishlist, play-together with friends, "can my PC run it?" checks, live GPU/CPU stats, a desktop widget and themes.

![Dashboard](screenshots/dashboard.png)

*All screenshots use made-up sample data.*

## Download

Go to the [latest release](../../releases/latest) and download **`Loadout-Setup-x.y.z.exe`**. That is the one file you need.

| File | What it is |
|---|---|
| **`Loadout-Setup-x.y.z.exe`** | **The installer. Download this.** |
| `Loadout-x.y.z-win-x64.zip` | A portable copy, for people who don't want to install. Unzip and run `Loadout.exe`. |
| `Loadout-Setup-x.y.z.exe.sha256` | A checksum the app uses to check updates. You can ignore it. |
| Source code (zip / tar.gz) | Added automatically by GitHub. It doesn't contain the app, so ignore it. |

### Installing

1. Run `Loadout-Setup-x.y.z.exe` and press **Install**. It installs for your user account only, so it needs no administrator rights, and it keeps your settings when you update.
2. **Windows may say "Windows protected your PC"** the first time. This is Windows' SmartScreen warning for any new, unsigned app. Press **More info**, then **Run anyway**.
3. Open Loadout from the desktop shortcut or the Start menu.

Windows 10 or 11 (64-bit). Nothing else to install.

### Updating

Loadout checks this page for new versions and shows a banner when one is available. Press **Update now** and it updates quietly and reopens by itself. You can also go to **Settings → General → Check for updates**.

### Uninstalling

Windows **Settings → Apps → Loadout → Uninstall**.

## What it does

**Deals and releases.** Current sales across stores with price history, "should I buy now?" hints and target-price alerts, plus a releases list and a month calendar you can export to your own calendar.

![Releases](screenshots/releases.png)

**Game pages.** Prices in every shop, the price history chart, players right now, reviews, news, and a **Can my PC run it?** card that compares your graphics card, processor, memory and free disk space with the requirements Steam lists.

![A game page](screenshots/game-page.png)

**Play together.** Pick up to three Steam friends and see the multiplayer games you all own, with each person's hours.

![Play together](screenshots/play-together.png)

**Your library, performance and desktop widget.** Installed games from Steam, Epic, GOG, Xbox and more with play time, live GPU and CPU load, temperatures and power, and a customisable desktop widget.

![Library](screenshots/library.png)

**Themes.** Fifteen, including a few with artwork.

| | |
|---|---|
| ![Space OLED](screenshots/theme-space-oled.png) | ![Synthwave](screenshots/theme-synthwave.png) |
| ![Mushroom Grove](screenshots/theme-mushroom-grove.png) | ![8-bit Mushrooms](screenshots/theme-8bit-mushrooms.png) |

## Privacy

- **Everything stays on your PC.** Settings, wishlist, price history, library scan and play sessions are stored in `%LOCALAPPDATA%\Loadout`. Your Steam ID and any API keys are kept in Windows Credential Manager.
- **No accounts, no analytics, no tracking.** Nothing is sent to the developer.
- **Where Loadout connects:** Steam (store, community pages and the Web API), IsThereAnyDeal for prices, GitHub to check for updates, the news sites you switch on, GamerPower for free games, Microsoft's Game Pass catalog, the graphics driver makers' pages when you check for a driver, Cloudflare's speed test servers when you run a speed test, and, only while you have connection monitoring switched on, a tiny ping once a second to your router, Cloudflare (1.1.1.1) and Google (8.8.8.8).
- **Steam is read-only.** Loadout never asks for your Steam password. A public Steam profile needs no key. For a private profile you can add your own Steam Web API key under Advanced.

## Getting help

In Loadout, open **Settings → About → Copy diagnostics** and paste the result into a [new issue](../../issues/new). It contains your versions, graphics card and processor names, which accounts are linked and the end of the error log. Your user name, PC name, SteamIDs and keys are removed, but read it before you share it.

![About screen](screenshots/about.png)

Loadout is an independent project. It isn't made by or affiliated with Valve, Steam, IsThereAnyDeal, Microsoft, NVIDIA, AMD or Intel.
