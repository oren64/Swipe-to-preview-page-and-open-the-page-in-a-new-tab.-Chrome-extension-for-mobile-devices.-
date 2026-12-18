# Swipe Preview

A mobile-first Chrome (Manifest V3) extension that lets you **swipe right on a link to preview it in the same tab** and **swipe left on a link to open it in a new tab**.

- **Drag left → right** on a link: opens a full-screen (100% width and height of the viewport) in-page preview over the current page, without leaving the tab.
- **Drag right → left** on a link: opens the link in a new tab.
- **Copy URL:** a copy button in the preview bar copies the previewed link to the clipboard.
- **On/off at the extension icon:** tap the toolbar/extension icon to pause or resume swipe gestures. While paused the icon is grayed out with a slash and an **OFF** badge.
- **Swipe sensitivity slider:** tune how far you need to drag before a swipe triggers a preview or new tab.
- Works with text links, image links, relative links, `target="_blank"` links, and links inside open Shadow DOM.
- Closing a preview returns you to the same page at the same scroll position.

![Swipe Preview demo illustration](demo/sample.svg)

---

## ⚠️ Important: Android browser support

**Official Chrome for Android does not support extensions**, and there is no supported way to sideload them into it. This extension therefore targets:

- **Vivaldi for Android 8.2 or newer** — supports installing extensions, including **Load unpacked** (recommended on Android).
- **Desktop Chrome / Chromium / Edge / Brave** — for testing and desktop use.
- Other Chromium-based Android browsers that allow unpacked extensions (for example Mises or Lemur); the steps below focus on Vivaldi because its unpacked-extension support is documented. Edge for Android only offers a limited extension catalog and generally cannot load an unpacked folder.

The extension itself uses standard MV3 APIs and a touch-first UI designed for Android Chromium browsers with a mobile viewport.

---

## Installation

### Option A — Vivaldi on Android (recommended on a phone)

1. Unzip `swipe-preview.zip` on the phone (or transfer the unzipped `swipe-preview/` folder to the phone's storage). Keep the folder intact — it must contain `manifest.json`.
2. Open Vivaldi and tap the **Extensions** icon in the address bar → **Manage Extensions**.
   - You can also reach it from **Vivaldi menu → Tools → Extensions**.
3. Turn on **Developer mode** (toggle in the top-right corner).
4. Tap **Load unpacked**, find the `swipe-preview` folder, and confirm with **Select Folder**.
5. Tap the **Swipe Preview** icon in the address bar/toolbar to pause or resume gestures. The icon changes to a gray slashed icon with an **OFF** badge while paused; tap it again to turn swipes back on.
6. To change settings, open the extension's **options page** from its entry on the Extensions/Manage Extensions screen (the extension's details/options entry). There you'll find the **Swipe sensitivity** slider and the **Preview animations** switch.
7. If gestures do nothing on a page, check the extension's site access: **Extensions icon → the text under Swipe Preview → Always on all sites** (Vivaldi lets you restrict extensions per site).
8. Reload any tabs that were already open before installing, so the content script is injected.

### Option B — Desktop Chrome / Chromium / Edge

1. Unzip `swipe-preview.zip`.
2. Open `chrome://extensions` (or `edge://extensions`).
3. Enable **Developer mode**.
4. Click **Load unpacked** and select the `swipe-preview` folder.
5. Click the **Swipe Preview** toolbar icon to toggle gestures on/off (paused shows a gray slashed icon and **OFF** badge). Open settings from the extension's **Extension options** (right-click the toolbar icon → **Options**, or `chrome://extensions` → **Details** → **Extension options**).
6. Reload any already-open tabs.

You can also drag the unzipped `swipe-preview` folder onto the extensions page in some Chromium builds.

> Minimum browser version: Chrome/Chromium 102 (the extension uses `chrome.storage.session` and session-scoped `declarativeNetRequest` rules). **Chrome/Chromium 120+** is recommended — it adds `CloseWatcher`, which makes the Android system Back button/gesture close a preview cleanly even on a freshly opened tab that the user has not tapped yet. Vivaldi for Android 8.2+ ships a newer Chromium engine and includes this support.

---

## Try it with the bundled demo

The `demo/` folder contains a mobile-styled test page with local links, an image link, and external sites that normally block embedding.

