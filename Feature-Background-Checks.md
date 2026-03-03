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

# Background Checks
The Background Checks system is responsible for keeping your streamer data fresh. At regular intervals, the extension automatically checks every tracked streamer to update their live status, viewer count, thumbnails, and alert state — all without interrupting your browsing.

What This Feature Does
- Runs scheduled background checks at a configurable interval
- Updates live/offline status for all tracked streamers
- Refreshes viewer counts and thumbnails (Twitch)
- Sends alerts when someone goes live
- Resets the real‑time countdown after each check
- Works across all profiles and tabs
- Uses interaction detection to avoid interrupting active browsing

## Interaction Detection
To keep the experience smooth, the extension detects when you’re actively interacting with the UI:
- Dragging the toggle button
- Opening or navigating the panel
- Typing in search
- Editing settings
- Scrolling through long lists

When interaction is detected:
- Background checks may delay slightly
- The extension avoids updating UI elements mid‑interaction
- Once you stop interacting, the check resumes normally
This prevents flicker, layout shifts, or interruptions while you’re using the interface.

## How It Works
- A timer counts down to the next scheduled check
- When the timer reaches zero:
- The extension fetches live data from Twitch and Kick
- Viewer counts and thumbnails update
- New alerts are triggered if someone just went live
- The countdown resets
- Interaction detection ensures updates happen at safe moments
Everything runs quietly in the background.
