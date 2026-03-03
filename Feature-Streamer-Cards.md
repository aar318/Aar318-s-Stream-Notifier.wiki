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

<div style="display: flex; flex-wrap: wrap; gap: 10px;">
<img src="https://github.com/user-attachments/assets/87bf48d9-b506-4efe-93a8-3e740dbe9f65" width="48%" alt="Streamer Card Example 1" />
<img src="https://github.com/user-attachments/assets/0e74962d-cdce-42c9-9ea0-75d91fde3a15" width="48%" alt="Streamer Card Example 2" />
<img src="https://github.com/user-attachments/assets/add61dee-5b52-4891-aeee-34d954522794" width="48%" alt="Streamer Card Example 3" />
<img src="https://github.com/user-attachments/assets/22d2e9b5-1169-4103-94cb-6033d61b4b50" width="48%" alt="Streamer Card Example 4" />
</div>

# Streamer Cards
Streamer Cards are the core of the Stream Notifier interface. Each card gives you a quick snapshot of a streamer’s current status, making it easy to see who’s live, how many viewers they have, and when you were last alerted.

What Each Streamer Card Shows
## Status Dot
A small colored dot indicates whether the streamer is currently live:
- Green — Live
- Gray — Offline
- Yellow — Recently live or updating

## Thumbnail
Displays the streamer’s current preview image (Twitch only).
Kick thumbnails are not available due to platform restrictions.

## Viewer Count
Shows how many viewers the streamer currently has, updated during each background check.

## Last Alert Time
Displays when you were last notified that the streamer went live.
This helps you avoid duplicate alerts and track recent activity.

## Additional Features
- Works with Favorites, Accent Colors, Responsive Grid, and Iframe Previews
- Clicking a card opens the stream in a new tab
- Cards update automatically as the extension checks for live status
- Newly added streamers show the NEW badge and a brief highlight flash
