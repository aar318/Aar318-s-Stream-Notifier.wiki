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

<img width="335" height="210" alt="image" src="https://github.com/user-attachments/assets/ac87db33-295a-4a6e-8dc3-b7fd18dabc0d" />

# Live Count Badge Updates
The extension updates the browser’s toolbar icon with a live streamer count badge, giving you an at‑a‑glance indicator of how many streamers are currently live — even when the panel is closed. The badge updates automatically whenever background checks run or live statuses change.

What This Feature Does
- Shows the number of live streamers directly on the extension icon
- Updates instantly whenever live statuses change
- Clears the badge when no one is live
- Uses color cues to make the badge easy to spot
- Works across all tabs and profiles
- Syncs with background checks and cooldown logic

## How Badge Updates Work
- The extension calculates the number of live streamers
- The background script sends the updated count to the extension action
- The badge updates with:
- Text — the number of live streamers
- Color — green when active, gray when zero
- Tooltip — “X streamers live”
- When the count returns to zero:
- The badge text is cleared
- The tooltip updates to “No streamers live”
Everything updates in real time as background checks run.

## Badge Behavior
Live Streamers > 0
- Badge shows the count
- Badge background turns green
- Tooltip displays “X streamers live”
No Live Streamers
- Badge text is cleared
- Badge background becomes gray
- Tooltip displays “No streamers live”
During Profile Switching
- Badge updates to reflect the active profile’s live count
- No flicker or delay
During Background Checks
- Badge updates immediately after each check
- Works even if the panel is closed
