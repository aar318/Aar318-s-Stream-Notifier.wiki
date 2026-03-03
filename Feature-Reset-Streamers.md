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

<img width="279" height="236" alt="image" src="https://github.com/user-attachments/assets/52ea3095-21b0-4c2a-bdd4-32b2635eabde" />

# Reset Streamers
Clears your entire streamer list—including Twitch, Kick, and merged “Both” entries—returning the extension to a clean, empty state ready for fresh detection or manual additions.

## Why Resetting Streamers Exists
Streamer lists can grow large, become outdated, or accumulate duplicates over time. Resetting the list is helpful when:
- You want to start over with a clean slate
- You imported a configuration and want to rebuild the list manually
- You’re switching profiles and want a fresh environment
- You’re troubleshooting merge issues or incorrect live statuses
- You want to re-run follower imports from Twitch or Kick
This action removes only the streamer list and nothing else.

## What Reset Streamers Does
When triggered, the extension:
- Deletes all saved streamers
- Removes Twitch, Kick, and “Both” entries
- Clears any associated metadata (live status, last notified, merge info)
- Leaves all other settings untouched
- Keeps exclusions, UI settings, profiles, and notification history intact
It is a destructive action, but only for the streamer list itself.
