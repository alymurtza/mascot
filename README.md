<p align="center"><img src="icon.png" width="96" height="96" alt=""></p>

<h1 align="center">Mascot</h1>

<p align="center">Download files and torrents faster by using all your internet connections at once:<br>
Wi-Fi, Ethernet and your phone's connection, together.</p>

<p align="center"><a href="https://github.com/alymurtza/mascot/releases"><b>Download</b></a> ·
<a href="https://chromewebstore.google.com/detail/jdbajgaajkoafbdfgnldbfmloclfgnjg"><b>Browser extension</b></a> ·
<a href="https://www.patreon.com/AnalyticAly"><b>Support Mascot</b></a></p>

<p align="center"><img src="images/downloads.png" alt="Mascot's Downloads page: a live speed chart with Ethernet and Wi-Fi working on the same download"></p>

- **Every network at once.** Each file is split into pieces, and every network you allow
  fetches pieces at the same time.
- **Backup links.** The same file on other servers is used at the same time.
- **Backup networks.** A network kept in reserve takes over when your main ones drop.
- **Network groups** with your own names, icons and colours, a live speed chart split by group,
  and the data each one used.
- **Speed and schedule.** A total speed limit, a lower limit for set hours, download hours on the
  days you choose, how many run at once, and sleep or shut down when everything finishes.
- **Data limits** per network.
- **Torrents and magnet links**, with the files you choose.
- **Groups**: files that belong together show as one, to start, pause or delete at once.
  Paste many links and they're added in the background while you carry on.
- **Rules** choose the folder and name by file type, name or site.
- **Browser extension** for Chrome, Brave and Edge.
- **Picks up where it left off** after a dropped connection, a restart or a crash.

<p align="center"><img src="images/networks.png" alt="The Networks page: Ethernet, Wi-Fi and Phone groups with their speeds, and the data used in the last 14 days"></p>

<p align="center"><img src="images/speed.png" alt="The Speed page: a speed limit for weekday working hours, drawn on the week"></p>

## Install

Download from the [Releases page](https://github.com/alymurtza/mascot/releases):

| System | File |
|---|---|
| Windows 10 and 11 | `Mascot-Downloader-Setup.exe` |
| Linux | `Mascot-Downloader-x86_64.AppImage` (any distribution) or `mascot-downloader_amd64.deb` (Ubuntu, Debian) |

On Windows you can also install it with `winget install alymurtza.Mascot`.

A macOS version isn't available yet.

Mascot keeps itself up to date (Windows and the Linux AppImage). It looks for new versions, and
in **Settings → Updates** you choose whether it downloads them by itself or asks first, or check
by hand.

### "Windows protected your PC" and other warnings

Mascot is free and isn't code-signed yet (signing costs money every year), so your system
doesn't recognise who made it and may warn you or block it.

- **Windows SmartScreen** ("Windows protected your PC"): click **More info**, then
  **Run anyway**.
- **Windows Smart App Control** may block Mascot because it isn't signed, and Windows doesn't let
  you allow just one app. Mascot hasn't been tested with Smart App Control turned on.
- **Your antivirus** may flag a new, unsigned download. If it does, you can allow it, or report
  it to the antivirus maker as a false positive.
- **Linux**: make the AppImage executable (`chmod +x Mascot-Downloader-*.AppImage`), or install
  the `.deb`.

## Browser extension

The extension sends your browser downloads to Mascot. It needs the Mascot app installed.

- **Chrome, Brave, Edge**: [Mascot on the Chrome Web Store](https://chromewebstore.google.com/detail/jdbajgaajkoafbdfgnldbfmloclfgnjg)
  (Edge asks you to allow extensions from other stores first).

Downloads go to Mascot as they start, or right-click a link, magnet link, image or video and
choose **Download with Mascot**. While Mascot is closed, downloads wait in the extension and go over
when it opens.

## Help

Found a problem or have an idea? [Open an issue](https://github.com/alymurtza/mascot/issues).

## Support Mascot

Mascot is free, with no ads. If it helps you, you can support it on
[Patreon](https://www.patreon.com/AnalyticAly).

## Code signing policy

Free code signing provided by [SignPath.io](https://about.signpath.io), certificate by
[SignPath Foundation](https://signpath.org).

- Committers and reviewers: [alymurtza](https://github.com/alymurtza)
- Approvers: [alymurtza](https://github.com/alymurtza)

Privacy: this program will not transfer any information to other networked systems unless
specifically requested by the user or the person installing or operating it. See
[PRIVACY.md](PRIVACY.md).

## Privacy

Mascot sends nothing about you anywhere. See the [privacy policy](PRIVACY.md).

## Licence

Mascot is MIT-licensed: see [LICENSE](LICENSE). It includes open-source libraries and fonts,
each under its own licence, listed with their licence texts in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) (also in the app: Settings → Open-source
licences).
