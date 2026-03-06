# Pebble App Project (rePebble SDK)

## Build & run
- Build:     `pebble build`
- Emuleren:  `pebble install --emulator basalt`
- Logs:      `pebble logs --emulator basalt`

## SDK info
- C-based watchapps, SDK 4.x
- `src/` → broncode, `appinfo.json` → metadata, `resources/` → assets
- Targets: aplite (OG), basalt (Pebble Time), chalk (Round), diorite (2HR), emery (Time 2)

## Workflow
- Elke werkende build pushen naar GitHub
- `git add -A && git commit -m "..." && git push`
