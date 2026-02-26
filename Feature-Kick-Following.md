<div style="margin-bottom: 20px;">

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
    ☕ Donate
  </a>

</div>

<div style="display: flex; flex-wrap: wrap; gap: 10px;">

  <a href="https://github.com/user-attachments/assets/d143bda1-026c-419b-b760-73835e2a0f7e">
    <img src="https://github.com/user-attachments/assets/d143bda1-026c-419b-b760-73835e2a0f7e" width="48%" alt="Kick Following Import Button" />
  </a>

  <a href="https://github.com/user-attachments/assets/a383ab92-1404-44ab-90f7-3acd064198c3">
    <img src="https://github.com/user-attachments/assets/a383ab92-1404-44ab-90f7-3acd064198c3" width="48%" alt="Kick Following Page Example" />
  </a>

</div>

# Kick Following Import
Imports your full list of followed Kick streamers by opening your Kick Following page and letting the extension detect them automatically. You then complete the import using the Add Detected Streamers popup.

## What Kick Following Import Does
This feature opens your Kick Following page in a new tab and begins detecting every streamer you follow as you scroll. The detected names are collected and made available inside the extension’s Add Detected Streamers popup.
### This is especially useful when:
- Setting up the extension for the first time
- Migrating to a new browser or device
- Rebuilding your streamer list after a reset
- Keeping your Kick and extension lists aligned

# How It Works
### When you click Import Kick Following, the extension:
- Launches your Kick Following page
- Detects followed streamers as they load
- Stores them temporarily as “detected streamers”
- Avoids duplicates
- Preserves existing Twitch/Kick merges
- Triggers merge suggestions when names match Twitch entries
### To finish the import, open the extension and click:
Add Detected Streamers → Import All
## This uses the same interface as the Batch Add feature:
[[Feature-Batch-Add]]

All detection happens locally in your browser.
