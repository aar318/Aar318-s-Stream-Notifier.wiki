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

<img width="279" height="236" alt="image" src="https://github.com/user-attachments/assets/b62e3855-88b1-4195-9d40-91d2a6537ca3" />

# Reset Alerts
Clears all stored notification history so the extension can send fresh alerts for every streamer as if they were being checked for the first time.

## Purpose of Resetting Alerts
Resetting alerts is useful when:
- You want to receive notifications again for streamers who recently went live
- You’ve been testing notifications and want a clean slate
- You imported a configuration and want alerts to trigger immediately
- You’re switching profiles and want all alerts to behave as “new”
- You want to clear cooldowns without waiting for them to expire
This action resets the internal “last notified” timestamps for all streamers.

## What Reset Alerts Does
When triggered, the extension:
- Clears the notification history for all streamers
- Removes cooldown timestamps
- Allows every streamer to trigger a notification again the next time they are detected live
- Does not modify streamer lists, settings, exclusions, or profiles
It is a non-destructive reset that affects only alert history.
