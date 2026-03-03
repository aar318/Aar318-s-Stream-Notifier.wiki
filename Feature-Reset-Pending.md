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

<img width="520" height="232" alt="image" src="https://github.com/user-attachments/assets/cc94567c-86a3-4223-88cf-0e73260b9368" />

# Reset Pending Actions
Clears all stored “No” responses from group notifications so the extension can re‑detect and re‑prompt cross‑platform merge suggestions.

## What This Feature Solves
When the extension detects that a Twitch streamer and a Kick streamer appear to be the same person, it prompts you with a merge suggestion. If you click No, the extension remembers that choice so it doesn’t keep asking you again.
Over time, these “No” responses can accumulate, which may prevent new or corrected merge suggestions from appearing.
Resetting pending actions clears this memory so the extension can:
- Re-detect potential cross‑platform matches
- Re-prompt you with merge suggestions
- Correct earlier “No” decisions
- Handle renamed or rebranded streamers
- Re-evaluate imported streamer lists
This is especially useful after importing a config or adding many new streamers.

## What Reset Pending Actions Does
When triggered, the extension:
- Clears the internal list of “No” responses to merge prompts
- Allows all merge suggestions to appear again
- Does not modify your streamer list
- Does not merge anything automatically
- Does not affect alerts, exclusions, or UI settings
It resets only the decision memory related to merge prompts.
