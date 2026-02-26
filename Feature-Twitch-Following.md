
<div style="display: flex; flex-wrap: wrap; gap: 10px;">
<a href="https://github.com/user-attachments/assets/f9181640-832b-4968-89f4-416e3a8df4d1"><img src="https://github.com/user-attachments/assets/f9181640-832b-4968-89f4-416e3a8df4d1" width="48%" alt="Twitch Following Import Button" /></a>
<a href="https://github.com/user-attachments/assets/b76f8c87-059d-452e-9fe4-4a499ac952e8"><img src="https://github.com/user-attachments/assets/b76f8c87-059d-452e-9fe4-4a499ac952e8" width="48%" alt="Twitch Following Page Example" /></a>
</div>

# Twitch Following Import
Imports your full list of followed Twitch streamers by opening your Twitch Following page and letting the extension detect them automatically. You then complete the import using the Add Detected Streamers popup.

# What Twitch Following Import Does
This feature opens your Twitch Following page in a new tab and begins detecting every streamer you follow as you scroll. The detected names are collected and made available inside the extension’s Add Detected Streamers popup.
## This is especially useful when:
- Setting up the extension for the first time
- Migrating to a new browser or device
- Rebuilding your streamer list after a reset
- Keeping your Twitch and extension lists aligned

## How It Works
### When you click Import Twitch Following, the extension:
- Launches your Twitch Following page
- Detects followed streamers as they load
- Stores them temporarily as “detected streamers”
- Avoids duplicates
- Preserves existing Twitch/Kick merges
- Triggers merge suggestions when names match Kick entries
## To finish the import, open the extension and click:
Add Detected Streamers → Import All
## This uses the same interface as the Batch Add feature:
[[Feature-Batch-Add]]

All detection happens locally in your browser.
