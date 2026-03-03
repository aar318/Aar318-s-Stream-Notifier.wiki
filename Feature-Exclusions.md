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
<img src="https://github.com/user-attachments/assets/af8c8a6a-580b-4dc7-8511-4c5f40985426" width="48%" alt="Exclusion List Example 1" />
<img src="https://github.com/user-attachments/assets/aa2d8fc4-fa70-41f3-8d4e-6709897fd609" width="48%" alt="Exclusion List Example 2" />
</div>

# Exclusion List
The Exclusion List lets you block specific domains, pages, or URL patterns from being detected by the extension. This is useful when you want the Stream Notifier to ignore certain sites, embedded players, or pages that shouldn’t trigger streamer detection.

What This Feature Does
- Allows you to add domains, full URLs, or patterns
- Supports wildcards (*) for flexible matching
- Supports path‑based patterns to target specific sections of a site
- Prevents the extension from scanning or detecting streamers on excluded pages
- Updates instantly and saves automatically
- Works across both Twitch and Kick, as well as any other supported pages

## Wildcard & Pattern Matching
The exclusion system supports powerful matching rules:
Wildcard Matching
Use * to match any characters.
Examples:
- *.twitch.tv — excludes all Twitch subdomains
- kick.com/*/clips — excludes all Kick clip pages
- *embed* — excludes any URL containing “embed”

## Path Pattern Matching
Target specific sections of a site.
Examples:
- twitch.tv/directory/* — excludes all category pages
- kick.com/*/about — excludes all “About” pages
- */popout/* — excludes pop‑out players

## Exact Matches
You can also enter full URLs for precise control.
Example:
- https://www.twitch.tv/somechannel/videos
