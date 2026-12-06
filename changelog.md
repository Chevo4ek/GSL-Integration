# Changelog

## v0.1.1
<co>Work in progress — not released yet.</c>

- The list is re-downloaded at least every 6 hours, so fixes on the site that don't appear in the changelog (like a changed demon difficulty) reach the mod
- The "list updated" notification only appears when the list really changed
- If the list can't be updated, the GSL screen says it's showing the saved copy
- Unknown demon difficulties from the site are written to the log
- The "list updated" notification is remembered, so it still shows if you closed the game before seeing it
- The list is saved to disk only when it really changed
- New mod versions are also looked for while the game is running (every few hours, never during a level or in the editor), and the same version is only offered once per launch
- Internal cleanup: one place decides a level's rate/quality
- Level length and stars from the GD servers are refreshed once a week instead of being kept forever
- Fixed the memory use of the background slideshow: full-size screenshots no longer pile up in memory while the backgrounds change
- The list download can no longer loop forever if the site keeps saying there are more pages

## v0.1.0
<co>Work in progress — not released yet.</c>

- Moved to Geode v6 and Geometry Dash 2.2091 (the mod no longer runs on GD 2.2081)
- The updater refuses an update made for a different game or Geode version, so the mod can't break itself after a game update
- "Completed by" with no name and no account login no longer shows random levels
- Manual update check explains when an update is already downloading or the check failed

## v0.0.15
<co>Work in progress — not released yet.</c>

- If the list can't be downloaded (no internet or the site is blocked), the GSL screen says so instead of loading forever; press refresh to try again
- The GSL screen shows the list as soon as it finishes downloading, no need to reopen it
- The "list updated" notification no longer pops up while you play a level or use the editor — it shows after you leave

## v0.0.14
<co>Work in progress — not released yet.</c>

- Demon levels show their full type (Easy / Medium / Hard / Insane / Extreme Demon) instead of just "Demon", also with the face replacement turned off
- Fractional list points are shown in full (e.g. 0.5 instead of 0)

## v0.0.13
<co>Work in progress — not released yet.</c>

- Level page shows the list points under the rate (e.g. "350 pts")
- Your profile shows unofficial GSL points for list levels you completed; tap it to see how many levels count (only this save, not on the GSL site)

## v0.0.12
<co>Work in progress — not released yet.</c>

- Test release to check in-game updates

## v0.0.11
<co>Work in progress — not released yet.</c>

- Updates now come from the main GSL-Integration repository
- New versions are published automatically when changes land in main
- Repository tidied: original photos moved into resources, old file copies removed

## v0.0.10
<co>Work in progress — not released yet.</c>

- The favorites star on the level page sits right next to the list position and no longer touches the Play button

## v0.0.9
<co>Work in progress — not released yet.</c>

- The GSL button in level search joins the side button column, so it no longer overlaps buttons of other mods

## v0.0.8
<co>Work in progress — not released yet.</c>

- Fixed a crash when opening the GSL list (Geode's new GD data changed the list type number)

## v0.0.7
<co>Work in progress — not released yet.</c>

- "Completed by" also counts the level's verifier (verifications count as completions)

## v0.0.6
<co>Work in progress — not released yet.</c>

- New filters window like on the GSL site: Creator, Verifier, Level ID, Completed by, Victors (min/max), Rank range, Length, Quality, Favorites, Difficulty, Sort by
- Clear Filters button
- Favorites: star on the level page adds the level to your favorites
- Sort by "Most Victors"

## v0.0.5
<co>Work in progress — not released yet.</c>

- Levels with the plain "rate" rating keep the normal face without a feature frame
- Quality filter works: Rated / Featured / Epic / Legendary / Mythic (from the level's rate on the site)
- "Completed by" only counts players who reached the level's required percent

## v0.0.4
<co>Work in progress — not released yet.</c>

- Future Classic is now called <cg>Upcoming Levels</c> everywhere (short tag <cg>UL</c>)
- The updater refuses a release file that isn't actually a newer version
- New versions are published automatically

## v0.0.2
<co>Work in progress — not released yet.</c>

- Updates now come from the public GSL-Integration-Releases repository

## v0.0.1
<co>Work in progress — not released yet.</c>

### Level search and level page
- List positions under the difficulty face (<cy>#1 CL</c> or <cy>#1 Classic</c>)
- Demon faces and difficulty from the list
- List rate (Featured, Epic, ...) shown as the face frame and as text on the level page
- List points in the level stats
- Long song names no longer go over the level preview
- Works with the More Difficulties mod: its Casual/Tough/Cruel face no longer covers the list's demon face
- Round GSL button in the level search screen

### GSL screen
- Real level cards, 10 per page, sorted by list position
- Level screenshots in the background, smoothly changing every 30 seconds
- The level list always has its own blue background and separator lines (doesn't depend on texture packs)
- Fixed: blurred background showed blue edges and corners
- Background screenshots in full resolution (they looked blurry before)
- Search by level name — search bar is part of the list frame, like in the game's own lists
- The list frame is no longer recreated on every page, so the search text stays
- Search bar smoothly hides when you scroll down; a small arrow opens and closes it
- Square list picker button with a trophy (Classic, Challenge, Spam, Upcoming Levels), trophy and name centered
- Go to page, randomizer and last page buttons
- Filters like on the site: Category (Main / Extended / Advanced / Unbounded), Length, Only new, Quality, Sort by, plus Completed by and Created by
- Info button with the site description and a link to globalshittylist.com
- Upcoming Levels: extra note in the info window and an arrow pointing to it until it's read

### Settings
- Sections: Display, List screen, Sync
- Rank names (short / full), list rate, song name trimming
- Default list, GSL button on/off with a reminder when it's hidden
- Search bar mode: hide on scroll, arrow only or always shown
- Background: blur, darkening and how often the screenshot changes
- Check interval and notifications about list updates

### Platforms
- Android support (64-bit and 32-bit) next to Windows

### Updates
- The mod checks for a new version on game start and installs it in one click (verified by checksum, applied after restart)

### Sync
- Automatic sync with globalshittylist.com, list cached on disk
