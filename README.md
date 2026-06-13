# Tarkov Armory — Game Data

Distributed game-data snapshots for the **Tarkov Armory** desktop app.

Each [release](../../releases) carries two assets:
- `gamedata.db` — the SQLite snapshot (gear, weapons, mods, compatibility graph, prices)
- `manifest.json` — version, build time, size and sha256 used by the app's updater

The app follows `releases/latest` automatically — update from its **Data** page.
Data originates from the community [tarkov.dev](https://tarkov.dev) project.