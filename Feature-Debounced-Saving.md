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

# Debounced Saving
Debounced Saving ensures that all your settings, streamer lists, and UI preferences are saved efficiently without slowing down the browser. Instead of writing to storage every time something changes, the extension waits briefly and then saves everything in a single, optimized batch.

What This Feature Does
- Collects rapid changes (like adding/removing streamers or toggling settings)
- Waits a short moment before saving
- Writes everything to storage once, instead of dozens of times
- Prevents UI freezes caused by frequent storage operations
- Ensures all data — settings, streamer lists, exclusions, positions — stays in sync
- Works across all tabs, including Streamers, Exclusions, and Settings
