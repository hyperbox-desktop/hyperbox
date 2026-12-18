<p align="center">
  <img src="docs/images/banner-dark.png#gh-dark-mode-only" alt="hyperbox. Hyper fast email client for the modern human, written in Rust. Free and open source. For Linux, macOS and Windows. Under it, the Hyperbox window: the sidebar with three accounts, the Unified Inbox and an open thread." width="880">
<img src="docs/images/banner-light.png#gh-light-mode-only" alt="hyperbox. Hyper fast email client for the modern human, written in Rust. Free and open source. For Linux, macOS and Windows. Under it, the Hyperbox window: the sidebar with three accounts, the Unified Inbox and an open thread." width="880">
</p>

<br>

<img src="docs/images/dark-film.webp#gh-dark-mode-only" alt="The first start of Hyperbox: Add your first account, the address, the provider found, the app password, the checks, Getting your mail, and the Unified Inbox with three accounts.">
<img src="docs/images/light-film.webp#gh-light-mode-only" alt="The first start of Hyperbox: Add your first account, the address, the provider found, the app password, the checks, Getting your mail, and the Unified Inbox with three accounts.">

<p align="center">Every account in one calm window. A calendar and booking links beside your mail.<br>Your mail stays on your computer.</p>

<table align="center">
  <tr>
    <td align="center" width="240"><b>17 ms</b><br><sub>from a click to an open mail</sub></td>
    <td align="center" width="240"><b>No browser inside</b><br><sub>HTML mail drawn on the GPU</sub></td>
    <td align="center" width="240"><b>Offline</b><br><sub>read, write and search on a train</sub></td>
  </tr>
