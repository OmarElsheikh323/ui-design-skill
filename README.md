# UI Design Partner & Auditor Skill Package

This repository package contains the full **UI Design Skill** and rule definitions for Antigravity AI, Claude, ChatGPT, Cursor, and custom agent frameworks.

## 📦 Package Contents

```text
ui-design-skill/
├── SKILL.md                  # Main Skill Instruction file with frontmatter
├── GEMINI.md                 # Universal Always-On Rules file
├── README.md                 # Documentation & installation instructions
├── manifest.json             # Package metadata
├── figma/
│   └── tokens_schema.json    # Figma Tokens Studio plugin schema
└── examples/
    ├── index.html            # Template HTML with inline SVG favicon
    ├── style.css             # Design Tokens & Light/Dark theme CSS
    └── app.js                # Micro-interactions & telemetry JS
```

## 🚀 How to Install

### Method 1: Global Antigravity Installation
Copy the `ui-design-skill` directory to your global Antigravity skills folder:
- **Windows**: `C:\Users\<username>\.gemini\antigravity\builtin\skills\ui-design-skill\` (or `~/.gemini/config/skills/ui-design-skill/`)
- **Linux/Mac**: `~/.gemini/antigravity/builtin/skills/ui-design-skill/`

### Method 2: Project-Specific Installation
Copy `ui-design-skill` into your project's `.agents/skills/` directory:
- `<project-root>/.agents/skills/ui-design-skill/`

---

## ⚡ Core Features
- **Step-by-Step Guided Workflow**: Logo → Login → Register → Main Page → Live Prototype Launch.
- **Mandatory Interview**: Never generates code on first turn without asking questions.
- **Browser Tab Favicons**: Inline SVG favicon data URI included in all HTML pages.
- **Arabic RTL Engine**: Built-in Cairo / Tajawal typography support.
- **Figma Token Export**: Direct import into Tokens Studio for Figma.
