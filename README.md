# Sami Khan, portfolio demo with TensorPass AI Connect

A single-page portfolio demo for Sami Khan, Senior Product / UX Designer
(samiuix.com), with an AI chat built in using
[TensorPass AI Connect](https://github.com/tensorpass/aiconnect).

The chat answers questions about Sami's design services. It runs on each
visitor's own AI account, through AI Wallet or a sign in, so this site pays
nothing per answer and holds no provider key.

## Design

Pure black and white, by Sami's choice. No colour accent anywhere: white
buttons with black text, white links and highlights, white focus rings, and
the AI Connect chat themed in black, white, and grey. Space Grotesk headings,
Inter body, 8pt spacing rhythm, hairline borders, generous negative space.

Sections: sticky blurred header with a working mobile menu, hero with an
inverted "ships." headline and a four-stat row, a scrolling capabilities
strip, selected work led by a featured Halftone card with a real halftone dot
visual, a four-step process strip, services with Lucide icons, a 4.9/5 proof
block, an AI chat note, and a booking-first contact section. Subtle entrance
motion only (opacity and transform), disabled under prefers-reduced-motion.
Responsive down to 390px with no horizontal overflow. All copy is truthful
to Sami's verified facts, and all icons are real Lucide SVGs.

## How AI Connect is wired in

No build step, no framework, no MCP server. One script tag and one element,
from the [web components quickstart](https://github.com/tensorpass/aiconnect#web-components-quickstart-for-sites-without-react)
in the AI Connect README:

```html
<script src="https://cdn.jsdelivr.net/npm/@tensorpass/aiconnect-elements@0.1/dist/aiconnect-elements.js" defer></script>
```

```html
<aiconnect-chat variant="popup"
  system="You answer questions about Sami Khan's design services."
  suggestions='["What services do you offer?", "Show me selected work", "How do we start a project?"]'></aiconnect-chat>
```

The `mcp` attribute is left out on purpose: there is no MCP server behind
this page, and the README says an address with no MCP server behind it fails
every question. The chat therefore answers without site data, from the system
prompt above.

The chat is themed to match the page with the `--aic-*` tokens from the
web-components example (`--aic-ground`, `--aic-ink`, `--aic-muted`,
`--aic-border`).

## How to run it

Open `index.html` in a browser, or serve the folder with any static server:

```bash
npx serve .
# or
python3 -m http.server 8000
```

Then open http://localhost:8000 (or the port the server prints) and click the
chat button at the bottom right.

## The one step that needs the site owner: a site key

The chat works as it stands for visitors who have AI Wallet or sign in to an
AI account. Free answers for visitors with neither need a TensorPass site key
(`tpk_...`). That step needs the site owner's TensorPass sign-in, and it is
not done here:

```bash
npx @tensorpass/aiconnect site-key samiuix.com
```

The command opens the TensorPass sign-in in the browser, creates the key, and
prints where it goes. Then add it to the script tag in `index.html`:

```html
<script src="https://cdn.jsdelivr.net/npm/@tensorpass/aiconnect-elements@0.1/dist/aiconnect-elements.js"
  data-site-key="tpk_..." defer></script>
```

No site key is committed in this repo, and none was invented.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole demo: portfolio page plus the AI Connect script tag and chat element |
| `README.md` | This file |

## About Sami Khan

Senior Product / UX Designer, 8+ years, 200+ projects, based in Bahawalpur,
Pakistan, working remotely worldwide. Portfolio: https://www.samiuix.com.
Contact: hello@samiuix.com. Book a call:
https://cal.com/samiuix/let-s-book-a-call.
