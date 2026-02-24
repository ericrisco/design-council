# Design Council

> A Claude Code skill that summons 6 design legends to debate your UI and produce an actionable design PRD.

---

## What it does

**Design Council** convenes a panel of 6 legendary designers and strategists who analyze your project, debate each other fiercely, and produce a complete UI/UX Design PRD as a Markdown file in your project.

The council members are:

| Expert | Role | Core tension |
|---|---|---|
| 🧠 **Don Norman** | The Cognitive Scientist | Usability and mental models |
| 🎨 **Jony Ive** | The Minimalist Aesthete | Beauty and simplicity |
| 📊 **Jakob Nielsen** | The Usability Analyst | Heuristics and evidence |
| 🔧 **Matías Duarte** | The Systems Architect | Scalability and design systems |
| 💥 **Steve Jobs** | The Ruthless Visionary | Radical simplification |
| 💰 **Russell Brunson** | The Conversion Strategist | Funnels, CTAs, and ROI |

Their disagreements are the engine. Norman vs Brunson on dark patterns. Ive vs Duarte on aesthetics vs systems. Jobs vs Nielsen on intuition vs data. From the conflict, the best ideas emerge.

---

## How it works

The skill runs in 4 phases:

1. **Analysis** — Each expert independently reviews your project and shares their initial take
2. **Debate** — 5 thematic rounds covering navigation, layout, interaction, components, and conversion
3. **Synthesis** — Consensus points, best ideas, and valuable disagreements (presented as A/B options for you to decide)
4. **PRD** — A complete `DESIGN-COUNCIL-PRD.md` file is saved to your project root

---

## Installation

### Claude Code — project only
```bash
cp -r design-council/ .claude/skills/design-council/
```

### Claude Code — global (all projects)
```bash
cp -r design-council/ ~/.claude/skills/design-council/
```

### skills.sh (coming soon)
```bash
npx skills add [your-username]/design-council
```

---

## Usage

Once installed, trigger the skill with any design-related request:

```
Review the UI of my app and tell me how to improve it
```
```
I need a UI/UX plan for this project
```
```
Do a design review of my repository
```
```
Analyze the interface design and give me a complete design PRD
```

The skill will read your project files, run the full debate, and produce `DESIGN-COUNCIL-PRD.md` in your project root.

---

## Output

The generated `DESIGN-COUNCIL-PRD.md` includes:

- Executive summary
- Project analysis and target audience
- Design principles (specific to your project)
- Information architecture and navigation
- Visual design (palette, typography, grid)
- Key components and design system recommendations
- User flows (happy path, secondary, error states)
- Conversion and engagement strategy
- Technical recommendations (framework, responsive, WCAG, performance)
- Council disagreements as A/B options
- Prioritized next steps

---

## What it does NOT trigger on

- "Fix this CSS bug" — that's code, not design
- "Write tests for my component" — that's testing
- "Optimize my app performance" — that's engineering
- "Make a logo for my company" — that's branding

---

## Project structure

```
design-council/
├── SKILL.md                    # Main skill file (instructions for Claude)
├── references/
│   └── expert-profiles.md      # Full personality profiles for each expert
├── README.md                   # This file
└── LICENSE                     # Apache 2.0
```

---

## License

Apache 2.0 — see [LICENSE](LICENSE) for details.
