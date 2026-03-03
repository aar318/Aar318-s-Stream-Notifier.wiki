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

  <a href="https://github.com/user-attachments/assets/81273042-762f-4180-9c4c-e889143b0ba8">
    <img src="https://github.com/user-attachments/assets/81273042-762f-4180-9c4c-e889143b0ba8" width="48%" alt="Export Config Button" />
  </a>

  <a href="https://github.com/user-attachments/assets/66e23ddf-4d99-43b9-900f-007fc933ce7a">
    <img src="https://github.com/user-attachments/assets/66e23ddf-4d99-43b9-900f-007fc933ce7a" width="48%" alt="Exported JSON File Example" />
  </a>

</div>

# Export Configuration
Saves all current settings, streamer lists, exclusions, profiles, and UI preferences into a downloadable JSON file.

## Purpose of Exporting
Exporting your configuration lets you:
- Back up your entire setup
- Transfer your settings to another browser or device
- Share a profile or configuration with someone else
- Restore your layout after reinstalling the extension
Everything is bundled into a single JSON file that can later be imported using Import Config.

## What Gets Exported
The exported JSON includes:
- Streamer list (Twitch, Kick, and merged “Both” entries)
- Exclusions list
- Profiles and their notification history
- UI settings (opacity, density, dark mode, simple UI, accent color, etc.)
- Platform filters
- Holiday theme settings
- Button position and lock state
- All extension‑specific settings
This ensures a complete snapshot of your environment.

## How to Export
- Open the Settings tab
- Scroll to the Data Management section
- Click Export Config
- A .json file will download automatically
You can store this file anywhere or import it later on any device running the extension.