```bash
cd demo
python3 -m http.server 8080
```

- **Desktop:** open `http://localhost:8080/` in the browser where the extension is loaded.
- **Android (Vivaldi):** keep the phone and computer on the same Wi-Fi and open `http://<computer-LAN-IP>:8080/` on the phone (for example `http://192.168.1.20:8080/`). If it doesn't connect, check the computer's firewall.

On the demo page:

- Swipe **right** on **"Local demo article"** → the full-screen preview slides up showing `article.html`; the address bar/tab stays on the demo page.
- Swipe **left** on the same link → `article.html` opens in a new tab.
- Swipe **right** on the **image** → previews `sample.svg`.
- Swipe **right** on **MDN Web Docs** → MDN sends `X-Frame-Options: DENY`, but the preview still loads because frame-blocking headers are relaxed only for that tab while the preview is open.
- Drag **vertically** starting on a link → the page scrolls normally and no preview opens.
- Drag only a short distance → nothing happens; a normal tap still opens the link normally. Adjust how far is "short" with the **Swipe sensitivity** slider on the extension's options page.
- Tap the **Swipe Preview** toolbar icon → it shows **OFF** and swipes pause; tap again to resume.
- With a preview open, try each closing method: tap **×**, drag the preview header down, press the browser **Back** button, or press **Esc** on a keyboard. The demo page should still be at the same scroll position afterwards.
- Tap the **copy icon** in the preview bar to copy the full link URL; the icon briefly changes to a green check.
- Use the **↗** button in the preview header (or **Open in new tab** in the fallback card) to open the previewed URL in a real tab.

> Opening the demo directly via `file://` also works if you enable **Allow access to file URLs** on the extension's details page; serving it over HTTP avoids that step.

---

## How to use

### Gestures

Start the drag **on the link itself** (text, image inside a link, card, button-like link, etc.).

| Gesture | Action |
| --- | --- |
| Drag **left → right** (horizontal) | Opens the link in the full-screen preview in the **same tab** |
| Drag **right → left** (horizontal) | Opens the link in a **new tab** |
| Drag vertically / diagonally | Cancels gesture tracking; normal page scrolling |
| Short drag / tap | Normal click/tap behavior |

Details:

- A gesture activates after about **14 px** of horizontal travel that clearly dominates vertical movement (1.25× ratio). Until then, vertical scrolling wins.
- Release threshold is set by the **Swipe sensitivity** slider (default **50** → **16% of viewport width**, clamped to **52–110 px**, about **62 px** on a 390 px-wide phone). Lower sensitivity requires a longer drag (up to about 1.65×, clamped to 180 px); higher sensitivity needs a shorter drag (down to about 0.55×, clamped to 32 px). On a 390 px phone that's roughly **103 px** at 0 vs **34 px** at 100.
- A pill indicator appears at the top while dragging: blue **"Preview" → "Release to preview"** for rightward drags, orange **"New tab" → "Release for new tab"** for leftward drags. Releasing before "Release…" cancels.
- A synthetic click/context menu right after a swipe is suppressed, so the gesture doesn't also trigger the link's normal tap action.
- On desktop, mouse drag works the same way as touch (handy for testing).
- Only `http:` and `https:` links are handled. `mailto:`, `tel:`, `javascript:`, `data:`, `file:`, `ftp:` and `#hash` links keep their normal behavior.

### Closing the preview

| Method | Notes |
| --- | --- |
| Tap the **×** button | In the preview header (top-left) |
| Drag the preview header downward | More than ~110 px closes the preview |
| Browser **Back** button / gesture | Closes only the preview and keeps the current page, including on a freshly opened tab — even after tapping links inside the preview |
| **Esc** key | Desktop/keyboard |

Because the preview covers the full viewport, there is no dimmed strip outside it to tap; use **×**, the header drag, browser Back, or **Esc**.

Closing always returns you to the same page, at the same scroll position, in the same tab — the page stays where it was the whole time, with no jump to the top and no scroll-back afterwards. Focus is restored, and the temporary frame-header rule for that tab is removed.

### Copy URL

