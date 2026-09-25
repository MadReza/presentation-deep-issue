# presentation-deep-issue

Research page for a talk about all the ways a service can go down. It lists failure modes (thundering herd, retry storms, split brain, certificate expiry and many more), groups them by where they happen, and links each one to real incidents with public postmortems. During the live talk it is the backup: when the audience has nothing to offer, draw a random failure and talk about it.

This first pass is meant to set the direction. Expect it to grow.

## Opening it

Open `index.html` in any modern browser. Double-clicking the file works; you don't need a server or a build step. The page loads the Barlow fonts from Google Fonts when it's online. Offline, it falls back to system fonts and everything else still works.

## What's on the page

- **Draw a failure.** The big button, or <kbd>D</kbd> from anywhere on the page, opens a full-screen card with a random failure mode: what it is, how it happens, the warning signs, how to avoid it, a diagram if there is one, and real incidents. <kbd>Space</kbd> or <kbd>N</kbd> draws the next card and <kbd>←</kbd> goes back. <kbd>C</kbd> opens the current card in the catalog and <kbd>Esc</kbd> closes it. You can limit a draw to one category, or to failures that have a documented incident. The deck never repeats a card until it has gone through every one.
- **Where things break.** A map of a request's path. Each category label sits where that kind of failure lives. Click a label to filter the catalog.
- **Fifteen failures, drawn.** The showcase entries, each with an inline SVG diagram. Several of the diagrams are animated: the herd, the stampede, the pool, the cascade and the rollout.
- **The catalog.** 129 failure modes in 14 categories. Each one has a plain-language summary, how it happens, warning signs, how to avoid it, an impact rating and a likelihood rating, related entries, and linked incidents. You can search it and filter it by category, impact, likelihood, "has a real incident" and "has a diagram". **Draw from these** draws a random card from whatever the filters currently show.
- **Incidents on the record.** 69 public incidents from 2008 to 2025, on a timeline. Each one has a summary, how it happened, figures quoted from the source, what the organisation changed afterwards, and a link to the source.
- **Sources and further reading.** Every incident source, plus the papers and articles behind the concepts.

The buttons at the top right switch the theme (auto, light, dark), the text size (larger for projectors) and animation. Animation starts turned off if the operating system asks for reduced motion.

## About the facts

Each incident links to the organisation's own postmortem, status-page report or advisory, or to a regulator's report. Most of these were read in full, and a few old ones through Internet Archive copies. Two incidents, Reddit 2023 and Salesforce 2021, rely on secondary reporting because the original couldn't be read. The page marks them as secondary. Figures on the page come from the linked sources. Nothing is estimated. Where a source is ambiguous, a short note on the incident says so. The charts labelled "illustrative" are simplified models, not measured data.

## Editing

Everything lives in `index.html`:

- `CATEGORIES` and `MODES` hold the catalog. Each mode has `id`, `cat`, `name`, `plain`, `how`, `signs`, `avoid`, `impact`, `likelihood`, `related`, and optionally `diagram`.
- `INCIDENTS` holds the incident records, each with a `modes` list pointing at failure-mode ids.
- `REFERENCES` holds the further-reading list.
- `DIAGRAMS` holds the SVG diagrams. `SHOWCASE` sets which failure modes appear in the drawn section, and in what order.

Diagram colours come from the CSS variables at the top of the file, so every diagram follows the light and dark themes.
