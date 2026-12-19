<p align="center">
  <img src=".github/assets/banner.svg" alt="YouTube Ad Shield — a Manifest V3 extension that keeps YouTube playback clean of ads and nag dialogs" width="100%">
</p>

<h1 align="center">YouTube Ad Shield</h1>

<p align="center">
  <b>A Chrome extension (Manifest V3) that keeps YouTube playback clear of video ads, banners, overlays and the “turn off your ad blocker” dialog.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-F59E0B" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/Manifest-V3-4285F4?logo=googlechrome&logoColor=white" alt="Manifest V3">
  <img src="https://img.shields.io/badge/Chrome-111%2B-4285F4?logo=googlechrome&logoColor=white" alt="Chrome 111 or newer">
  <img src="https://img.shields.io/badge/works%20in-Chrome%20%C2%B7%20Edge%20%C2%B7%20Brave-555" alt="Works in Chrome, Edge and Brave">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen" alt="No dependencies">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT licence"></a>
</p>

<p align="center">
  <a href="#what-it-blocks">What it blocks</a> ·
  <a href="#three-layers">How it works</a> ·
  <a href="#install">Install</a> ·
  <a href="#when-youtube-changes">Maintenance</a>
</p>

<table align="center">
  <tr>
    <td><img src=".github/assets/screenshot-popup.png" alt="Popup with the on/off toggle, the blocked-ads counter and the three protection layers" width="296"></td>
    <td>
      <b>One switch, three layers.</b><br><br>
      The popup turns the shield on or off and shows how many ads have been blocked.<br><br>
      The toolbar badge shows the same count, up to <code>999+</code>.<br><br>
      No account, no tracking, no remote server — everything runs inside your browser.
    </td>
  </tr>
</table>

## What it blocks

- Video ads before, during, and after a video
- Banners, mastheads, and promoted videos on Home, Search, and Watch
- Overlays sitting on top of the player
- The “Ad blockers are not allowed on YouTube” nag dialog

Creator sponsor segments stay in the video. They are part of the video itself.

## Three layers

| Layer | File | What it does |
| --- | --- | --- |
| Network | `rules.json` | Drops ad endpoints such as doubleclick, googlesyndication, `/pagead/`, and `/api/stats/ads` with `declarativeNetRequest` |
| Payload | `inject.js` | Hooks `JSON.parse`, `fetch`, and `XHR` in the `MAIN` world before the page boots, and removes `adPlacements`, `adSlots`, and `playerAds` from the player response |
| Page | `content.js`, `hide.css` | Removes leftover banners and overlays, sends a surviving video ad to its end, and closes the nag dialog |

The payload layer does the real work. Ad instructions are cut out of the response, so the player never learns an ad was there.

Turning the popup toggle off also disables the network ruleset. The toolbar badge shows the blocked count, up to `999+`. **Reset count** sets the counter back to zero.

## Install

Load the folder unpacked (no build step).

1. Open `chrome://extensions` in Chrome, Edge, or Brave.
2. Turn on **Developer mode**.
3. Click **Load unpacked** and select this folder.
4. If YouTube is already open, hard-reload the page (`Ctrl+Shift+R` / `Cmd+Shift+R`).

## Files

```
manifest.json    extension manifest
background.js    on/off switch, counter, badge
rules.json       network block rules
inject.js        strips ads from the player response
content.js       DOM cleanup, video ads, nag dialog
hide.css         keeps ad slots from flashing on screen
popup.html       popup
popup.css
popup.js
icons/           16, 48, 128
```

## When YouTube changes

YouTube renames renderer tags from time to time. When an ad shows up again:

1. Inspect the element and copy the tag name, for example `ytd-something-renderer`.
2. Add it to the `REMOVE` array in `content.js` and to `hide.css`.
3. If the player response has a new ad key, add it to `AD_KEYS` in `inject.js`.

Check in the console:

```js
JSON.parse(JSON.stringify(window.ytInitialPlayerResponse)).adPlacements
```

`undefined` means the payload layer cleaned that response.

## Limits

YouTube keeps changing how it detects blockers, so selectors need an update now and then. For personal use, load the folder unpacked. A Chrome Web Store submission can sit in review.

## License

Released under the [MIT License](LICENSE). Use it, change it and share it.

---

<div align="center">

### Author

**Md Mostafijur Rahman (Mostafij Emon)**<br>
Lead Website Designer &amp; full-stack developer · Dhaka, Bangladesh

[![Portfolio](https://img.shields.io/badge/Portfolio-mostafijemon.com-0D152C?style=flat-square)](https://mostafijemon.com)
[![GitHub](https://img.shields.io/badge/GitHub-Mostafijemon24-181717?style=flat-square&logo=github)](https://github.com/Mostafijemon24)
[![Email](https://img.shields.io/badge/Email-hello%40mostafijemon.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hello@mostafijemon.com)

If this project is useful to you, please give it a ⭐. It helps other people find it.

</div>
