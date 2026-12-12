# **Terminal Manager**

Keep all your MetaTrader 5 terminals in one place. See which ones are running and where trading is enabled, and hear about it on Telegram when a terminal stops or loses its connection.

[**Download the latest version**](https://github.com/trendsurfers-software/terminal-manager/releases/latest) · [trendsurfers.io](https://trendsurfers.io/)

<p align="center">
  <img src="pictures/home.png" alt="The Home page of Terminal Manager showing five terminals, which are running, where trading is enabled, deployed strategies and storage" width="860"/>
</p>

---

## What it is

**Terminal Manager** is a free Windows app for traders who run one or more MetaTrader 5 terminals. It finds the terminals on your computer, shows how each one is doing, and lets you start and stop them from one window. Version 1.1 is read-only: it does not change your strategies, charts, EA files or trading settings. It also keeps the record of what was deployed with earlier versions, where and when.

Terminal Manager is free to use. Features that are free today may become paid in a future version; a feature that is free in the version you have installed stays free in that version.

## What you can do

- **Find every terminal.** Scan your computer for MetaTrader 5 installations, portable and standard, and add them to one list.
- **See the whole picture on Home.** How many terminals are running, where trading is enabled, which ones need attention, how many strategies are deployed and how full your drives are. Search by terminal, broker, profile or tag. Trading status and account checks need **Monitor account balances** turned on in Settings.
- **Tag your terminals.** Mark them "prop", "demo" or "VPS 2" and filter by tag.
- **Start terminals automatically.** Switch on Autostart for the terminals you want. Terminal Manager opens them when it starts and tells you if one has stopped.
- **Check the account.** Set the account a terminal should be using, and Terminal Manager tells you if it ever changes.
- **Hear about it on Telegram.** Optional, and off by default. Connect your own Telegram bot and Terminal Manager tells you when a terminal stops, runs again or loses its connection. You can also ask it for the status of your terminals.
- **Look back at your history.** The record of deployments made with earlier versions: terminal, profile, Expert Advisor, symbol, timeframe and the `.set` file it came from.
- **Light and dark themes**, your own time zone for every time shown, and an optional start with Windows.

## Coming later

These are not available in version 1.1, because it is read-only. We give no date for them. Charts you have already deployed stay on your terminals and keep running.

- Turning your `.set` files into chart profiles and deploying them.
- Deployment checks, such as a symbol that does not exist at the terminal's broker or clashing magic numbers.
- Backing up and restoring a profile.

## Screenshots

<p align="center">
  <img src="pictures/terminals.png" alt="Allowed Terminals list with status, tags, broker and autostart for each terminal" width="860"/>
  <br/><em>Terminals: every terminal in one list, with status, broker, tags and Autostart</em>
</p>

<p align="center">
  <img src="pictures/workspace.png" alt="Terminal workspace showing the account status and the charts of the Default profile" width="860"/>
  <br/><em>Terminal workspace: account status and the charts on a profile</em>
</p>

<p align="center">
  <img src="pictures/add-strategies.png" alt="Add strategies page with three .set files and their Expert Advisor, symbol and timeframe" width="860"/>
  <br/><em>Add strategies (coming later, not available in version 1.1): choose the Expert Advisor, symbol and timeframe for each .set file</em>
</p>

<p align="center">
  <img src="pictures/history.png" alt="Deployment history listing time, terminal, profile, Expert Advisor, symbol and timeframe" width="860"/>
  <br/><em>History: what was deployed with earlier versions, where and when</em>
</p>

<p align="center">
  <img src="pictures/home-light.png" alt="The Home page in the light theme" width="860"/>
  <br/><em>Home in the light theme</em>
</p>

<p align="center">
  <img src="pictures/settings.png" alt="Settings page with appearance, startup and general options" width="860"/>
  <br/><em>Settings: theme, time zone, startup and updates</em>
</p>

The screenshots show sample terminals and demo accounts.

---

## Download and install

1. Download the installer, `TS.TerminalManager-win-Setup.exe`, from the [latest release](https://github.com/trendsurfers-software/terminal-manager/releases/latest). A portable `.zip` is there too.
2. Run the installer and open **Terminal Manager**.
3. Scan for your terminals and add the ones you want to manage.

Terminal Manager checks for a new version each time it starts and shows a banner. You choose when to download and install it. To try preview versions before they are released to everyone, turn on **Receive preview updates** in Settings.

## System requirements

- Windows 10 (version 1809 or later) or Windows 11, 64-bit
- MetaTrader 5

## Licence and privacy

By installing or using Terminal Manager you agree to the End User License Agreement. Terminal Manager asks you to accept it the first time it starts.

| Document | Link |
|----------|------|
| End User License Agreement | [trendsurfers.io/eula-mtm/](https://trendsurfers.io/eula-mtm/) |
| Privacy Policy | [trendsurfers.io/privacy/](https://trendsurfers.io/privacy/) |
| Legal Notice | [trendsurfers.io/legal/](https://trendsurfers.io/legal/) |
| Trademark Notices | [trendsurfers.io/legal/#trademarks](https://trendsurfers.io/legal/#trademarks) |

## Support and community

| Channel | Link |
|---------|------|
| Questions and support | [hello@trendsurfers.io](mailto:hello@trendsurfers.io) |
| Bugs and requests | [GitHub issues](https://github.com/trendsurfers-software/terminal-manager/issues) |
| Discord | [discord.gg/3HnQDZ5hT5](https://discord.gg/3HnQDZ5hT5) |
| Telegram | [Community group](https://t.me/+GyaH3OhxW802N2I0) |
| Legal | [legal@trendsurfers.io](mailto:legal@trendsurfers.io) |

## What is new

See [CHANGELOG.md](CHANGELOG.md) and the [releases](https://github.com/trendsurfers-software/terminal-manager/releases).

---

## Legal notices

**Terminal Manager** is an independent product developed by **INFINITYDEV, S.L.** (NIF B-44974798, Plaça Jardí Enric Morera 2, Bajos, 17600 Figueres, Girona, Spain).

INFINITYDEV, S.L. is not affiliated with, endorsed by, sponsored by, certified by, or otherwise connected to MetaQuotes Ltd or any of its affiliated entities. This product is not approved by MetaQuotes, and MetaQuotes provides no warranty, support, or representation regarding it.

"MetaTrader", "MetaTrader 4", "MetaTrader 5", "MT4", "MT5", "MQL4", and "MQL5" are registered trademarks of MetaQuotes Ltd and/or its affiliated entities. All other product names, trademarks, service marks, and registered trademarks referenced in this software or its accompanying materials are the property of their respective owners and are used solely for identification and descriptive purposes. Such use does not imply endorsement, sponsorship, or any affiliation between INFINITYDEV, S.L. and the trademark holders.

**Trading risk.** Trading foreign exchange and derivatives carries a high level of risk and may not be suitable for all investors. Past performance is not indicative of future results. Terminal Manager itself does not place trades and gives no investment advice or trading signals. It starts and manages the MetaTrader 5 terminals you installed; any Expert Advisors in them run under your control and at your own risk. When account monitoring is on, it can read basic account information from those terminals and keeps it on your computer; it does not send it to us.

**Platform dependency.** Terminal Manager operates on your own MetaTrader 5 installations and depends on specific MetaTrader 5 capabilities for its operation, including terminal detection, chart-profile formats, and `.set` file formats. MetaQuotes Ltd is an independent third party over which INFINITYDEV, S.L. has no control. MetaQuotes may, at any time, modify, restrict, deprecate, or remove any MetaTrader 5 capability. Such changes may cause parts or all of this software to stop functioning. This does not constitute a defect in the software, and INFINITYDEV, S.L. assumes no responsibility for changes made by MetaQuotes or any other third-party platform.

&copy; 2024-2026 INFINITYDEV, S.L. All rights reserved.
