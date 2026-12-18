---
name: story
description: Build an illustrated, interactive story page (a claude.ai Artifact) whose look is made for its subject, from a brief plus pasted notes, files, transcripts, links and documents, or company facts read through the sources plugin. Use for project status and history, migrations, portfolio or quarterly reviews, product and feature launches, incident reviews, onboarding handbooks and gamified training, field guides and map tours of a place, guides to a podcast, talk or book, team updates and research briefs, or any request to turn content into a beautiful, interactive, illustrated page with charts. The page gets watercolor illustrations drawn for its subject and painted in code, a theme and progress bar from the subject's world, editorial charts, maps, flows, diagrams, quizzes, and a source behind every number.
---

# chronicle: illustrated story pages made for their subject

chronicle makes one long-form web page in the manner of a New York Times graphics feature
or a New Yorker spread: a narrative in chapters, ink-and-watercolor illustrations of the
subject's own objects and places, charts and figures that respond to the reader, and a
sticky progress bar shaped like something from the subject's world. Every number on the
page comes from a facts file and shows its source on hover.

The test of a good page: it could only be about this subject, and no two pages look
alike. A retailer's page measures progress with a tape measure; a golf club's handbook is
a yardage book whose quizzes are played as holes; an island field guide walks a boot along
the island's own road. Generic landscapes, stock metaphors and a theme copied from an
example fail the test.

The work splits so the model writes and draws, and code computes and paints:

| Step | Who | Output (in the run folder) |
| --- | --- | --- |
| 1. Brief | you, with the user; `chronicle new` starts the folder | `story.json` to fill in |
| 2. Gather | `researcher` subagent for material, `sources:gatherer` for company systems, you for short notes | `research/`, `facts.json`, `digest.md` |
| 3. Design the identity | you | `theme` (concept first), paintings, the signature figure |
| 4. Draw | you | `art/*.svg`, `diagrams/*.svg`, optional `widgets/*` |
| 5. Write | you | `story.json` |
| 6. Build and look | `chronicle build`, then `chronicle shoot` | `build/artifact.html`, `build/shots/*.png` |
| 7. Publish | you, with the Artifact tool | a private claude.ai link |

Run folder: `chronicle-runs/<short-slug>/` under the working directory unless the user names
another. Start it with:

```bash
"${CLAUDE_PLUGIN_ROOT}/scripts/chronicle" new chronicle-runs/<slug> --title "Page title"
```

It writes `story.json` and `facts.json` to fill in, makes `art/`, `diagrams/` and
`widgets/`, and adds the runs folder to `.gitignore` when the working directory is a git
repository, so gathered company data is never committed.

## 1. Settle the brief

Find out, asking only what the request leaves open (one AskUserQuestion, at most 4 questions):

- **Audience and forum**: who reads it and where (steering committee, all-hands, new hires, a PR).
- **The point**: the one decision, takeaway or skill the page must land. It becomes the hero dek.
- **Window or scope**: the period or the material the page covers.
- **Sources**: which files, transcripts, links, pasted notes or company systems to use.
- **Brand**: colors, logo shapes or typefaces the organization uses, if any. Ask for a
  screenshot or a file when the user mentions a house style you cannot see.

Note every design cue the user gives: brand files, a page they liked, the format noun in
the request ("field guide", "yardage book", "visualization"). Step 3 takes the concept
from these before anything else.

When the user asks for a demonstration or mock data, invent a plausible organization and
say so on the page: the byline and colophon both state that the data is invented.

## 2. Gather facts

Read `${CLAUDE_PLUGIN_ROOT}/src/chronicle_engine/references/facts.md` for the file format.
Raw material and tool output stay in subagents; this conversation reads only their digests.

- **Material** (files, transcripts, links, web search, documents in Google Drive, Notion or
  another document connector): delegate to the `researcher` subagent with the brief, the run
  folder and the material. It writes `research/facts.json`, every fact under `research` with a
  locator, and `research/material.md`, a digest under 12 KB. Read the digest.
- **Company systems** (GitHub, Jira, Confluence, Datadog, PagerDuty, ServiceNow, Databricks,
  Postgres, Oracle): delegate to the `sources:gatherer` subagent when your agent list has it.
  Give it `Mode: gather`, the run folder, the systems, the window and the brief. It writes
  `facts.json`, `queries.json` and `digest.md`; read `digest.md`. When the request needs
  company numbers but names no system, first give it `Mode: status`, then ask one
  AskUserQuestion with three multi-select questions: code and work (GitHub, Jira,
  Confluence), operations (Datadog, PagerDuty, ServiceNow) and data (Databricks, Postgres,
  Oracle), each option described by the status line it printed. Without `sources:gatherer`,
  ask the user to paste the numbers or to install sources
  (`/plugin install sources@10x-agent-marketplace`).
