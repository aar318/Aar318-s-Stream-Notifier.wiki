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

# Persistent Storage
The extension uses persistent storage to save all your data — streamer lists, settings, exclusions, profiles, positions, and notification history — so everything stays exactly the way you left it, even after closing your browser or restarting your computer.
Depending on where you’re running the project (userscript or browser extension), the storage system automatically switches to the correct backend.

What This Feature Does
- Saves all settings and preferences automatically
- Stores your tracked streamers list
- Keeps exclusions, profiles, and UI positions persistent
- Remembers notification history per profile
- Uses debounced saving to avoid performance issues
- Works across sessions, tabs, and browser restarts

## Storage Backends
Userscript Mode (Tampermonkey)
Uses the built‑in GM_* storage APIs:
- GM_setValue — saves data
- GM_getValue — loads data
- GM_deleteValue — removes data
This provides isolated, script‑level storage that persists across all pages where the userscript runs.

Extension Mode (Chrome / Firefox)
Uses chrome.storage.local (or the equivalent browser API):
- Stores all data in the extension’s local storage area
- Persists across sessions and browser restarts
- Works with background messaging for safe reads/writes
- Automatically cached for fast access
The system detects the environment and chooses the correct storage method without any user action required.

## What Gets Stored
Persistent storage covers:
- Streamer lists
- Favorites
- Profiles and per‑profile data
- Exclusions
- Settings and UI preferences
- Toggle button position
- Notification history
- Scraped follower lists
- View density, filters, and themes
Everything you configure is saved automatically.
