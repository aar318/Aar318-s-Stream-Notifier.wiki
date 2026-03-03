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

  <a href="https://github.com/user-attachments/assets/a9e588e5-51e6-4b33-befb-444d8a93dc5f">
    <img src="https://github.com/user-attachments/assets/a9e588e5-51e6-4b33-befb-444d8a93dc5f" width="48%" alt="Import Config Button" />
  </a>

  <a href="https://github.com/user-attachments/assets/38d3f49c-1f98-4da7-b331-042f749d5daf">
    <img src="https://github.com/user-attachments/assets/38d3f49c-1f98-4da7-b331-042f749d5daf" width="48%" alt="Merge or Replace Prompt" />
  </a>

</div>

# Import Configuration
Loads a previously exported configuration file and restores your settings, streamer lists, exclusions, profiles, and UI preferences.

## Purpose of Importing
Importing a configuration allows you to:
- Restore a backup
- Transfer your setup to another browser or device
- Sync settings between multiple profiles or machines
- Recover from a factory reset
- Apply a shared configuration from someone else
The extension reads the JSON file you exported earlier and applies its contents to your current environment.

## What Can Be Imported
The imported JSON may include:
- Streamers (Twitch, Kick, and merged “Both” entries)
- Exclusions list
- Profiles and notification history
- UI settings (opacity, density, dark mode, accent color, etc.)
- Platform filters
- Holiday theme settings
- Button position and lock state
- All extension‑specific settings
Everything is restored exactly as it was at the time of export.

## Merge vs Replace
When importing, you can choose how the data is applied:
### Merge (Recommended for most users)
- Combines the imported data with your existing data
- Keeps your current streamers, exclusions, and settings
- Adds any new items from the imported file
- Updates matching items without deleting anything
This is ideal when you want to add new streamers or settings without losing your current setup.
### Replace (Full overwrite)
- Deletes your current configuration
- Replaces everything with the imported file
- Equivalent to a full restore from backup
This is ideal when you want a clean reset or are moving to a new device.

## How to Import
- Open the Settings tab
- Scroll to Data Management
- Click Import Config
- Select your .json file
- Choose Merge or Replace when prompted
The extension will immediately apply the imported settings.