- **Short pasted notes**: extract the facts yourself, into `facts.json` when no gatherer runs,
  else into `notes.json`, under a key of your own.
- Name every facts file in the story: `"facts_file": ["facts.json", "research/facts.json"]`.
  Files join by top-level key, so each writer keeps its own keys.
- Each number is a record with `value`, `unit`, `source` and a `note` that says what it
  measures. Series are plain arrays. Averages, ratios, percent changes and forecasts go in
  the `derive` table, so code computes them; never do arithmetic in your head.
- Missing numbers stay missing. Write the sentence without the number, or ask the user.

## 3. Design the identity

Read `${CLAUDE_PLUGIN_ROOT}/skills/story/references/identity.md` and do its design pass before writing anything else:

- Write `theme.concept` first: one sentence naming the world the page borrows from and
  where it came from, in this order: what the user supplied (brand, files, screenshots),
  the words of the request, the material's world, the page's point as a picture.
- List the subject's objects, places, number-carrying artifacts, rituals and brand.
- Write the rest of `story.theme` from the concept: palette (`accent` for the new thing,
  `legacy` for the old), fonts from the list, a progress device (draw a `route` path or an
  `icon_path` when the subject has its own), a chapter mark, a stat style, a `surface`
  and the `words` the page's controls use.
- Pick the signature figure: the one interaction only this page would have.
- Run `chronicle check`. Fix every warning that the theme is missing, stock or like
  another page by changing the theme, starting from the concept.
- Plan one painting for the hero and at most one per chapter, each a concrete object or
  scene that shows the chapter's claim at its real state.
- Pick the figures the material calls for: `flow` for a process, `tilemap` for places,
  `diagram` for a mechanism, `quiz` and `checklist` for teaching, `model` for a what-if,
  a `widget` only when nothing else fits.
- For a place the reader explores: `panorama` for a habitat or street to look along, with
  animals that move; `rooms` for a building walked through doorways; `tour` for a map
  whose stops open those scenes. A handbook that teaches can play its quizzes as golf
  holes with a top-level `game` and a `scorecard`. Pen `notes` on a plate point at what
  the reader should see.

## 4. Draw

Read `${CLAUDE_PLUGIN_ROOT}/skills/story/references/illustration.md`. Draw each painting as an SVG file in `art/`: shapes back
to front, ink outlines, fills in muted pigment colors, `data-shade` for volume, glazed cast
shadows, `<text>` labels (which may hold fact tokens), `data-anchor` points for hotspots and
at most one or two moving layers. Draw animals and machines that move as rigs: parts
that turn about pivots, with a gait (`illustration.md`, Rigs). Draw diagrams as SVG in
`diagrams/` with the classes in
`${CLAUDE_PLUGIN_ROOT}/src/chronicle_engine/references/blocks.md`.

Before writing a widget, look in the widget library: `chronicle widgets list` prints the
bundled drills (order, match, sort, flash) and any kept in the repository's
`.chronicle/widgets/` or the user's config folder; `chronicle widgets add NAME <run folder>`
copies one into the run. Write a new one with
`${CLAUDE_PLUGIN_ROOT}/src/chronicle_engine/references/widgets.md`, and offer
`chronicle widgets save <run folder> NAME` so the next page can reuse it.

Run `chronicle build` early and look at each `build/art/<key>.webp` with the Read tool. Fix
objects that do not read at a glance, flat clip-art looks and collisions, then build again.

## 5. Write the story

Read `${CLAUDE_PLUGIN_ROOT}/skills/story/references/story-format.md` (structure), `${CLAUDE_PLUGIN_ROOT}/src/chronicle_engine/references/blocks.md`
(every block), `${CLAUDE_PLUGIN_ROOT}/skills/story/references/voice.md` (how the page reads) and `${CLAUDE_PLUGIN_ROOT}/skills/story/references/outlines.md` (chapter plans for status reports,
launches, onboarding, guides, incidents and reviews).

- Numbers appear only as tokens: `{{migration.share_now}}`, or `{{plan.forecast_finish|date}}`.
  Chart data points at series with `"@delivery.deploys_per_week"`.
- One claim per chapter, stated in its title. Each chapter carries at least one painting or figure.
- Keep the metaphor consistent in every caption, alt text, spot and title once the
  identity is chosen; do not mix it with another.