</table>

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [Hyperbox-&lt;version&gt;-windows-x86_64-Setup.exe](../../releases) | Run installer → launch Hyperbox |
| **Windows ARM64** (beta) | [Hyperbox-&lt;version&gt;-windows-arm64-Setup.exe](../../releases) | Run installer → launch Hyperbox |
| **Linux x64** | [Hyperbox-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [Hyperbox-&lt;version&gt;-macos-arm64.dmg](../../releases) | Open DMG → drag to Applications |
| **macOS Intel** | [Hyperbox-&lt;version&gt;-macos-x86_64.dmg](../../releases) | Open DMG → drag to Applications |

- Pick the file for your machine: `macos-arm64` for Apple silicon (M1 and later), `macos-x86_64` for an Intel Mac; `windows-arm64` for an ARM PC, such as a Snapdragon laptop (beta, not yet tested on an ARM device).
- macOS: at the first open, macOS cannot verify Hyperbox (it is signed, not notarized). Click **Done**, then **System Settings › Privacy & Security › Open Anyway**. This happens once.
- Windows: the installer sets up Hyperbox for your user only (no administrator) and adds it to the Start menu and the desktop. Windows can say "Windows protected your PC": Hyperbox does not have a code signing certificate from a known publisher yet. Click **More info**, then **Run anyway**. This happens once.
- Windows 10 (version 1903) or later, x64; Windows 11 on ARM64 (beta).

## Features

<table>
  <tr>
    <td width="50%" valign="top"><b>One inbox for every account</b><br>Gmail, Outlook, Fastmail, iCloud, Proton and any IMAP or JMAP server, each with its own color.</td>
    <td width="50%" valign="top"><b>Local-first</b><br>Every action changes your computer first and the server after. Press <kbd>Z</kbd> to undo.</td>
  </tr>
  <tr>
    <td valign="top"><b>Search as you type</b><br>Full-text search over all your mail, on your computer, with each key.</td>
    <td valign="top"><b>Calendar and booking links</b><br>Google, Microsoft 365 and CalDAV calendars, and one link where people book your free time.</td>
  </tr>
  <tr>
    <td valign="top"><b>AI agents, on your terms</b><br>A built-in MCP server for Claude Code, Codex and Cursor, with access per account and Undo.</td>
    <td valign="top"><b>Private by design</b><br>No scripts in mail, remote images blocked until you allow them, tokens in the system keyring.</td>
  </tr>
  <tr>
    <td valign="top"><b>At home on your desktop</b><br>Your desktop's accent color, light and dark mode, 10 themes, native Wayland, a tray icon on Linux and Windows, a menu bar item on macOS.</td>
    <td valign="top"><b>Every action has a key</b><br><kbd>Ctrl</kbd>+<kbd>K</kbd> opens the command palette, and <kbd>?</kbd> shows every shortcut.</td>
  </tr>
</table>

## Screenshots

<table>
  <tr>
    <td width="50%">
      <img src="docs/images/dark-calendar.png#gh-dark-mode-only" alt="The calendar week view with events from three accounts.">
<img src="docs/images/light-calendar.png#gh-light-mode-only" alt="The calendar week view with events from three accounts.">
      <p align="center"><b>Calendar.</b> Every account's calendars in one week.</p>
    </td>
    <td width="50%">
      <img src="docs/images/dark-booking.png#gh-dark-mode-only" alt="Booking settings: the booking link, three event types and the hours.">
<img src="docs/images/light-booking.png#gh-light-mode-only" alt="Booking settings: the booking link, three event types and the hours.">
      <p align="center"><b>Booking.</b> Your link, your event types, your hours.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/images/dark-palette.png#gh-dark-mode-only" alt="The command palette over an open thread, with Reply, Archive and Move to folder.">
<img src="docs/images/light-palette.png#gh-light-mode-only" alt="The command palette over an open thread, with Reply, Archive and Move to folder.">
      <p align="center"><b>Command palette.</b> Every action, one key away.</p>
    </td>
    <td width="50%">
      <img src="docs/images/dark-settings.png#gh-dark-mode-only" alt="Appearance settings: mode, layout, motion and the themes.">
<img src="docs/images/light-settings.png#gh-light-mode-only" alt="Appearance settings: mode, layout, motion and the themes.">
      <p align="center"><b>Appearance.</b> Your desktop's colors or one of 10 themes, in three layouts.</p>
    </td>
  </tr>
</table>

## How Hyperbox compares

Most others show mail in a browser engine. Hyperbox lays it out with litehtml and draws it on the GPU itself; Flectar Mail also skips the browser, with Blitz.

| | No browser inside<br><sub>HTML mail without Chromium, WebKit or Gecko</sub> | Native app<br><sub>not Electron or a web page</sub> | Mail | Calendar | Booking links | Your mail stays on your computer<br><sub>works offline</sub> | Linux | macOS | Windows | Free and open source |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Hyperbox** | ✅ | ✅ Qt Quick | ✅ | ✅ | ✅ ¹ | ✅ | ✅ | ✅ | ✅ | ✅ GPL |
| Thunderbird | ❌ Gecko | ❌ | ✅ | ✅ | paid web service | ✅ | ✅ | ✅ | ✅ | ✅ |
| Evolution | ❌ WebKitGTK | ✅ GTK | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ |
| KMail | ❌ Qt WebEngine | ✅ Qt Widgets | ✅ | in Kontact | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ |
| Geary | ❌ WebKitGTK | ✅ GTK | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ |
| Mailspring | ❌ Chromium | ❌ Electron | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Godwit | ❌ system web view | ✅ ² | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Nimbra | ❌ system web view | ✅ GPUI | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Penguin Mail | ❌ WebKitGTK, WebView2 | ✅ GTK | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Flectar Mail | ✅ Blitz | ✅ Slint | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Superhuman | ❌ Chromium | ❌ Electron | ✅ | ✅ | paid | partly ³ | ❌ | ✅ | ✅ | ❌ |
| Spark Desktop | ❌ Chromium | ❌ Electron | ✅ | ✅ | | ❌ ⁴ | ❌ | ✅ | ✅ | ❌ |
| Notion Calendar | | ❌ Electron | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Morgen | | ❌ Electron | ❌ | ✅ | paid | ❌ | ✅ | ✅ | ✅ | ❌ |

<sub>Checked on 2026-12-07 against each app's own site, docs or package; the Windows column and the Nimbra, Penguin Mail and Flectar Mail rows on 2026-12-17. ¹ The public booking page runs on a hosted service that reads the calendars you connect; your mail never goes there. ² Godwit's main window is drawn by its own toolkit; its reader and compose window are web pages. ³ Superhuman keeps the inbox on your computer, but needs its paid account and keeps some data on its servers. ⁴ Spark keeps your sign-in on its servers.</sub>

## More

<details>
<summary><b>Accounts and providers</b></summary>
<br>

| Provider | Sign-in | Mail | Calendar |
| --- | --- | --- | --- |
| Gmail and Google Workspace | Google sign-in or app password | IMAP, SMTP | Google Calendar |
| Outlook.com and Microsoft 365 | Microsoft sign-in | IMAP, SMTP or Microsoft Graph | Microsoft Graph |
| Fastmail | Fastmail sign-in or app password | IMAP, SMTP | CalDAV |
| iCloud | App password | IMAP, SMTP | CalDAV |
| Yahoo, AOL, Zoho, GMX, WEB.DE, Yandex | App password | IMAP, SMTP | CalDAV |
| Proton Mail | Proton Mail Bridge password | IMAP, SMTP through Bridge | — |
| A JMAP server, such as Stalwart | Password | JMAP, found from your address, with push | CalDAV, with push when it is on the same server |
| Any other server | Password | IMAP, SMTP, found from your address | CalDAV, when the server publishes it |

Type your address, and Hyperbox finds the servers. For a custom domain, it reads the domain's mail records. When a server offers JMAP (`/.well-known/jmap` or a `_jmap._tcp` record), Hyperbox uses it in place of IMAP and SMTP: one connection reads, sends and pushes new mail and calendar changes, so nothing polls.

</details>

<details>
<summary><b>Keyboard shortcuts</b></summary>
<br>

| Navigate | | Act | | Write | |
| --- | --- | --- | --- | --- | --- |
| Next / previous | <kbd>J</kbd> <kbd>K</kbd> | Archive | <kbd>E</kbd> | Compose | <kbd>C</kbd> |
| Open / back | <kbd>Enter</kbd> <kbd>Esc</kbd> | Move to folder | <kbd>V</kbd> | Reply | <kbd>R</kbd> |
| Search | <kbd>/</kbd> | Star | <kbd>S</kbd> | Reply all | <kbd>Shift</kbd> <kbd>R</kbd> |
| Command palette | <kbd>Ctrl</kbd> <kbd>K</kbd> | Read or unread | <kbd>U</kbd> | Forward | <kbd>F</kbd> |
| Go to account 1–9 | <kbd>G</kbd> <kbd>1</kbd>–<kbd>9</kbd> | Delete | <kbd>#</kbd> | Send | <kbd>Ctrl</kbd> <kbd>Enter</kbd> |
| Mail / calendar | <kbd>G</kbd> <kbd>M</kbd> · <kbd>G</kbd> <kbd>C</kbd> | Undo | <kbd>Z</kbd> | Settings | <kbd>Ctrl</kbd> <kbd>,</kbd> |

Press <kbd>?</kbd> in the app to see every shortcut.

</details>

<a name="usage-data"></a>
<details>
<summary><b>Usage data: what Hyperbox sends</b></summary>
<br>

Anonymous usage data shows which features people use and what breaks. Never your mail.

**Turn it off:** Settings › General › Send anonymous usage data. With `DO_NOT_TRACK=1` or `HYPERBOX_NO_ANALYTICS=1`, Hyperbox sends nothing at all. Debug builds and `--demo` send nothing.

**It sends:**
- the app version, the system (OS, version, architecture, desktop, screen scale, GPU maker);
- a random install ID, linked to no account;
- your country (the server drops your IP address);
- the type of each account (Gmail, Microsoft, IMAP), never its address;
- feature use, as counts per day;
- memory use (one rounded number a day);
- which AI agent tools are called and whether Hyperbox allowed them, never what they read or wrote;
- start and sync times, crashes, hangs and error types, with code addresses, never memory contents or error text.

**It never sends:** addresses, names, subjects, mail text, search words, folder names, events, file names or URLs.

Every event is a typed value in the code, and the server drops any field it does not know.

</details>

## Google security audit (CASA)

To let you sign in to Gmail with Google, an app that reads your mail must pass Google's verification, and that includes an independent security audit: CASA (Cloud Application Security Assessment). Until it passes, Google limits the app to 100 people.

I paid for the audit with my own money. An authorized lab tests Hyperbox's source code against the CASA requirements, and Google then reviews its report. The audit is in progress now. Until then, new Gmail and Google Workspace accounts connect with an app password; after it passes, Google sign-in comes back for everyone.

## License

Hyperbox is free software under the GNU General Public License v3.0 or later.

The interface uses Geist and Geist Mono, and the logo uses Space Grotesk, all under the SIL Open Font License 1.1. Company logos are provided by Logo.dev.

<br>

<p align="center">
  <img src="crates/desktop/data/icons/hicolor/64x64/apps/email.hyperbox.Hyperbox.png" width="32" height="32" alt="">
</p>
