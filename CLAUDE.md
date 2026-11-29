# GSL Integration — notes for Claude

Geode SDK v6.1.0 mod for Geometry Dash 2.2091 (LEVEL_LIST in GSLPopup.cpp keeps a 2.2081 fallback) (Windows + Android64/Android32). The list id "future" is shown to players as "Upcoming Levels". Sources are in `src/`; original background photos (.webp) are in
`resources/originals/` (not packaged).

## Rules
- **After every change, update `changelog.md`** (current version section, short bullet per change).
- Keep `about.md` in sync when features change.
- Talk to the user in simple Russian, without unnecessary technical details.
- Build is checked via GitHub Actions (`Build Geode Mod`) after each push.
