# Contributing to ClaudiPet 🐱

Thanks for wanting to contribute! ClaudiPet is a single HTML file — no build step, no npm install, just open and hack.

## Quick start

```bash
git clone https://github.com/YOUR_USERNAME/claudipet
cd claudipet
open claudipet.html  # that's it
```

## How to add a new pet form

**1. Add the ASCII art to the PETS object:**
```javascript
const PETS = {
  cat: `...`,
  yourpet: `  your\n  ascii\n  here`,
};
```

**2. Add the slash command to CMDS for autocomplete:**
```javascript
{ cmd:'/pet yourpet', desc:'Your pet description', ico:'🎯' }
```

**3. Add a handler in localOnly() if needed:**
```javascript
if(cmd==='/pet yourpet'){ setPet('yourpet'); return false; }
// return false = Claude also responds in character
// return true  = no Claude response (local only)
```

## How to add a new slash command

Same pattern — add to `CMDS` for autocomplete, handle in `localOnly()` if it's instant/local, or let it fall through to `callClaude()` for an AI response.

## Ideas we'd love to see

- 🐍 `/pet python` — Python snake
- 🦫 `/pet gopher` — Go mascot  
- 🦋 `/pet flutter` — Flutter mascot
- 🏏 `/pet cricket` — cricket fan mode
- 🌙 Dark mode theme
- 📱 Better mobile layout
- 🎨 More pet animations
- 🌍 i18n / other languages

## PR checklist

- [ ] Tested locally in browser
- [ ] Single file stays self-contained (no new external dependencies)
- [ ] New commands added to CMDS array (for autocomplete)
- [ ] ASCII art works at small font sizes

## Questions?

Open an issue or start a discussion. All skill levels welcome 🙌
