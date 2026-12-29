Scoreboard

Scoreboard is a full-screen, TV-friendly sports dashboard designed for 1920×1080 displays and always-on kiosks. It pulls live scores, division standings, schedules, team statistical leaders, and breaking news directly from ESPN's public endpoints for MLB, NBA, NHL, and NFL—all in a single self-contained HTML file with no backend required.

Each person who opens the app gets their own independent setup. All team selections and display preferences are saved locally in the browser via localStorage and can be backed up or shared using JSON export/import.

Features

All Sports 2×2 Overview: Track your favorite MLB, NBA, NHL, and NFL teams at a glance with last game results, upcoming matchups (including opponent record and division standing), and team leaders.

Dedicated Single-Sport Views: Click any sport card or top navigation tab (MLB, NBA, NHL, NFL) for full division standings, detailed game scorecards, game leaders, and season statistical leaders.

Retro Live Scoreboards:

MLB: Fenway Park–style manual metal-tile linescore with B-S-O indicator lights, infield base-runner diamond LEDs, current pitcher/batter cards, and a last-play bar.

NBA: Arena cabinet LED scoreboard with game clock, shot clock, possession indicator, team fouls, automatic BONUS badges, timeouts, quarter lamps, and last-play bar.

NHL: Broadcast ice cabinet with time remaining, SOG, SAVES, FOW, PIM, T.O., individual red PP (Power Play) LED indicator bulbs, period lamps, and last-play bar.

NFL: Broadcast cabinet with game clock, play clock, possession football icon, down & distance, ball spot, timeouts, challenges, penalties, sacks, interceptions, quarter lamps, and last-play bar.

Offseason Command Center: Automatically displays when a league is in its offseason, featuring a live countdown (DAYS : HRS) to Opening Day / Tip-Off / Puck Drop / Kickoff, key offseason dates, prior season recap, and a scrolling team wire headline.

Dual-Lane Broadcast News Ticker: Continuously scrolling team headlines, extended wire reports, and upcoming schedule notes at the bottom of the screen. Hover over either lane to pause scrolling.

API & Service Status Diagnostics: Built-in health checks for all six ESPN API endpoints and the team logo CDN, automatically tested when the app launches and individually re-testable inside Settings.

Smart Auto-Sizing & CRT Mode: Long stat lines automatically step down in font size to prevent clipping, and an optional CRT Television Mode adds scanlines, an RGB phosphor grille, curved bezel framing, and subtle glow.

Getting Started

Because Scoreboard runs completely in the browser, there is nothing to install or compile.

Open via GitHub Pages (Recommended):
Navigate to the repository's GitHub Pages URL in a modern web browser (Chrome, Edge, Safari, or Firefox). If an index.html redirect is present, it will automatically launch the latest scoreboard page.

Or Run Locally:
Download the latest HTML file (e.g., scoreboard.html) and double-click it to open in your browser.

For the best experience on a TV or wall monitor, press F11 (Windows/Linux) or Control + Command + F (macOS) to enter full-screen mode.

Navigation & Controls

Switch Views: Click ALL SPORTS, MLB, NBA, NHL, or NFL in the top header bar. On the All Sports screen, you can also click any team card directly to open that sport's page.

Home Button: Returns to the main project menu.

Settings Gear (⚙): Opens the scrollable Followed Teams Settings modal.

Keyboard: Press Esc to close the Settings modal, or Enter / Space to activate a focused card or button.

Customizing Your Settings

Click the Settings Gear (⚙) icon in the top-right corner to open the compact, scrollable settings window and personalize your dashboard:

Followed Teams: Choose your favorite team for MLB, NBA, NHL, and NFL from all 30/32 official teams per league. Live logo previews update as you select.

Auto-Cycle Pages: Check Enable Auto-Cycle to automatically rotate between views (ALL SPORTS, MLB, NBA, NHL, NFL). You can set how many minutes to spend on each page individually (1–15 minutes) or choose SKIP.

CRT Television Mode: Toggle Enable CRT Look for a vintage cathode-ray tube appearance.

Live Game Polling Interval: Choose how often active live games refresh scores, clocks, plays, and leaders (every 10–60 seconds).

API & Service Status: View live connectivity and latency (ms) for MLB, NBA, NHL, and NFL scoreboards, the Division Standings API, and the ESPN Team Logos CDN.

All services are automatically tested when the app first opens, so results are ready the first time you open Settings.

Click any individual status pill (e.g., OK (16), OK, or FAILED) to re-test just that service, or click ↻ TEST & REFRESH to re-check all six at once.

The number in parentheses next to OK indicates how many items were returned (e.g., games on the slate or conference groups).

Preview Live Mode: Click PREVIEW LIVE in the modal footer to preview how the retro live scoreboards and ticking clocks look even when your teams aren't currently playing.

Click SAVE & APPLY TEAMS to save your changes and refresh live data.

Backing Up & Sharing Settings (JSON)

Your preferences are stored in your browser's localStorage, so they stay private and persist between sessions on the same device. To back them up or move them to another TV/browser:

Export: Open Settings and click ⬇ EXPORT JSON to download scoreboard_config.json.

Import: Open Settings on another device and click ⬆ IMPORT JSON to load your saved scoreboard_config.json.

Reset: Click RESET TO DEFAULTS to restore the default teams and settings.

Display & TV Kiosk Notes

Responsive 1920×1080 Scaling: Displays at 1280px wide or larger use a fluid full-bleed 100vw × 100vh layout. Smaller TV browser viewports automatically scale a virtual 1920×1080 stage to fit with zero scrollbars.

Burn-In Protection: The viewport applies a subtle pixel shift every 4 minutes to help protect OLED and plasma displays during extended viewing.

Troubleshooting

Scores or logos not loading? Open Settings → API & Service Status to see which endpoint is failing, and click its status pill to retry. Also make sure your browser has internet access and isn't blocking requests to site.api.espn.com or a.espncdn.com.

Settings didn't save? Confirm your browser allows localStorage for the site (private/incognito windows clear saved settings when closed).

Want to double-check a live scoreboard layout? Use Settings → PREVIEW LIVE: ON to test all four sport cabinets at any time.
