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

🎉 Holiday Theme System Overview
The extension includes a built‑in seasonal theming engine that automatically updates UI colors, icons, and styling based on the current date. This system is powered by a structured list of holidays, each defined with:
- A CSS class applied to the <body> tag
- An emoji used for UI flair
- A target date (fixed or calculated)
- A range window (how many days before/after the date the theme should activate)

<h2>📅 Supported Holidays &amp; Theme Windows</h2>

Holiday | Emoji | Activation Window | Notes
-- | -- | -- | --
Christmas | 🎄 | 12 days | Covers the lead‑up to December 25.
Lunar New Year | 🧧 | 15 days | Uses January 25 as a reference date.
New Year’s Day | 🎉 | 6 days | Activates around January 1.
Groundhog Day | 🦫 | 1 day | February 2 only.
Ash Wednesday | ✝️ | 4 days | Calculated date based on Easter.
Easter | 🐰 | 7 days | Uses the computed Easter date for the current year.
April Fools’ Day | 🤡 | 1 day | April 1 only.
Earth Day | 🌍 | 1 day | April 22 only.
Cinco de Mayo | 🌮 | 1 day | May 5 only.
Mother’s Day | 🌹 | 3 days | Calculated second Sunday in May.
Armed Forces Day | 🇺🇸 | 3 days | Third Saturday in May.
Flag Day | 🇺🇸 | 1 day | June 14 only.
Father’s Day | 👔 | 3 days | Calculated third Sunday in June.
Hispanic Heritage Month | 🇲🇽 | 35 days | Runs mid‑September through mid‑October.
Hanukkah | 🕎 | 12 days | Uses December 18 as reference.
Martin Luther King Jr. Day | 👑 | 2 days | Around January 20.
Presidents’ Day | 🇺🇸 | 2 days | Around February 20.
Valentine’s Day | ❤️ | 4 days | Around February 14.
St. Patrick’s Day | ☘️ | 4 days | Around March 17.
Memorial Day | 🇺🇸 | 5 days | Uses May 25 as reference.
Juneteenth | ✊ | 1 day | June 19 only.
Independence Day | 🎆 | 5 days | Around July 4.
Labor Day | 🇺🇸 | 2 days | Uses September 1 as reference.
Halloween | 🎃 | 7 days | Covers the week around October 31.
Veterans Day | 🇺🇸 | 2 days | Around November 11.
Thanksgiving | 🦃 | 7 days | Uses November 25 as reference.


🎨 Holiday Preview System
The extension also includes a Holiday Preview panel inside the settings menu. This preview automatically identifies the next upcoming holiday based on today’s date and displays a small summary card showing:
- The holiday’s emoji
- The exact calendar date it will activate
- The range window (how many days before/after the date the theme will appear)
This gives users a quick, visual way to understand which seasonal theme is coming up next and when it will take effect.

Example:
<img width="282" height="96" alt="{50CDF837-0D7D-4B0C-B4E9-4CA0ED298BC2}" src="https://github.com/user-attachments/assets/128c2d7c-af38-47ef-8328-7a4a5e1a43bc" />
