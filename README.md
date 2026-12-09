# RobRun Leaderboard Viewer

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-2563eb?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0d9488?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-b45309?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-0284c7?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-0369a1?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
</div>

Welcome to **RobRun Leaderboard Viewer**, a lightweight, cross‑platform desktop application that lets you monitor and explore the live leaderboards of the popular *RobRun* racing game. Designed with both casual fans and competitive analysts in mind, this tool fetches real‑time data from the official RobRun API, presents it in a clear, sortable table, and offers a handful of visual enhancements to help you spot trends, compare players, and keep track of your own progress. The project is open‑source, fully documented, and extensible – feel free to fork, contribute, or adapt it to your own workflow.

---

## Overview

RobRun Leaderboard Viewer (RRLV) connects securely to the official RobRun REST endpoints, parses the JSON utility, and renders the information in a modern, responsive UI built with Electron and React. The application runs on Windows, macOS, and Linux without requiring any additional runtime installations. All network traffic is performed over HTTPS, and the viewer respects the rate‑limiting policies defined by the RobRun service.

Key design goals include:

* **Simplicity** – a single executable per platform that launches instantly.
* **Performance** – incremental updates keep the UI snappy even when the leaderboard contains thousands of entries.
* **Extensibility** – a plug‑in architecture enables developers to add custom data visualisations or export formats.
* **Reliability** – comprehensive error handling, automatic reconnection, and a local cache ensure the viewer works even when the network is temporarily unavailable.

Whether you are a player eager to see where you stand, a streamer looking for on‑screen leaderboards, or an analyst building statistical models, RRLV provides a clean, professional interface that eliminates the need to manually parse raw API responses.

---

## Key Features

- **Live Data Refresh** – Automatic polling every 15 seconds (configurable) with smooth UI updates.
- **Sortable & Filterable Table** – Click any column header to sort ascending/descending; use the filter bar to search by player name, team, or country.
- **Customizable Columns** – Enable or disable individual data fields (e.g., speed, lap time, points) via the Settings panel.
- **Theme Support** – Choose between Light, Dark, or System theme; the UI adapts automatically to the OS setting when “System” is selected.
- **Historical Snapshot Export** – Export the current leaderboard view to CSV or JSON for offline analysis.
- **Player Profile Pop‑over** – Hover over a name to see a compact card with recent race results, avatar, and personal bests.
- **Notifications** – Desktop alerts when you enter the top 100, or when a watched player moves up or down.
- **Offline Cache** – The last successful fetch is stored locally; on startup the viewer displays the cached data while retrieving fresh information.
- **Plug‑in Framework** – Write JavaScript plug‑ins that can add new columns, visual charts, or integration with third‑party services (e.g., Discord rich presence).
- **Internationalisation (i18n)** – UI strings are externalised; community translations are welcome via the `locales/` directory.
- **Accessibility** – Full keyboard navigation, ARIA labels, and high‑contrast mode for visually impaired users.

---

## Configuration

All configuration options are stored in a JSON file located at:

- **Windows:** `%APPDATA%\RobRunLeaderboardViewer\config.json`
- **macOS:** `~/Library/Application Support/RobRunLeaderboardViewer/config.json`
- **Linux:** `~/.config/RobRunLeaderboardViewer/config.json`

Below is a sample configuration with explanations for each field:

```json
{
 "apiBaseUrl": "https://api.robrun.com/v1",
 "pollIntervalSeconds": 15,
 "maxRetries": 5,
 "retryBackoffMs": 2000,
 "theme": "system", // options: "light", "dark", "system"
 "defaultColumns": [
    "rank",
    "playerName",
    "team",
    "country",
    "points",
    "bestLapTime"
 ],
 "notifications": {
    "enabled": true,
    "topThreshold": 100,
    "watchedPlayers": ["SpeedySam", "TurboTina"]
 },
 "export": {
    "defaultFormat": "csv",          // options: "csv", "json"
    "outputDirectory": "./exports"
 },
 "plugins": [
    "plugins/discordPresence.js"
 ],
 "locale": "en-US"
}
```

