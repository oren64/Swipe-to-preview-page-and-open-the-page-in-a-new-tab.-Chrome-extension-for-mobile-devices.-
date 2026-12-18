# Swipe Preview and Open in New Tab

A mobile-first Chrome (Manifest V3) extension that lets you **swipe right on a link to preview it in the same tab** and **swipe left on a link to open it in a new tab**.

- **Drag left → right** on a link: opens a full-screen (100% width and height of the viewport) in-page preview over the current page, without leaving the tab.
- **Drag right → left** on a link: opens the link in a new tab.
- **Copy URL:** a copy button in the preview bar copies the previewed link to the clipboard.
- **On/off at the extension icon:** tap the toolbar/extension icon to pause or resume swipe gestures. While paused the icon is grayed out with a slash and an **OFF** badge.
- **Swipe sensitivity slider:** tune how far you need to drag before a swipe triggers a preview or new tab.
- Works with text links, image links, relative links, `target="_blank"` links, and links inside open Shadow DOM.
- Closing a preview returns you to the same page at the same scroll position.