- Tap the **copy icon** (two overlapping squares) in the preview bar to copy the **full** previewed URL to the clipboard — even though the bar itself only displays the short host (e.g. `cnn.com`).
- The icon briefly turns into a green check and the button label changes to "Link copied".
- Copying uses `navigator.clipboard.writeText` when the page context allows it, with a hidden-textarea + `document.execCommand('copy')` fallback for non-secure (`http://`) pages or browsers that deny the async Clipboard API.

### Opening in a new tab

- Swiping right-to-left opens the link via `chrome.tabs.create({ url, active: true })`.
- Inside an open preview, the header's **↗** button (and the fallback card's **Open in new tab** button) opens the original previewed URL in a new tab and closes the preview.
- Links clicked *inside* the embedded preview navigate within the preview frame; `target="_blank"` links inside the frame open as popups/new tabs per the iframe sandbox permissions.

### On/off control at the extension icon

Clicking (tapping) the extension's toolbar/extension-list icon toggles swipe gestures directly — no popup opens on click.

- **On:** normal blue icon, no badge, tooltip/title says gestures are on.
- **Off:** gray desaturated icon with a slash and an **OFF** badge; the tooltip/title says gestures are off.
- Turning gestures off cancels any in-progress gesture and closes an open preview; swipes do nothing until turned back on.
- The state is persisted in `chrome.storage.sync` under `enabled` (default `true`), so all open tabs react immediately and the icon stays in sync after a service-worker restart or browser restart.

Because the icon click is now the on/off control, there is no toolbar popup. Settings live on the extension's **options page** (`options.html`).

### Settings (options page)

Open the options page from the browser's Extensions screen for Swipe Preview (**Extension options** / details), or on desktop right-click the toolbar icon → **Options**. All settings are stored in `chrome.storage.sync` and apply to already-open tabs immediately:

- **Swipe sensitivity** (`sensitivity`, slider 0–100, step 5, default **50**): how far you must drag a link horizontally before releasing triggers a preview or new tab.
  - It scales the baseline release threshold (16% of viewport width, clamped 52–110 px): **0** = Low, longer swipe (about 1.65× baseline, up to 180 px); **50** = Balanced (original behaviour, ~62 px on a 390 px phone); **100** = High, shorter swipe (about 0.55× baseline, down to 32 px, ~34 px on a 390 px phone).
  - The badge shows the current band (**Very low — long swipe**, **Low — longer swipe**, **Balanced**, **High — shorter swipe**, **Very high — short swipe**), and the value saves as soon as you release the slider. The pill indicator's "Release to preview" / "Release for new tab" state uses the same threshold immediately.
- **Preview animations** (`animations`, switch, default **on**): controls the open/exit animation of the preview.
  - **On:** the preview slides up over **0.78 s** (the original 0.28 s plus 0.5 s) with a **0.74 s** backdrop fade, and slides back down over **0.78 s** on exit (including header-drag close). The close animation is shortened only when the OS requests reduced motion.
  - **Off:** the preview appears and disappears instantly — no slide, no fade, no delay. Closing removes the overlay in the same tick (the sheet is never left animating out), and opening shows the full-screen preview immediately.
  - Toggling it while a preview is open takes effect right away for the next close.
- The options page also shows whether gestures are currently on or paused and repeats the quick tips; the on/off control itself stays on the extension icon.

---

## How it works

```
swipe-preview/
├── manifest.json       MV3 manifest (action click = on/off, options_ui = settings)
├── background.js       Service worker: toolbar-icon on/off + icon/badge/title, DNR session rule, new-tab creation, cleanup
├── content.js          Gesture detection, sensitivity thresholds, preview sheet UI, iframe, history/scroll handling
├── frame-agent.js      Subframe agent: CloseWatcher bridge for the preview iframe
├── options.html/css/js Options page: swipe sensitivity slider + preview animations switch, status and tips
└── icons/              Generated PNG icons (16, 32, 48, 128) plus gray slashed *-off.png variants
demo/
├── index.html          Mobile-first test page
├── article.html        Local embeddable article used as preview target
└── sample.svg          Image used as an image-link target and illustration
```

### Gesture + preview overlay

`content.js` is injected at `document_idle` into top-level http/https pages (`all_frames: false`). It listens for `touchstart`/`touchmove`/`touchend` in the capture phase and finds the nearest `<a>`/`<area>` via `event.composedPath()` (so links inside open Shadow DOM are found). While a horizontal gesture is active, `touchmove` is prevented so the page does not scroll. Mouse events are also supported.

