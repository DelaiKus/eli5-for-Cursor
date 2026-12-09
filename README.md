# eli5 for Cursor

A Cursor Agent Skill that turns any topic into **one self-contained HTML page**: big custom SVG drawings, very few words, opened in the browser.

## Why this exists

- The original /eli5 skill (Claude Code) is a single line. Its good look comes from the design guidance that Claude's artifact publishing service supplies, so in Cursor the same skill gives plain, weak pages.
- This version puts that guidance into the skill itself: how to find one idea, how to draw real-looking SVG parts, colour, type, phone and dark layouts, and what to leave out.
- Cursor can't publish a page, so the skill saves one local HTML file, checks it once at laptop and phone widths, and opens it in the browser.

Inspired by “explain like I’m five” — but as a **design-studio picture explainer**, not a wall of text.

```
/eli5 how does DNS work
/eli5 how does a Telegram ↔ Cursor bridge work
```

## What you get

- One HTML file with inline CSS and hand-drawn SVG (no emoji icons, no stock clip-art)
- A first-screen mechanism drawing + 3–5 illustrated steps
- Light/dark via `light-dark()`, mobile-friendly layout
- Page written in the user’s language

Example (DNS):

| Desktop (light) | Phone (dark) |
|-----------------|--------------|
| ![DNS desktop](example/dns-laptop-light.png) | ![DNS phone](example/dns-phone-dark.png) |

Open [`example/dns.html`](example/dns.html) locally to see the full page.

## Install in Cursor

### Option A — personal skill (recommended)

```bash
mkdir -p ~/.cursor/skills/eli5
curl -fsSL https://raw.githubusercontent.com/DelaiKus/eli5-for-Cursor/main/skills/eli5/SKILL.md \
  -o ~/.cursor/skills/eli5/SKILL.md
```

Or clone and copy:

```bash
git clone https://github.com/DelaiKus/eli5-for-Cursor.git
mkdir -p ~/.cursor/skills/eli5
cp eli5-for-Cursor/skills/eli5/SKILL.md ~/.cursor/skills/eli5/SKILL.md
```

Restart Cursor / start a new agent chat so the skill is picked up.

### Option B — project skill

```bash
mkdir -p .cursor/skills/eli5
cp path/to/eli5-for-Cursor/skills/eli5/SKILL.md .cursor/skills/eli5/SKILL.md
```

Shared with anyone who opens that repo in Cursor.

## Usage

In Agent chat:

- `/eli5 <topic>`
- or: “explain like I’m five with a picture page: …”

The agent should follow [`skills/eli5/SKILL.md`](skills/eli5/SKILL.md): think about the mechanism, draw SVG, save under `eli5/<slug>.html` in the workspace, spot-check at desktop and phone widths, then open the file.

## Repo layout

```
skills/eli5/SKILL.md   # the Cursor skill
example/               # sample DNS explainer + screenshots
README.md
```

## Notes

- This is a **skill** (instructions for the agent), not an npm package or CLI.
- Output quality depends on the model; stronger models generally draw cleaner SVGs and respect the layout rules more carefully.
- Do not put this under `~/.cursor/skills-cursor/` — that folder is reserved for Cursor’s built-in skills.

## Credits

Based on the [eli5](https://github.com/anthropics/claude-plugins-community/tree/06ec7b6a0a82bdc4bec44bd82d4368c42f20d7c1/eli5) skill by Thariq Shihipar
(anthropics/claude-plugins-community, MIT). This version rewrites it for Cursor and adds design and layout rules.

## License

MIT (skill text and example page). Use and adapt freely.
