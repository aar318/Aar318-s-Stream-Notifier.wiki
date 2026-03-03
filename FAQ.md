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

# FAQ & Troubleshooting
Below are some common questions users may have when getting started with Aar318’s Stream Notifier.
This page will grow over time as more feedback comes in.

## General Questions
### What does Stream Notifier do?
It monitors your favorite Twitch and Kick streamers in the background and alerts you when they go live.
You can view a compact dashboard, filter by platform, preview audio, and customize the interface to your liking.
### Does it work on both Twitch and Kick?
Yes — the extension supports:
- Twitch
- Kick
- Or both at the same time
You can also merge duplicate streamer entries across platforms.
### Is my data stored anywhere online?
No.
All streamer lists, settings, profiles, and preferences are stored locally on your device.
Nothing is uploaded to external servers.

## Installation & Setup
### How do I install the extension?
The Chrome Web Store link will be added here once the extension is approved.
### Why don’t I see the Stream Notifier icon after installing?
You may need to pin the extension:
- Click the puzzle‑piece icon
- Find Stream Notifier
- Click the pin icon
This keeps it visible in your toolbar.
### Why is the floating button not appearing?
A few possibilities:
- You may have excluded the current domain
- The extension may be disabled
- You may be in a browser profile where the extension isn’t installed
Try refreshing the page or checking your exclusions list.

### Notifications
Why am I not receiving desktop notifications?
Make sure:
- Notifications are allowed for your browser
- You granted permission during setup
- The streamer isn’t on cooldown
- You didn’t disable notifications in Settings
### What is the notification cooldown?
To prevent spam, the extension won’t send repeated alerts if a streamer rapidly disconnects and reconnects.
You can adjust this behavior in Settings.

## Streamers & Profiles
### How do I add streamers?
You can:
- Use the “+ Add this Page” button on Twitch or Kick
- Add them manually
- Use the batch “Add detected streamers” popup
### What are profiles?
Profiles let you create separate streamer lists — for example:
- Gaming
- Work‑safe
- Late‑night streamers
- Event‑only
Switching profiles instantly changes your dashboard.
### Why is a streamer showing as offline when they’re live?
This can happen if:
- The platform API is delayed
- The streamer recently went live
- You hit a rate limit
- The background check hasn’t run yet
The dashboard shows a countdown to the next check.

## UI & Customization
### Can I hide advanced UI elements?
Yes — enable Simple UI Mode in Settings to hide advanced buttons and reduce clutter.
### How do I change the accent color?
You can choose:
- Twitch purple
- Kick green
- Both
- Or a fully custom color using the color picker
### Can I move the floating button?
Yes — drag it anywhere on the screen.
You can also lock its position to prevent accidental movement.

## Troubleshooting
### The extension stopped updating — what should I do?
Try:
- Refreshing the page
- Opening the dashboard to reset the background timer
- Checking if the extension is disabled
- Restarting your browser
### My settings didn’t save. Why?
Settings save automatically using debounced storage.
If they didn’t save:
- Your browser may have cleared extension data
- You may be using a private/incognito window
- Storage permissions may be restricted
### The audio preview isn’t working.
This can happen if:
- The streamer is offline
- The browser blocked autoplay
- You’re on a restricted site (e.g., YouTube, corporate domains)
Try clicking the preview again or enabling autoplay for the extension.

# Still Need Help?
If you run into issues not covered here, feel free to open an issue on GitHub or reach out with details.
This FAQ will expand as more users start using the extension.
