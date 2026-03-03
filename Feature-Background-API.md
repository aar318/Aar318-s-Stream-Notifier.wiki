<div style="display: flex; gap: 12px; margin-bottom: 20px; align-items: center;">

  <a href="https://streamelements.com/hor318/tip" target="_blank"
     style="
       display: inline-block;
       padding: 10px 18px;
       background: #ffdd57;
       color: #000;
       font-weight: bold;
       border-radius: 6px;
       text-decoration: none;
       font-size: 16px;
       transition: transform 0.15s ease;
     "
     onmouseenter="this.style.transform='scale(1.15)'"
     onmouseleave="this.style.transform='scale(1)'">
    ☕ Donate (StreamElements)
  </a>

  <a href="https://ko-fi.com/M4M81VBQPJ" target="_blank" style="display: inline-block;">
    <img src="https://storage.ko-fi.com/cdn/kofi3.png?v=3"
         alt="Support me on Ko-fi"
         width="120" height="35" />
  </a>

</div>

# Background API Requests
The extension performs all API requests in the background using runtime messaging, ensuring fast, reliable data fetching without blocking the UI. This allows the panel to stay smooth and responsive while the background script handles Twitch and Kick lookups behind the scenes.

What This Feature Does
- Sends all Twitch and Kick API requests through the background script
- Uses runtime messaging to communicate between the panel and background
- Keeps the UI responsive by offloading network work
- Ensures consistent behavior across tabs and profiles
- Centralizes rate‑limiting, cooldown logic, and error handling
- Supports cross‑platform merged streamers and multi‑profile setups

## Why Background Requests Matter
By moving API calls to the background script, the extension:
- Avoids blocking the panel during network activity
- Prevents duplicate requests from multiple open tabs
- Ensures all tabs share the same up‑to‑date data
- Keeps cooldowns, timestamps, and notification history consistent
- Allows background checks to run even when the panel is closed
It’s the backbone of the extension’s real‑time behavior.

## How Runtime Messaging Works
- The panel sends a message to the background script:
- “Fetch Twitch status for these streamers”
- “Check Kick live state”
- “Update viewer counts”
- “Run a full background check”
- The background script performs the API requests
- Handles rate limits
- Applies cooldown logic
- Merges cross‑platform data
- Updates per‑profile history
- The background script sends the results back to the panel
- Live/offline status
- Viewer counts
- Thumbnails (Twitch)
- Category/game info
- Alert triggers
- The panel updates the UI instantly without ever freezing
Everything is asynchronous and optimized for smooth performance.
