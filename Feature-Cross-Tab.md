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

# Cross‑Tab Synchronization
Cross‑Tab Synchronization keeps all open tabs perfectly in sync by listening for changes in persistent storage. Whenever one tab updates streamer data, settings, profiles, exclusions, or notification history, every other tab updates instantly — no refresh required.
This ensures the extension behaves consistently across your entire browser.

What This Feature Does
- Uses storage.onChanged to detect updates in real time
- Syncs streamer lists, settings, exclusions, and profiles across all tabs
- Keeps live status, viewer counts, and thumbnails consistent
- Updates the badge count everywhere at once
- Prevents duplicate alerts when multiple tabs are open
- Ensures profile switching is reflected instantly across tabs

## How It Works
- Any tab writes new data to persistent storage
- Streamer goes live
- Background check completes
- User edits settings
- Profile changes
- Exclusions updated
- The browser fires a storage.onChanged event in every other tab
- Each tab receives the updated data and:
- Refreshes the UI
- Updates live/offline states
- Recalculates badge counts
- Applies new settings or exclusions
- Syncs notification history
- Everything stays perfectly aligned without manual refreshes
This creates a seamless, multi‑tab experience.
