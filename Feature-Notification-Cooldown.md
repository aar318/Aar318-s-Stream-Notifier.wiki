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

# Notification Cooldown
The Notification Cooldown system prevents you from receiving repeated or unnecessary alerts. When a streamer goes live, the extension sends one clean notification — then intelligently suppresses duplicates until the cooldown expires or the streamer goes offline again.

What This Feature Does
- Applies a smart cooldown after each live alert
- Prevents duplicate notifications during the same live session
- Avoids re‑alerting when switching pages or opening new tabs
- Respects per‑profile notification history
- Works across Twitch, Kick, and cross‑platform merged streamers
- Ensures alerts only fire when someone newly goes live

## How Cooldown Works
### 1. Streamer Goes Live
- You receive a notification
- The extension records the timestamp
- A cooldown period begins
### 2. During Cooldown
The extension will not send another alert if:
- You open a new tab
- You refresh the page
- You switch profiles
- You revisit the streamer’s page
- The background check runs again and the streamer is still live
This prevents alert spam and keeps notifications meaningful.
### 3. After Cooldown
Once the cooldown expires:
- The extension is allowed to notify again
- But only if the streamer has gone offline and then live again
- Continuous live sessions never trigger repeated alerts
This ensures alerts reflect new activity, not ongoing streams.

## Duplicate Prevention Logic
The system checks:
- Last alert time
- Current live status
- Whether the streamer ever went offline
- Profile‑specific history
- Cross‑platform merges (Twitch + Kick)
A streamer must transition from offline → live to trigger a new alert.
Anything else is ignored.
