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

<img width="279" height="236" alt="image" src="https://github.com/user-attachments/assets/e834d2bf-2f8f-4071-8663-1c6b5c8d494a" />

# Refresh Configuration
Reloads all settings, streamer lists, exclusions, and UI preferences from storage without requiring a page reload or browser restart.

## Purpose of Refreshing
Refreshing the configuration is useful when:
- You imported a config and want to ensure everything is applied immediately
- You edited settings in another tab or window
- You’re debugging or testing changes
- Something looks out of sync (e.g., UI not updating after a storage change)
- You want to force a clean reload without resetting anything
This feature acts as a soft reload of the extension’s internal state.

## What Refresh Config Does
When triggered, the extension:
- Re-reads all values from chrome.storage.local (or GM storage)
- Rebuilds the streamer list
- Re-applies exclusions
- Re-applies UI settings (opacity, density, dark mode, accent color, etc.)
- Re-initializes platform filters
- Re-syncs profiles and notification history
- Repositions the floating button if needed
It does not delete or modify any data — it only reloads what already exists.
