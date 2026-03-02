# design-skill

[![npm version](https://img.shields.io/npm/v/design-skill.svg)](https://www.npmjs.com/package/design-skill)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Comprehensive UI/UX design best practices skill for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). 9 rules across 5 categories covering the full design lifecycle — from design system creation to pre-launch quality checks.

## What It Does

When installed, Claude Code automatically applies these design guidelines when you work on UI/UX tasks: creating design systems, reviewing components, auditing accessibility, and more.

### Rule Overview

| Priority | Category | Rules | Description |
|----------|----------|-------|-------------|
| 1 | Design System | `system` | Full design system creation (tokens, components, layout) |
| 2 | Foundation | `color`, `typography`, `layout` | Color, typography, and layout token design |
| 3 | Components | `component`, `nav` | UI component and navigation design |
| 4 | Responsive | `responsive` | Responsive reference tables, social media sizes |
| 5 | Quality | `quality-check`, `accessibility` | Design review (scoring) + launch checklist + WCAG audit |

### Key Topics Covered

- **Design Tokens**: Typography scale (ratio 1.4), color system (3-tier hierarchy), 8pt grid spacing
- **Color System**: Brand/semantic/neutral palettes, dark mode, WCAG AA contrast (4.5:1)
- **Typography**: 4-level hierarchy, max 2 fonts, responsive font sizing
- **Layout**: 8pt grid, grid type selection, container rules, Gutenberg principle
- **Components**: Visual hierarchy, 4 states, fallback UI, form design, glassmorphism
- **Navigation**: Type selection guide (tab bar, sidebar, hamburger, mega menu), sizing specs
- **Responsive**: Breakpoint reference table (xs to xl), social media content sizes
- **Accessibility**: WCAG AA, keyboard navigation, ARIA attributes, UX pattern audit
- **Quality Check**: 9 areas, 48 items, scoring + pass/fail checklist

## Installation

### Option 1: Claude Code Plugin (Recommended)

```bash
# In Claude Code
/plugin add jeonghyeyoon/design-skill
```

### Option 2: npm

```bash
npm install design-skill
```

Then copy the skill to your project:

```bash
cp -r node_modules/design-skill/skills/design-best-practices .claude/skills/
```

### Option 3: Manual

```bash
git clone https://github.com/jeonghyeyoon/design-skill.git
cp -r design-skill/skills/design-best-practices ~/.claude/skills/
```

## Usage

Once installed, Claude Code will automatically reference these rules when you ask it to:

```
> Create a design system for my project
> Review the color system in my app
> Audit accessibility of my UI components
> Design a responsive navigation menu
> Run a design quality check before launch
```

### Available Slash Commands

| Command | Description |
|---------|-------------|
| `/design-system` | Create a full design system |
| `/design-color` | Design a color system |
| `/design-typography` | Design a typography system |
| `/design-layout` | Design layout and grid system |
| `/design-component` | Design UI components |
| `/design-nav` | Design navigation and menus |
| `/design-responsive` | Optimize responsive design |
| `/design-accessibility` | Run accessibility and UX audit |
| `/design-review` | Run design review (scoring) |
| `/design-checklist` | Run launch checklist |

## Project Structure

```
design-skill/
├── .claude-plugin/
│   ├── plugin.json            # Plugin manifest
│   └── marketplace.json       # Marketplace entry
├── skills/
│   └── design-best-practices/
│       ├── SKILL.md            # Main skill definition
│       ├── AGENTS.md           # Full compiled guide
│       └── rules/              # 9 rule files
│           ├── system.md
│           ├── color.md
│           ├── typography.md
│           ├── layout.md
│           ├── component.md
│           ├── nav.md
│           ├── responsive.md
│           ├── accessibility.md
│           └── quality-check.md
├── package.json
├── README.md
├── LICENSE
└── .gitignore
```

## License

MIT
