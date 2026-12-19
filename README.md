# Jitender Singh — Profile Card

A responsive developer-console-style profile card, built as a single static `index.html` (HTML, CSS and JavaScript inline). No framework, build step or dependencies.

**Live demo:** https://sharpsailor.github.io/profile-card/

## Features

- **Profile content:** name, role, location, availability, bio and three technical skills (Python, AWS & Terraform, AI/LLM Agents) with animated proficiency bars. The bars are estimates.
- **Light/dark theme:** a blueprint-paper light theme (ink-blue lines on a grid) and a terminal dark theme (phosphor green on near-black). It follows your system preference until you choose one, and remembers your choice. It uses `localStorage`, with a safe fallback when storage is blocked.
- **Copy Email:** copies the address with the Clipboard API, falls back to `execCommand`, then to selecting the text for manual copy. A `✓ copied` status is announced to screen readers.
- **Skill details:** hover, focus (Tab) or tap a skill to read a one-line description.
- **Console details:** a typing animation reveals the name, role and bio under `$ whoami`, with a blinking cursor and a live uptime counter. The uptime control pauses the counter and the cursor.
- **Cursor interaction (mouse only):** a spotlight glow follows the pointer, the card tilts up to 6°, and the action buttons pull up to 6px toward the pointer.
- **Responsive:** one column below 768px, two columns above. Tested from 320px to 1440px.

## Run locally

Double-click `index.html`, or serve the folder:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

The GitHub and LinkedIn links need an internet connection. Everything else works offline.

## Customise

Edit the content directly in `index.html`:

| What | Where |
| --- | --- |
| Name, role, location, bio | The `<header>` block |
| Skills and bar levels | The `.skill` buttons (`--level` sets the bar width) and the `.descriptions` block |
| Email, GitHub, LinkedIn | `#email` and the `.actions` links |
| Colours | CSS variables in `:root` and `[data-theme="dark"]` |

## Accessibility

- Semantic HTML, with every control a real `<button>` or `<a>` and a visible focus outline.
- The theme toggle uses `aria-pressed`. Skill bars and the status message have accessible labels.
- Text contrast meets WCAG AA in both themes.
- Cursor effects apply only with `(hover: hover) and (pointer: fine)`, so touch devices are unaffected. The native cursor is never hidden.
- With `prefers-reduced-motion`, text and bars appear immediately, the cursor stays still, pointer effects and theme transitions are off, and uptime starts paused. You can still resume the counter.
- The typing animation hides only unrevealed glyphs, so the full text stays available to assistive technology. Browsers without CSS Custom Highlight support show the text immediately.

## How it was tested

Automated checks in headless Chrome at 320, 360, 768, 1280 and 1440px in both themes covered:

- theme toggle and persistence after reload
- clipboard contents and Copy Email feedback
- skill descriptions by mouse, keyboard and simulated touch
- cursor effect limits and resets (pointer leave, scroll, resize)
- horizontal overflow and browser console errors

An accessibility review checked control names and descriptions in Chrome's accessibility tree, tab order, focus outlines, colour contrast and reduced motion.

The same matrix was also run against the live site in Firefox (10 of 10 configurations passed, including the clipboard check).

Manual checks by the author: the live site was opened in several desktop browsers and on a physical phone, and the layout, theme toggle, skill interaction and Copy Email behaved as expected.

**Not covered:** screen readers (VoiceOver, NVDA) and automated Safari/WebKit runs.

## Project structure

```
.
├── index.html   # the whole page (HTML, CSS, JS)
├── AGENTS.md    # role-based workflow instructions used with OpenAI Codex
├── README.md
└── LICENSE
```

## How it was built

Built for the AveFold Software Engineer practical assignment using OpenAI Codex. `AGENTS.md` defines a role-based workflow (product manager, designer, architect, frontend, review, QA, DevOps, writer) that Codex followed from requirements to tested output.

## Deployment

Hosted with GitHub Pages from the `main` branch root. Any push to `main` redeploys the site.

## License

[MIT](LICENSE)