A small `frame-agent.js` is injected into every subframe at `document_start` (`all_frames: true`). It stays dormant unless the top-frame content script completes a `postMessage` handshake with the preview iframe; once activated, it holds a `CloseWatcher` inside the previewed page's frame, forwards Back-close requests to the top frame, and reports the frame's First Contentful Paint so the loading overlay can stay up until the page actually has content.

The preview is built in an isolated Shadow DOM host (`#swipe-preview-extension-root`) attached to `<html>`, with:

- a fixed, full-viewport overlay at `z-index: 2147483647` with a dimmed backdrop behind the sheet (visible during slide-up/drag transitions);
- a bottom-anchored `.sheet-wrap` with `height: 100vh; height: 100dvh;` and a full-width, full-height slide-up sheet that respects top/bottom safe-area insets; the open/close slide runs for `PREVIEW_ANIMATION_MS` = 780 ms (backdrop fade 740 ms), and an `.overlay.no-animation` class (set from the options page's **Preview animations** switch) disables those transitions and makes open/exit instant;
- a compact header bar with no grabber line, containing a close **×** button, a short hostname label (e.g. `cnn.com`; the full URL is kept in its tooltip), a **copy URL** button (copy icon → green check), and an **↗** open-in-new-tab button, plus a loading progress bar;
- a sandboxed iframe:
  `sandbox="allow-scripts allow-same-origin allow-forms allow-modals allow-popups allow-popups-to-escape-sandbox allow-downloads allow-presentation allow-storage-access-by-user-activation"`
  (intentionally **no** `allow-top-navigation`, so an embedded page cannot navigate the real tab);
- a themed loading overlay (spinner + progress bar) that stays visible until the previewed document reports its **First Contentful Paint** through `frame-agent.js`; only then does it fade out to show the page, so a blank iframe (white or dark) is never displayed while the network, parser, or site JavaScript is still working. If paint timing is unavailable, the iframe `load` event still reveals the page; a fallback card with an **Open in new tab** button appears if the frame fires `error`;
- a placeholder background behind the iframe that follows the browser color scheme — white in light mode, dark gray (`#111827`) in dark mode — as a safety net behind the loading overlay and for any frame that never reports paint timing.

No `innerHTML` is used for the extension UI, and the Shadow DOM keeps page CSS from leaking in.

### Loading-time optimizations

- **Warm the service worker on touchstart:** as soon as a drag starts on a link, the content script sends a lightweight `swipe-preview:warm` message so a suspended MV3 service worker has woken up and loaded its persisted state before the swipe finishes.
- **Overlap the DNR request with UI setup:** `swipe-preview:open` is sent before building the overlay, appending it, or pushing the history entry, so the background rule round-trip runs in parallel with DOM/style/layout and history work.
- **Preconnect to the link's origin:** starting a drag on a link adds a temporary `<link rel="preconnect" data-swipe-preview="preconnect">` hint for cross-origin targets (no request data is sent; the element is removed after 10 s) so DNS and TCP/TLS setup can begin during the drag.
- **Reveal on first content, not on a blind timer:** the loading overlay stays on top of the iframe until `frame-agent.js` reports First Contentful Paint from inside the previewed document; only then is the already-painted page revealed. Slow responses (DNS/TTFB/HTML) keep the spinner instead of exposing a blank white or dark page, while heavy pages whose full `load` event is delayed by ads, images, or analytics still reveal as soon as their first content paints. The loading progress bar stays active until `load` finishes. There is **no timeout fallback card** — a heavy page whose full `load` event takes longer than 10 seconds stays visible and usable instead of being covered by an "This site may block previews" card and then popping back later. The fallback card only appears when the iframe actually fires `error`, and the header's **↗** button is always available.
- **Cache the preview stylesheet:** the constructable `CSSStyleSheet` is compiled once and re-adopted on later previews instead of rebuilding the shadow styles on every open.

### Frame-blocking headers (DNR)

Many sites send `X-Frame-Options` and/or `Content-Security-Policy` headers that prevent them from loading in an iframe. While a preview is open, the background service worker installs **one session-scoped `declarativeNetRequest` rule** that:

- matches only `resourceTypes: ["sub_frame"]`;
- matches only the `tabIds` that currently have a preview open;
- removes `x-frame-options`, `content-security-policy`, and `content-security-policy-report-only` from response headers.

The content script sends `swipe-preview:open` before building the UI and awaits that acknowledgement (with a 1.8 s timeout) before setting `iframe.src`, so the DNR round-trip overlaps UI setup and the rule is in place before the frame request starts. Active preview tabs are persisted in `chrome.storage.session`; the rule is reconciled on worker start and removed when:

- the preview closes (`swipe-preview:close`),
- the tab closes (`tabs.onRemoved`),
- the tab navigates to a new top-level document (`webNavigation.onCommitted`, `frameId === 0`),
- the extension is installed/updated.

Sub-frame navigations are ignored so navigating inside the preview keeps the rule active. The rule is never left active for tabs without a preview, and no main-frame response headers are touched.

### History, scroll, and focus

- **Back closes the preview (fresh-tab safe):** opening pushes one history entry with a unique `__swipePreview` token (preserving any existing `history.state`) and records the entry's Navigation API key. On Chrome/Chromium 120+, `content.js` also creates a `CloseWatcher` when the preview opens. Android's system Back button/gesture is delivered to the focused frame's `CloseWatcher` as a close request before the browser falls back to history traversal; the close handler closes the preview and pops the preview entry with JavaScript `history.back()` (or `history.go(-steps)`). This matters on a freshly opened tab from a home page/speed dial: if the swipe did not grant sticky user activation, Chromium's history manipulation intervention marks same-document `pushState` entries as skippable, so a browser-level `GoBack()` would otherwise skip both the preview entry and the current page and jump back to the home page. A JavaScript history traversal is not subject to that skipping.
- **Iframe focus and navigation:** tapping inside the preview iframe moves focus into it, so `frame-agent.js` creates its own `CloseWatcher` there after the handshake and posts a close request to `content.js`; Back then still closes the whole preview instead of navigating the iframe or leaving the entry behind. The agent also reports the iframe's current joint-history index (`navigation.currentEntry.index`), so closing steps past any pages opened inside the preview plus the preview entry itself — no extra, apparently dead Back press is left in history.
- **Fallback / browser Back button:** on desktop or Chromium versions without `CloseWatcher`, Back pops the preview entry and fires `popstate`, which closes the preview. Closing through the UI, header drag, or Esc calls `history.back()` / `history.go(-steps)` with a short `popstate` suppression window so the page stays on the same URL and the preview entry is removed.
- **Keep-in-place scroll lock:** the extension never sets `overflow: hidden` on `<html>`/`<body>` and never writes host page scroll styles — several mobile browsers reset the document to the top when the root element becomes `overflow: hidden`, which is what forces a visible "scroll back" on exit. Instead, the full-viewport preview blocks background scrolling through input events while open (`wheel` and `touchmove` are cancelled on the host document, scroll keys such as Space/PageUp/PageDown/arrows are cancelled unless focus is on an interactive control, and the preview iframe uses `overscroll-behavior: contain`). A scroll guard stores `scrollX`/`scrollY` at open and, if the browser or a script still displaces the page while the preview is open (for example history scroll restoration or a programmatic `scrollTo`), snaps it back immediately behind the overlay with smooth scrolling temporarily disabled. The guard stays active through the closing slide-out and is removed in the same tick as the overlay, so the page is already at its exact original offset when revealed — no post-close scrolling, even on pages with `scroll-behavior: smooth`.
- **Focus:** the preview sheet receives focus on open. On close, focus returns to the previously focused element only if it is a real element (never `<body>`/`<html>`, which can reset scroll on some mobile browsers), with `preventScroll`.

---

## Permissions and privacy

| Permission | Why it is needed |
| --- | --- |
| `storage` | `storage.sync` stores the on/off state (`enabled`), swipe sensitivity (`sensitivity`) and preview animations (`animations`); `storage.session` remembers which tabs have a preview open so the DNR rule survives service-worker restarts |
| `declarativeNetRequest` | Session-scoped rule that relaxes frame-blocking headers only for sub-frames in tabs with an open preview |
| `webNavigation` | Detects top-level navigation in a tab so a stale preview's rule is cleaned up |
| `clipboardWrite` | Lets the preview bar's copy button write the link URL to the clipboard, including the `execCommand('copy')` fallback on non-secure pages |
| `<all_urls>` host permission | Content script runs on any http/https page so links can be swiped anywhere; DNR `modifyHeaders` requires host permissions for the requests it modifies |

Privacy notes:

- No analytics, telemetry, tracking, ads, or external servers. No data is collected or transmitted anywhere.
- No remote code: all scripts are bundled in the extension.
- The only network requests are the normal requests made by the browser to load the page you swipe on (inside the preview iframe or new tab).
- The DNR rule only exists while a preview is open, only for `sub_frame` requests, and only in the tab(s) showing a preview. It is removed on close, tab close, top-level navigation, and extension install/update.
- The preview iframe is sandboxed without top-navigation permissions, so a previewed page cannot redirect or replace the tab you are on.

---

## Known limitations

- **Official Chrome for Android cannot run extensions.** Use Vivaldi 8.2+ on Android (or another Chromium browser that permits unpacked extensions), or desktop Chrome/Chromium.
- **Some sites still refuse to be embedded.** The DNR rule removes the usual `X-Frame-Options` and CSP response headers, but the following can still prevent or break a preview:
  - JavaScript frame-busting (`if (top !== self) top.location = ...`) or scripts that refuse to run in a sandboxed iframe.
  - Sites that require third-party cookies / storage access (blocked by default in modern browsers), or require top-level navigation (e.g., many login flows, payment pages, some banks and Google properties).
  - The **host page's own CSP** (`frame-src` / `child-src` restricting which URLs may be framed). The rule only modifies sub-frame *response* headers, not the embedding page's CSP.
  - Sites that inspect `Sec-Fetch-Dest` / referrer or use anti-embedding logic.
  - If the frame shows the browser's own error page (e.g., "refused to connect") or the site renders blank, use the header **↗** button or the fallback card's **Open in new tab** button. The fallback card appears only if the iframe emits `error`; some blocked frames still fire `load` with an error document and therefore won't trigger the fallback card automatically. There is intentionally no load-timeout card because slow sites whose full `load` event is delayed by subresources are already rendering and usable.
- **Links inside iframes are not intercepted**, so swiping a link that lives inside an embedded frame on the host page does nothing. Links inside the *preview* iframe work normally inside the preview (`frame-agent.js` runs in subframes only for the preview iframe's close bridge).
- **Browser-restricted pages:** content scripts cannot run on `chrome://`, `vivaldi://`, `edge://`, the browser's new-tab page, the Chrome Web Store, or built-in PDF viewer pages. Links opened from those pages are unaffected.
- **Edge-swipe conflicts on Android:** some browsers/Android versions use edge swipes for Back/Forward navigation. Start swipes on the link itself, away from the extreme screen edges. If your browser's edge-swipe setting interferes, adjust it in the browser's navigation settings.
- **Previewed page layout:** the preview fills the entire viewport. Sites with fixed desktop layouts (that ignore mobile viewports) may look small or require horizontal scrolling inside the preview on a phone, as they would in a narrow window.
- **One preview at a time per tab.** Opening a preview while another is open is ignored.
- **History interactions and Back on older browsers:** pressing Back to close fires `popstate` on the host page, which pages with their own history/popstate logic may react to. Closing via **×**, header drag, **Esc**, or the `CloseWatcher` path calls `history.back()` / `history.go(-steps)` internally and suppresses its own `popstate`, but a page with aggressive custom history handling (for example one that cancels `pushState` via the Navigation API or pushes its own entries while the preview is open) could still be affected. Opening a preview pushes a same-URL history entry, so the browser's Back button closes the preview rather than leaving the page. The fresh-tab safeguard relies on `CloseWatcher` (Chromium 120+, used by the Android system Back button/gesture and by the target Vivaldi Android 8.2+ engine); on Chromium 102–119, or a browser UI whose Back control bypasses Chromium's close-request path, Back falls back to the history entry and popstate, and a tab that has never received any user activation may still be subject to Chromium's history-skipping intervention.
- **Non-http(s) links, downloads, and special schemes** (`mailto:`, `tel:`, `javascript:`, `blob:`, `data:`, `file:`, `ftp:`, `#fragment`) are ignored by design and retain their normal tap behavior.
- **`file://` pages:** content scripts need **Allow access to file URLs** enabled in the extension's details page to run on local files. Serving the demo over HTTP avoids this.
- **Vivaldi Android is newer to extensions:** extension support on mobile is still maturing; if a preview iframe or the options page misbehaves on a particular Vivaldi build, update Vivaldi and test with the bundled demo page.
- **Options-page entry points vary by browser build:** the extension cannot add its own separate always-visible settings button on the Android extensions list; settings are reached through the browser's standard extension options entry for Swipe Preview. On desktop Chromium you can also right-click the toolbar icon → **Options**.
- **New-tab popup blocking:** the primary path uses the background worker's `chrome.tabs.create`, which is not subject to popup blockers. Only if messaging the background fails does the content script fall back to `window.open`, which may be blocked (showing a "Pop-up blocked" toast).

---

## Verification

The extension was validated in **Chrome for Testing 159** (the same Chromium engine as desktop Chrome) using Playwright automation against the bundled demo page:

- **Mobile emulation:** 390×844 viewport, DPR 2, touch enabled — 127 checks passed, covering:
  - touch swipe right on a text link → preview opens in the same tab, the preview sheet fills exactly 100% of the viewport (full width and height, `x=0, y=0`), and the iframe loads the target;
  - the preview bar is compact (53 px including its border: no grabber line), shows only the short host (e.g. `127.0.0.1:port`, `developer.mozilla.org`; `www.` stripped) instead of the full URL/path, and keeps the full URL in its tooltip;
  - the **copy URL** button sits in the bar, copies the full previewed URL to the clipboard, and switches to its "copied" check state/label;
  - the host page's position never changes: opening the preview does not modify inline `overflow` styles on `<html>`/`<body>`, `scrollY` stays at its saved offset (e.g. 706) while open, a programmatic scroll to the top while open (even with `scroll-behavior: smooth` on the host) is snapped back immediately and the host's inline `scroll-behavior` is preserved, and `scrollY` sampled at 0/60/120/220/360/700 ms during and after closing stays exactly 706 (no jump, no post-close scroll-back);
  - tapping the top strip of the full-screen preview does not dismiss it (the old 90% tap-outside strip is gone);
  - DNR session rule is present only while open, scoped to `sub_frame` and the correct tab id, and removes XFO + CSP; it is removed after every close path;
  - closing via the **×** button, browser Back, header drag, and **Esc**;
  - swipe left opens a new tab at the link URL and leaves no preview/rule behind;
  - vertical drag scrolls the page and doesn't open a preview; short drag does nothing; indicator states ("Preview" / "Release to preview") update correctly and dragging back below threshold cancels;
  - image link preview and links inside open Shadow DOM;
  - MDN (`X-Frame-Options: DENY` / strict CSP) loads inside the preview thanks to the DNR rule, and the **↗** button opens it in a new tab;
  - toolbar icon on/off control: the action has a click toggle handler with no popup, badge is empty and the title says "on" initially, toggling sets the **OFF** badge and "off" title and the options page shows the paused status, disabled gestures do not open a preview, and toggling back clears the badge and restores swipes;
  - **Swipe sensitivity** slider on the options page: defaults to 50 / **Balanced**; setting it to 100 persists to `storage.sync`, shows **Very high — short swipe**, and a 40 px swipe opens the preview; setting it to 0 persists, shows **Very low — long swipe**, rejects an 80 px swipe and opens on a 120 px swipe; resetting to 50 persists;
  - preview animation timing: default sheet slide transition is `0.78s` (0.28 s + 0.5 s) and backdrop fade is `0.74s` (0.24 s + 0.5 s); an animated close is still sliding out at 300 ms and finishes after ~0.78 s;
  - **Preview animations** switch on the options page: turning it off adds `no-animation` to the overlay, gives the sheet a `0s` transition, opens the preview already at its final full-screen position (`y=0`, 390×844, identity transform) with no transition delay, and closes by removing the host synchronously (0 hosts immediately after tapping **×**, DNR rule cleaned up); turning it back on removes `no-animation` and restores `0.78s`/`0.74s`;
  - **fresh-tab Back regression:** a new tab navigated from a `localhost` home page to a cross-site target with `userGesture:false` CDP evaluation (sticky activation confirmed `false`) opens the preview via raw touch swipe without gaining activation (history length 3 → 4, `history.state` has the preview token); the `CloseWatcher` close path closes only the preview, leaves the URL on the target page and clears `history.state`, and the next real `chrome.tabs.goBack()` navigates normally to the home page. A second fresh-tab check taps a link inside the preview iframe (focus moves into the frame, joint history length grows to 5), then closes via the frame agent's `CloseWatcher` path: the preview closes, the URL stays on the target, `history.state` is cleared, and the next browser Back goes to the home page (no dead preview entry);
  - normal tap still navigates natively; no page errors or console errors.
- **Loading performance:** a slow-page probe whose HTML paints immediately but whose image delays `load` by 3 s switches the overlay to `.revealed` (loading overlay faded out, progress bar still active) as soon as First Contentful Paint is reported, and transitions to `.loaded` when the slow resource finishes; this also passed for a cross-origin preview frame. A slow-response probe whose HTML itself was delayed 2 s kept the themed loading overlay fully visible with no `.revealed`/`.loaded` state at 1 s, then revealed the page only after content arrived. A second probe with an 11.5 s delayed resource confirmed the revealed page stays visible past 10 s with the fallback card never shown, then switches to `.loaded` when the resource finishes. A no-cache local probe confirmed the `swipe-preview:open` request/ack is overlapped with overlay setup and that the background rule is installed before the iframe request.
- **Dark-mode loading placeholder:** screenshot pixel checks against a page whose HTML response was delayed 3 s (before the first-content change) confirmed the blank iframe area renders as `#111827` (`rgb(17, 24, 39)`) in dark color-scheme and pure white in light color-scheme; that placeholder remains as a safety net behind the loading overlay.
- **Desktop viewport:** 1280×800 with mouse drag — 22 extra checks passed, including mouse swipes both directions, full-viewport sheet geometry (1280×800 at `0,0`), compact bar height and short-host display on a `target="_blank"` link (`httpbin.org`), the host page not scrolling under wheel or PageDown/Space while the preview is open, `mailto:` links being ignored, disabling the setting closing an open preview, and multi-tab DNR scoping (one rule containing both tab ids; closing one preview keeps the rule for the other; closing a tab removes its id and eventually the rule).

Not verified in this environment: installation on a physical Android device with Vivaldi 8.2+, and real Android system Back/predictive-back gestures (no compatible browser or Android device was available). The CloseWatcher Back path was exercised in headless Chrome for Testing through Chrome's native CloseWatcher close-request handling and the frame agent's iframe bridge; Vivaldi-specific install steps above follow Vivaldi's official "Extensions on Android" help page.

---

## Files

| Path | Purpose |
| --- | --- |
| `swipe-preview/` | Unpacked extension folder (load this in the browser) |
| `swipe-preview.zip` | Zip of the extension + README + demo; unzip before loading unpacked |
| `demo/index.html` | Mobile-first test page with text, image, local and external links |
| `demo/article.html` | Local article used as the preview target |
| `demo/sample.svg` | Image used as the image-link target |
| `README.md` | This documentation |

---

## Quick troubleshooting

| Symptom | Check |
| --- | --- |
| Nothing happens when swiping | Is the extension paused at the toolbar/extension icon (gray slashed icon and **OFF** badge)? Tap it to resume. Raise **Swipe sensitivity** in the options page if your drags are short. Does Vivaldi allow the extension on all sites? Reload the tab after installing. Are you starting the drag on the link? |
| Extension icon shows a slash / OFF badge | Gestures are paused. Tap the icon once to turn them back on. |
| Swipe scrolls the page instead | Make the drag more horizontal; a strongly vertical initial movement is treated as scrolling. |
| Preview shows an error / blank page | The site may be blocking frames. Tap **↗** in the preview header or **Open in new tab** in the fallback card. |
| Preview never opens, but new-tab swipe works | The site's page may have a CSP `frame-src` restriction or the site cannot be framed; check the browser console for the extension's content script errors. |
| Edge swipe goes Back instead | Start the gesture on the link, away from the screen edge, or disable browser edge-swipe navigation. |
| Can't find the settings page on Android | Tap the Extensions icon in Vivaldi's address bar, or menu → Tools → Extensions, then open Swipe Preview's **Extension options** / details entry. On desktop, right-click the toolbar icon → **Options**. |
