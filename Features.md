Front End (UI / User Experience)
- Adjustable opacity sliders for button and panel
- Audio preview button with volume slider on live streamer rows
- Batch "Add detected streamers" popup with default platform selector
- Clickable streamer rows that open streams in new tabs
- Custom color picker with Reset Defaults and Randomize buttons
- Dark mode toggle with system preference fallback
- Debug log output box (when enabled)
- Draggable floating toggle button with live online count badge
- Favorite star system that sorts favorites to the top
- Holiday theme preview button displaying current and next holidays with dates - [[Holiday Overview|Holiday-Themes]]
- Holiday-themed seasonal button styles and emojis - [[Holiday Overview|Holiday-Themes#Supported-Holidays-&-Theme-Windows]]
- Inline Kick iframe live preview for active streams
- Mobile bottom-drawer panel with backdrop on small screens
- "NEW" pulsing animation and badge on newly live streamers
- Platform-specific accent colors (Twitch purple, Kick green)
- Platform filter buttons (All, Twitch, Kick, Both)
- Position lock button next to the toggle button
- Quick "+ Add this Page" button on Twitch and Kick channel pages
- Responsive grid layouts adapting to screen size and orientation
- Search bar for filtering streamers by name
- Settings tab with all toggles, sliders, import/export, and factory reset
- Simple UI mode that hides advanced buttons
- Streamer cards with status dot, thumbnail, viewer count, and last alert time
- Tabbed panel interface (Streamers, Exclusions, Settings)
- View density modes: Full, Compact, Mini

Back End (Core Logic & Data Management)
- Automatic follower scraping with auto-scroll on following pages
- Cross-platform "both" tracking and pending merge suggestions
- Debounced saving of all settings and streamer lists
- Exclusion list with wildcard and path pattern matching
- Factory reset with confirmation subpanel
- Multi-profile system with per-profile notification history
- Persistent storage (GM_* or chrome.storage.local)
- Real-time countdown for next background check
- Scheduled background streamer status checks with interaction detection
- Smart notification cooldown and duplicate prevention

Notifications
- Automatic first-run desktop notification permission request (extension only)
- Custom sound alert for favorite streamers (URL or local file)
- Desktop notifications with rich body, icon, and click-to-open link
- Group notification threshold to prevent spam
- Notification permission request button in settings

Mobile & Responsive Features
- Automatic mobile drawer mode on screens ≤ 950px
- Responsive column counts based on orientation (portrait/landscape)

Extension-Specific Features
- Live count badge updates in the extension icon
- Real-time cross-tab synchronization via storage.onChanged
- Background API requests via runtime messaging