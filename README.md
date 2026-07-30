# Mint Codex Pet

An unofficial animated desktop pet inspired by **Mint** from
*Neverness to Everness* (NTE), packaged for Codex Pet’s v2 sprite
contract.

![Mint animation contact sheet](docs/mint-contact-sheet.png)

## Highlights

- Polished chibi anime-sticker interpretation of Mint
- Teal cat-ear hairstyle, pink accent streak, bell collar, monochrome
  outfit, and cat-camera pouch
- Nine standard Codex animation states
- Sixteen clockwise look directions
- Transparent, edge-despilled WebP spritesheet
- Validated 8 × 11 v2 atlas with no structural warnings

## Install

1. Download or clone this repository.
2. Create a custom pet folder named `mint`:

   - Windows: `%USERPROFILE%\.codex\pets\mint`
   - macOS/Linux: `~/.codex/pets/mint`

3. Copy these two files into that folder:

   ```text
   pet.json
   spritesheet.webp
   ```

4. Restart or reload Codex if Mint does not appear immediately.

The installed layout should be:

```text
.codex/
└── pets/
    └── mint/
        ├── pet.json
        └── spritesheet.webp
```

## Animation states

| Atlas row | State | Frames | Purpose |
| ---: | --- | ---: | --- |
| 0 | `idle` | 6 | Calm breathing and blinking |
| 1 | `running-right` | 8 | Rightward drag movement |
| 2 | `running-left` | 8 | Leftward drag movement |
| 3 | `waving` | 4 | Greeting gesture |
| 4 | `jumping` | 5 | Playful vertical jump |
| 5 | `failed` | 8 | Blocked or failed reaction |
| 6 | `waiting` | 6 | Waiting for approval or input |
| 7 | `running` | 6 | Active task work and processing |
| 8 | `review` | 6 | Focused output review |
| 9 | Look directions | 8 | `000°` through `157.5°` |
| 10 | Look directions | 8 | `180°` through `337.5°` |

## Sprite contract

| Property | Value |
| --- | --- |
| Sprite version | `2` |
| Atlas grid | 8 columns × 11 rows |
| Cell size | 192 × 208 px |
| Atlas size | 1536 × 2288 px |
| Image format | RGBA WebP |
| Look directions | 16, clockwise in 22.5° steps |

The atlas passed deterministic validation with no errors or warnings.
All used cells are populated, unused cells are transparent, and no
hidden RGB residue remains beneath transparent pixels. Three isolated
blind reviewers also confirmed every horizontal and vertical look axis,
including all four cardinal directions, without ambiguity.

## Repository contents

```text
.
├── docs/
│   └── mint-contact-sheet.png
├── pet.json
├── spritesheet.webp
└── README.md
```

## Credits and disclaimer

This is an unofficial, fan-made project. Mint, *Neverness to Everness*,
and related character designs and trademarks belong to their respective
rights holders. This repository is not affiliated with or endorsed by
the game’s developers or publishers.
