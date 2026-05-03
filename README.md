# 🐱 ClaudiPet

> A browser-based virtual pet powered by real Claude AI. No install. No backend. Just slash commands and vibes.

![ClaudiPet Demo](https://raw.githubusercontent.com/YOUR_USERNAME/claudipet/main/demo.gif)

[![MIT License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Single File](https://img.shields.io/badge/size-single%20HTML%20file-blue.svg)]()
[![Powered by Claude](https://img.shields.io/badge/powered%20by-Claude%20AI-orange.svg)](https://anthropic.com)
[![No Backend](https://img.shields.io/badge/backend-none-lightgrey.svg)]()
[![Open Source](https://img.shields.io/badge/open-source-brightgreen.svg)]()

---

## ✨ What is ClaudiPet?

ClaudiPet is a virtual pet companion that lives in your browser and responds to slash commands — powered by real Claude AI (Anthropic). Inspired by OpenAI Codex's `/pet` feature.

- 🐱 Meet **Noodle** — your AI cat companion
- 💬 Every response is generated live by Claude Sonnet
- ⌨️ Autocomplete dropdown as you type `/`
- 🦀 `/pet rust` transforms it into Ferris the Rust crab
- ☕ `/pet java` transforms it into Duke
- 💨 `/pet zoomies` goes absolutely feral
- 🌌 `/pet philosophy` hits different
- 🔑 Bring your own Anthropic API key — runs 100% in your browser
- 📦 **Single HTML file. Zero dependencies. Zero install.**

---

## 🚀 Quick Start

### Get your API key
1. Go to [console.anthropic.com/keys](https://console.anthropic.com/keys)
2. Create a new API key (free tier available)
3. Paste it into ClaudiPet — it stays in your browser only, never sent anywhere except Anthropic's API directly

---

## 🎮 Slash Commands

| Command | What happens |
|---|---|
| `/pet hi` | Say hello — Noodle responds live |
| `/pet feed` | Feed your pet (nom nom) 🍣 |
| `/pet purr` | Ask for a purr 😻 |
| `/pet sleep` | Put Noodle to sleep 😴 |
| `/pet wake` | Wake Noodle up ☀️ |
| `/pet code` | Pair programming mode 💻 |
| `/pet rust` | Transform into Ferris the crab 🦀 |
| `/pet java` | Transform into Duke ☕ |
| `/pet dance` | 4-second dance party 🕺 |
| `/pet zoomies` | MAXIMUM ZOOMIES MODE 💨 |
| `/pet philosophy` | Existential cat thoughts 🌌 |
| `/pet sad` | Comfort mode 💙 |
| `/pet name <name>` | Rename your pet ✏️ |
| `/pet status` | Show all stats 📊 |
| `/help` | List all commands ❓ |

### Autocomplete
Start typing `/` and a dropdown appears with all available commands, descriptions, and keyboard navigation (↑ ↓ arrows, Tab, Enter).

---

## 🐾 Pet Forms

| Form | Command | Description |
|---|---|---|
| 🐱 Cat (default) | — | Noodle in their natural state |
| 🦀 Ferris | `/pet rust` | The Rust programming language mascot |
| ☕ Duke | `/pet java` | The Java mascot |
| 😴 Sleep | `/pet sleep` | Noodle catching some Z's |
| 💨 Zoomie | `/pet zoomies` | Pure chaos mode |

---

## 🏗️ How it works

ClaudiPet is a single self-contained HTML file with no external dependencies:

```
claudipet.html
├── CSS — warm paper aesthetic, animations, autocomplete styles
├── HTML — pet card, terminal shell, stat bars
└── JavaScript
    ├── Slash command parser
    ├── Autocomplete engine (↑↓ keyboard nav, fuzzy filter)
    ├── Pet state machine (mood, form, stats)
    ├── Animation system (float, wiggle, zoomies, dance)
    └── Claude API caller (your key, your browser, direct to Anthropic)
```

**System prompt** — Noodle's personality is defined via a system prompt sent to Claude Sonnet with every command. The model responds in character as a witty, curious, warm-hearted AI cat.

**API key handling** — Your key is stored only in `sessionStorage` (cleared when you close the tab) and sent directly to `api.anthropic.com` from your browser. ClaudiPet has no backend, no server, no database.

---

## 📊 Pet Stats

Noodle has four stats that evolve as you interact:

| Stat | Boosted by |
|---|---|
| 🟠 Curious | `/pet code`, `/pet philosophy`, `/pet rust`, `/pet java` |
| 🟢 Happy | `/pet hi`, `/pet feed`, `/pet purr`, `/pet dance` |
| 🟡 Energy | `/pet feed`, `/pet wake`, `/pet zoomies` |
| 🟣 Smart | `/pet code`, `/pet rust`, `/pet java`, `/pet philosophy` |

---

## 🛠️ Customization

Since it's a single HTML file, everything is hackable:

**Change the pet name:**
```javascript
// Find this line in the script
let S = { name:'Noodle', ... }
// Change 'Noodle' to whatever you want
```

**Add a new slash command:**
```javascript
// Add to CMDS array for autocomplete
{ cmd:'/pet cricket', desc:'Cricket fan mode 🏏', ico:'🏏' }

// Add handler in localOnly() or let Claude handle it via callClaude()
if(cmd==='/pet cricket'){ setPet('cat'); return false; } // Claude responds
```

**Add a new pet form:**
```javascript
// Add to PETS object
cricket: `   __|__\n  / _|_ \\\n | (_|_) |\n  \\_____/\n  |=====|`,

// Then use: setPet('cricket')
```

**Change the AI personality:**
```javascript
// Find the SYSTEM constant and edit the prompt
const SYSTEM = `You are Noodle... your personality here`;
```

---


## 🤝 Contributing

Want to add a new pet form, slash command, or feature? PRs are very welcome!

1. Fork the repo
2. Make your changes to `claudipet.html`
3. Test locally by opening in a browser
4. Open a PR with a description of what you added

**Ideas for contributions:**
- 🐍 `/pet python` — Python snake form
- 🦫 `/pet gopher` — Go mascot
- 🦋 `/pet flutter` — Flutter mascot
- 🎸 `/pet music` — music mode
- 🏏 `/pet cricket` — cricket fan mode
- 🌙 Different themes (dark mode, terminal green)
- 📱 Better mobile layout

---

## ⚠️ Disclaimer

- ClaudiPet is **not affiliated with Anthropic**
- Users are responsible for their own API key usage and any associated costs
- API responses are generated by Claude AI — outputs may vary
- Your API key never touches ClaudiPet's code — it goes directly to `api.anthropic.com`

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

Fork it. Hack it. Ship it. Add your own pets. 🐱

---

## 🙏 Inspiration

- [OpenAI Codex /pet](https://twitter.com/OpenAIDevs) — the tweet that started it all (2.7M views)
- [Anthropic](https://anthropic.com) — for building Claude
- [Ferris](https://rustacean.net) — the Rust community's beloved crab 🦀

---

* Single HTML file · Zero install · Open source*
