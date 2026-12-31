# Pixel Infection · 像素传染

A single-file browser strategy game about two colonies that grow from spores. It runs from one HTML file with no build step, no dependencies, no server, and no external assets.

**Play the demo:** https://chaojidafanshu.github.io/pixel-infection/

**Source:** https://github.com/chaojidafanshu/chaojidafanshu.github.io/tree/main/pixel-infection

![Pixel Infection preview](preview.png)

## What the project is

Pixel Infection is a compact, explainable strategy simulation. Two colonies — Oak (green) and Maple (gold) — start with a core and a small defensive package. New cores can only be created when spores land; existing cores never move. There is one spendable resource (energy), and the rules are meant to be visible in the interface.

The final edition keeps the rule set readable in one file while adding four layers that change how the map is used:

- **Fertility field** — each tile has a fertility value; it affects spore-site scores, building placement, and energy income.
- **Trampled trails** — moving units leave decaying tracks; later units move faster on them, and buildings prefer them. There is no separate "road" building.
- **Terrain constraints** — water is impassable and unbuildable; rock is walkable but unbuildable; only soil can host cores, buildings, and walls.
- **Threat fields** — hit hotspots grow cover automatically. The four "brains" are an audit layer, not behavior inputs.

The design is documented rule-by-rule in [README.zh-CN.md](README.zh-CN.md), including a map from each idea to the code that implements it.

## Run it

No install, no build.

1. Clone the portfolio repository or download the `pixel-infection/` folder.
2. Open `index.html` in a modern browser (it is in the `pixel-infection/` folder).

If your browser restricts local files, serve the folder:

```bash
python -m http.server 8000
# then open http://localhost:8000/
```

## Controls

| Control | What it does |
|---|---|
| Pause / Resume | Stops or resumes the simulation |
| Speed | ×8 → ×16 → ×30 → ×60 |
| Tour | Pauses and steps through the rule explanation |
| Wall | Spend 1 energy to build a wall on a legal empty tile |
| Door | Spend 1 energy to turn a friendly wall into a door |
| Reinforce | Spend energy to train a soldier at a barracks |
| Self-test | Runs the 17 built-in checks |
| Reset | Resets the match |

## How it was checked

- The page includes a **17-item self-test** (the **Self-test** button, or `window.__compact.runTests()` in the console). It covers core permanence, spore scoring, core packages, doors, cover, line of sight, permanent barracks, victory, command trees, voices, ThinkTank targeting, the single energy economy, trail fields, fertility, terrain, and threat fields.
- Manual runs at ×30 and ×60 were used to check that spores land, cores multiply, barracks train units, ThinkTank changes targets, and the event log stays readable.
- The project's development notes record an 8,000-tick headless run at about 1 second on the development machine; timing varies with unit count.
- The game makes no network calls and uses no external assets.

## What I would improve next

- More unit and structure variety, plus a longer balance pass.
- Mobile / touch controls and a clearer first-match tutorial.
- Better accessibility: color-blind-safe team palettes and keyboard-only controls.
- A small deterministic replay export so a match can be shared and replayed.

## Files

| File | Purpose |
|---|---|
| `index.html` | The playable game (single file) |
| `README.md` | This overview |
| `README.zh-CN.md` | The original Chinese design notes, rules, and code map |
| `讲解稿.md` | A five-minute demo script (Chinese) |
| `preview.png` | Screenshot at 1,400 ticks |
| `preview-tour.png` | Screenshot of the guided tour |

## Credits and AI use

- **Design, rules, and final choices:** 陈宣廷 (Xuanting Chen). The core ideas — spores as the only expansion, permanent cores, one energy economy, the four-brain audit layer, threat fields, and the rule-by-rule code map — are documented in [README.zh-CN.md](README.zh-CN.md).
- **AI assistance:** a course-approved AI harness was used for code generation and documentation drafts. The author reviewed the code, ran the built-in checks, and chose what to keep, under the course's AI-use rules.
- **Third-party material:** none. The game uses system fonts and code written for this project. No third-party images, audio, or code are included.

If you reuse or adapt this project, please credit 陈宣廷 and link back to this repository.
