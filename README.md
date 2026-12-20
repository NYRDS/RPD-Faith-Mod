# Faith (RPD mod)

Small atmospheric content mod: a short 10-floor campaign of tight 16×16 /
32×32 predesigned floors with reduced view distances (viewDistance 2-4 —
claustrophobic by design), a campfire safe hub, custom mobs (talkie wisp,
snapper, spirit, statue, custom gnoll) and its own sound pack. Authors:
Pavel Provotorov & Neyromantik (2020; upstream
github.com/PavelProvotorov/RPD-Faith-Mod). Mirrored and maintained here by
NYRDS.

- **Distributed version:** v6 (zip `Faith_v5.zip`); repo adds `hr_version` /
  `rpd_version` manifest fields (keep them on any sync)
- **Layout:** flattened — repo root IS the mod content root
- **Engine requirement:** `rpd_version: 610` gate in `version.json`

## Live-testing

```bash
bash ../../mod_compat_sweep.sh
TARGETS=Faith bash /path/to/remixed-dungeon/tools/mod_levels_test.sh
```

The start floor (`lev00m`, the campfire hub) is exitless — game-state probes
must tolerate a missing compass target (engine-side handled 2026-12-20).

## Directory structure

| Path | Role |
|---|---|
| `version.json` | manifest: `version`, `name`, `author`, `url`, `hr_version`, `rpd_version` |
| `levelsDesc/Dungeon.json` | registry: `lev00m..lev05m` (main line, `isSafe` on the campfire hub) + `lev00s..lev03s` (secret/short line); per-level `viewDistance`, `music` |
| `levelsDesc/lev*.json` | the floors (`width,height,map[],tiles,water,entrance,exit`) |
| `mobsDesc/*_cst.json` | 5 custom mobs, each with `spriteDesc` + `scriptFile` |
| `scripts/mobs/` | `talkie_wisp_00.lua` (the talking wisp NPC-mob), `assasin_snapper.lua` |
| `spritesDesc/*_desc.json` | 6 sprite descs (mobs + `items.json`) |
| `sound/` | own sound pack: `campfire.mp3`, `dungeon.mp3`, `winter.mp3`, `theme.mp3`, `snd_challenge.mp3` |
| `strings_en.json`, `strings_ru.json` | EN/RU strings, `[key, value]` per line |
| `tiles_decoration.png`, `tiles2.png`, `water0/1.png`, `amulet.png`, `icons.png` | tilesets + art |
| `hero/`, `items/`, `ui/` | art trees |

## Engine integration notes

- `lev00m` boot noise (`Faith_library.json`, `sound/lev00m.ogg` "not found"
  lines) is the engine probing optional resources — harmless.
- No `levelObjects/` — never shadowed engine sheets.

## Fix history (local maintenance line)

- 2026-09-10: JSON strictification (BOMs, trailing commas, `=` → `:`).
- 2026-12-20 QA round: no changes — boot gate PASS after the engine
  compass-target probe fix (131 kinds, 0 ctor fails).