- Prefer an interactive figure where the reader would ask "what if", "where" or "how": a
  stepper for an incident, a flow for a journey, a tile map for a rollout, a model with
  sliders for a forecast or a cost, scrollytelling for a trend with turning points.

## 6. Build

```bash
"${CLAUDE_PLUGIN_ROOT}/scripts/chronicle" build chronicle-runs/<slug>/story.json
```

The command checks the story, the theme, every drawing and diagram and widget script; runs
the `derive` table; paints every scene that changed; and writes `build/artifact.html`,
`build/index.html` and `build/publish-files.json`. Fix every error. Treat each warning
about an unsourced number as a sentence or label to rewrite with a token.
`chronicle check <story>` validates without painting; `chronicle motifs` lists the
landscape presets and motifs.

The script runs through `uv` with NumPy and OpenCV when `uv` is installed. Without `uv`
it needs Python 3.11+ with `numpy` and `opencv-python-headless`; if painting is not
possible, say so and offer `build --no-paint`, which renders with plates left out.

Before publishing, look at the page:

```bash
"${CLAUDE_PLUGIN_ROOT}/scripts/chronicle" shoot chronicle-runs/<slug>/story.json
```

It opens `build/index.html` in a headless Chromium or Chrome at 1280 and 390 pixels wide,
with animations finished, and writes `build/shots/desktop.png` and `build/shots/phone.png`.
Read both images. Fix overlaps, clipped labels and anything that looks generic. Without a
browser it says so; then look at every painting instead.

## 7. Publish

- Ask once before publishing data gathered from company systems: the Artifact is private
  to the user, but it is hosted on claude.ai.
- Publish `build/artifact.html` with the Artifact tool. Pass `files` as the map in
  `build/publish-files.json` (published path to local path), `icon: "chart"` and a
  one-sentence `description`.
- To update, rebuild and republish the same file path (or the artifact `url` in a later
  conversation); the link stays the same.

## 8. Report

Reply with the link, one line on what the page covers, and any facts that were missing.

## Files

- `${CLAUDE_PLUGIN_ROOT}/skills/story/references/identity.md`: designing the page for its subject: the concept and where it
  comes from, palette, fonts, progress devices, chapter marks, stat styles, surface,
  words, the signature figure, the sameness check and worked identities.
- `${CLAUDE_PLUGIN_ROOT}/skills/story/references/illustration.md`: drawing SVG for the ink-and-watercolor painter.
- `${CLAUDE_PLUGIN_ROOT}/skills/story/references/story-format.md`: the story file's top level and chapters, and chronicle's
  blocks: plate and its pen notes, games, panorama, rooms and tour.
- `${CLAUDE_PLUGIN_ROOT}/src/chronicle_engine/references/facts.md`: the facts file, provenance,
  locators, joining files and the `derive` functions.
- `${CLAUDE_PLUGIN_ROOT}/skills/story/references/outlines.md`: chapter plans for status reports, launches, onboarding,
  guides, incidents and reviews.
- `${CLAUDE_PLUGIN_ROOT}/src/chronicle_engine/references/widgets.md`: writing a custom figure when
  no block fits.
- `${CLAUDE_PLUGIN_ROOT}/src/chronicle_engine/references/blocks.md`: text tokens, formats and
  every block the engine renders.
- `${CLAUDE_PLUGIN_ROOT}/skills/story/references/voice.md`: the page's writing rules.
- `${CLAUDE_PLUGIN_ROOT}/examples/keystone/`: a status page with invented data: an
  order-platform migration with its own theme, seven painted SVG drawings, a flow, a tile
  map and an incident diagram.
- `${CLAUDE_PLUGIN_ROOT}/examples/onboarding/`: a first-week handbook with invented data:
  a coffee roaster's theme, two drawings, a flow, a custom tile map, a widget, a checklist
  and a quiz scored as a cupping.
- `${CLAUDE_PLUGIN_ROOT}/examples/quarterly/`: a support-desk review told as a lighthouse
  keeper's log: a route along a coastline with a drawn lighthouse icon, ruled paper and a
  ticket stub.
- `${CLAUDE_PLUGIN_ROOT}/examples/field-guide/`: a field guide to an invented barrier
  island: a map tour, a house walked room to room, a marsh panorama with rigged animals, a
  tide and a journal, pen notes on plates, and a quiz played as two holes.

Read an example to learn the format. Never copy its theme: `chronicle check` flags a page
that looks like one.

For a figure that must play outside the page (an architecture walkthrough for slides, a
diagram for a README, a plate for chat), use the `animation` skill: it takes this page's
drawings, diagrams and facts as they are.
