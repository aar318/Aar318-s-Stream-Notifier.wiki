
# Desktop Notifications
Desktop Notifications let the extension alert you the moment a streamer goes live — even if your browser is minimized or you’re on another tab. Notifications include a rich title, body text, platform icon, and a clickable link that opens the stream instantly.

On first install (extension version only), the extension automatically requests notification permission so alerts work right away.

## Automatic First‑Run Permission Request
(Extension Only)
When you install the browser extension for the first time:
- The extension automatically asks for desktop notification permission
- This ensures alerts can appear immediately
- You only need to grant permission once
- If permission is denied, the extension will show a reminder in Settings
This step is not required in userscript mode, since userscripts cannot request notification permission automatically.

## Rich Desktop Notifications
When a streamer goes live, the extension shows a full desktop notification with:
### Title
- The streamer’s name
- Platform indicator (Twitch, Kick, or Both)
### Body Text
- “Streamer is now live”
- Optional viewer count
- Optional game/category (Twitch only)
### Icon
- Twitch or Kick logo
- Or the unified “Both” icon for cross‑platform streamers
### Click‑to‑Open
Clicking the notification:
- Opens the streamer’s page in a new tab
- Works even if the browser is minimized
- Respects your platform preference (Twitch vs Kick)