**Important configuration notes**

| Field | Description | Recommended Values |
|-------|-------------|--------------------|
| `apiBaseUrl` | Base URL for the official RobRun API. Do **not** modify unless the API endpoint changes. | default (as shown) |
| `pollIntervalSeconds` | How often the viewer queries the leaderboard. Lower values give fresher data but increase network traffic. | 10‑30 |
| `maxRetries` | Number of reconnection attempts after a failed request. | 3‑5 |
| `retryBackoffMs` | Milliseconds to wait before each retry, multiplied exponentially. | 2000 |
| `theme` | Visual theme selection. | `"system"` for automatic OS sync |
| `defaultColumns` | Ordered list of columns displayed on launch. | Customize to your workflow |
| `notifications.topThreshold` | Rank at which a desktop alert is triggered. | 100 |
| `watchedPlayers` | Array of player names that you wish to monitor closely. | Any valid usernames |
| `export.defaultFormat` | Preferred export format for snapshots. | `"csv"` or `"json"` |
| `plugins` | Paths (relative to the executable) of plug‑in scripts to load at startup. | Empty array if none |
| `locale` | Language/region code for UI localisation. | `"en-US"` by default |

After editing `config.json`, restart the application for changes to take effect. The viewer validates the file on launch and will fall back to defaults if any required field is missing or malformed, logging a warning to the console.

---

## Usage Steps

1. **Download & Install**
 - Obtain the appropriate package for your operating system from the *Releases* page.
 - Extract the archive to a location of your choice. No installer is required; the executable runs directly.

2. **First Launch**
 - Double‑click `RobRunLeaderboardViewer` (or run `./RobRunLeaderboardViewer` from a terminal on macOS/Linux).
 - The application creates the configuration directory and a default `config.json` if none exists.

3. **Connecting to the Leaderboard**
 - Upon start‑up the viewer attempts to fetch the latest leaderboard data.
 - If the request succeeds, the main window populates with a table of players, ranks, and statistics.
 - If the request fails (e.g., network outage), the cached snapshot is displayed and a status banner informs you of the connectivity issue.

4. **Navigating the Table**
 - **Sorting:** Click any column header to toggle ascending/descending sort.
 - **Filtering:** Use the text box above the table to type a player name, team, or country; the view updates instantly.
 - **Column Management:** Open the Settings (gear icon) → *Columns* tab to enable/disable columns or reorder them via drag‑and‑drop.

5. **Viewing Player Details**
 - Hover over a player’s name to reveal a pop‑over card.
 - Click the name to open a dedicated *Player Profile* pane on the right side, showing recent races, personal bests, and a small performance chart.

6. **Exporting Data**
 - Click the *Export* button (down‑arrow icon) in the toolbar.
 - Choose *CSV* or *JSON* and specify a filename or accept the auto‑generated name.
 - The file is saved to the directory defined in `config.json` (`./exports` by default).

7. **Setting Up Notifications**
 - Open Settings → *Notifications*.
 - Toggle the master switch, set the *Top Threshold* rank, and add any usernames you wish to watch.
 - When a watched player moves up or down, a native desktop notification appears.

8. **Using Plug‑ins**
 - Place your JavaScript plug‑in file inside the `plugins/` folder.
 - Add the relative path to the `plugins` array in `config.json`.
 - Restart the viewer; the plug‑in’s `initialize(context)` function will be called with a safe API object.

9. **Changing Language**
 - In Settings → *General*, select your preferred language from the dropdown.
 - The UI refreshes instantly; missing translations fall back to English.

10. **Quitting**
    - Use the standard OS window controls or press `Ctrl+Q` (`Cmd+Q` on macOS).
    - The application saves the current UI state (selected columns, filter text, etc.) for the next session.

---
