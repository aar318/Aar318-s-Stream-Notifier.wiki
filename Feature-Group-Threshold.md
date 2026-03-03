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

# Group Notification Threshold
The Group Notification Threshold prevents alert spam when multiple streamers go live at the same time. Instead of firing a separate desktop notification for every single streamer, the extension groups them together and sends a single, clean summary alert once the threshold is reached.

What This Feature Does
- Detects when several streamers go live within a short window
- Groups them into one combined notification
- Prevents rapid‑fire alert spam
- Shows a summary like “3 streamers just went live”
- Still respects favorites, custom sounds, and cooldown logic
- Works across Twitch, Kick, and cross‑platform merged streamers

# How Grouping Works
## 1. Streamers Go Live Close Together
If multiple streamers go live within the same background‑check cycle:
- The extension collects them
- It waits briefly to see if more appear
- It prepares a combined alert
## 2. Threshold Reached
Once the number of new live streamers hits your configured threshold:
- A single grouped notification is sent
- The notification includes:
- Total number of streamers
- A short summary
- A click‑to‑open link to the Streamers tab
## 3. Cooldown Applies
After the grouped alert:
- No additional grouped notifications fire until the cooldown resets
- Individual alerts remain suppressed for that cycle
This keeps everything clean and non‑intrusive.
