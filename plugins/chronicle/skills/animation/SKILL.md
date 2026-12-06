---
name: animation
description: Make a standalone animation, in the chronicle story style, that plays anywhere: a painted watercolor scene with callouts, or an animated diagram drawn as SVG. Exports one self-contained SVG, an HTML embed, a poster PNG, a GIF and an MP4 for web pages, docs sites, READMEs, Confluence, Notion, Slack, email and slides. Use for incident and launch moments, mechanisms and pipelines drawn by hand, onboarding visuals, or any story moment that should move outside a story page. For architecture diagrams, request and event flows, sequence diagrams and ERDs use blueprint.
---

# chronicle animation: standalone animations that paste into anything

An animation is one `animation.json` in a run folder. Claude writes what the figure shows
and the steps it plays; code lays it out, times it, draws it and exports it. The output
is a single SVG whose motion is CSS keyframes on one clock, so the same file plays in a
browser, inside an HTML page, as an `<img>`, and frame by frame for GIF and video.

Three kinds share the timeline, the stage (title, captions, step bar) and the theme:

| Kind | Claude writes | Use for |
| --- | --- | --- |
| `scene` | a watercolor drawing (as for a story plate) and numbered spots | a story moment: an incident, a launch, a place |
| `diagram` | an SVG drawing with ids, in the story diagram format | a mechanism, a pipeline, any drawn figure, a story page's diagram as it is |
| `rig` | a drawing with a rig (parts that turn about pivots) and a gait | an animal or machine moving: a trot, a grazing head, a claw, wings |

Pick `scene` when a picture carries the point better than a chart, and `diagram` when the
user has a drawing or the figure is not boxes and links. Software made of parts that talk
to each other is blueprint's: its `tad` kind lays out and routes the parts in code. For an
architecture, a request or event flow, a sequence diagram or an ERD, build nothing here:
say blueprint makes it and give its install line,
`/plugin install blueprint@10x-agent-marketplace`. Draw it as a `diagram` only when the
user then asks for a hand-drawn figure.

## 1. Settle the brief

Ask only what the request leaves open (one AskUserQuestion, at most 3 questions):

- **Where it goes**: a web page, docs, a README, Confluence or Notion, Slack, email, a
  slide. This picks the formats (`${CLAUDE_PLUGIN_ROOT}/src/chronicle_engine/references/formats.md`) and the frame size.
- **The point**: the one thing the viewer should understand. Steps build toward it.
- **Sources**: the design doc, repo, diagrams, runbook or notes the parts come from.

Note brand colors and type. With mock data, say so in `meta.credit` ("Example data").

## 2. Start the run folder

```bash
"${CLAUDE_PLUGIN_ROOT}/scripts/chronicle" animate new chronicle-runs/<slug> --kind scene --title "Title"
```

It writes `animation.json` and `facts.json` (and `drawing.svg` for a diagram) and adds
the runs folder to `.gitignore` in a git working directory.

## 3. Write the figure

Read `${CLAUDE_PLUGIN_ROOT}/src/chronicle_engine/references/animation-format.md` for the shared keys, the steps and timing. Then:

- **diagram**: read `${CLAUDE_PLUGIN_ROOT}/skills/animation/references/diagram-and-scene.md` and the diagram classes in
  `${CLAUDE_PLUGIN_ROOT}/src/chronicle_engine/references/blocks.md`. Give every part an `id`; give each path a
  packet runs along an `id` and draw it in the direction of travel.
- **scene**: read `${CLAUDE_PLUGIN_ROOT}/skills/animation/references/diagram-and-scene.md` and the story skill's
  `${CLAUDE_PLUGIN_ROOT}/skills/story/references/illustration.md`. Put a `data-anchor` where each spot goes.
- **rig**: read the Rigs section of the story skill's `${CLAUDE_PLUGIN_ROOT}/skills/story/references/illustration.md` and
  `${CLAUDE_PLUGIN_ROOT}/skills/animation/references/diagram-and-scene.md`. A scene's drawing may hold rigs too; their gaits play
  on the loop.

Numbers in captions, labels and drawings are fact tokens (`{{ci.median_minutes}}`), as
in a story. Write `theme.concept` first, then the palette and fonts, as in the story
skill's `${CLAUDE_PLUGIN_ROOT}/skills/story/references/identity.md`.

## 4. Write the steps

Each step is one beat with a caption of one sentence. 3 to 6 steps; the first shows the
entry point, the last lands the point. A step shows parts, runs flows, focuses, pulses
and sets states. Code times each step from its caption's reading time and what it plays.

## 5. Build and look

```bash
"${CLAUDE_PLUGIN_ROOT}/scripts/chronicle" animate check chronicle-runs/<slug>/animation.json
"${CLAUDE_PLUGIN_ROOT}/scripts/chronicle" animate build chronicle-runs/<slug>/animation.json --formats svg,html,png,gif
```

`check` validates ids, fact tokens, the drawing and the theme. `build` writes into
`build/`: `animation.svg`, `embed.html`, `index.html`, and with a local Chromium or
Chrome `steps.png` (the end of every step), `poster.png` (the still) and the GIF. Add
`mp4` for slides and chat (needs ffmpeg; WebM is written without it).

Read `build/steps.png` with the Read tool before sharing. Fix overlapping labels, parts
that appear in the wrong step and text that is too small, then build again.

## 6. Deliver

- Give the files that fit where it goes (`${CLAUDE_PLUGIN_ROOT}/src/chronicle_engine/references/formats.md`), with one line each.
- To share a link, publish `build/index.html` with the Artifact tool (`icon: "chart"`,
  a one-sentence `description`). Ask once first when the figure holds company data.
- To change it, edit `animation.json`, rebuild and republish the same path.

## Files

- `${CLAUDE_PLUGIN_ROOT}/src/chronicle_engine/references/animation-format.md`: the animation file, frames, timing, steps per kind.
- `${CLAUDE_PLUGIN_ROOT}/skills/animation/references/diagram-and-scene.md`: drawn diagrams, painted scenes and rigs.
- `${CLAUDE_PLUGIN_ROOT}/src/chronicle_engine/references/formats.md`: each export and where to use it, with embed snippets.
- `${CLAUDE_PLUGIN_ROOT}/examples/animation-diagram/`: a pull request's path to production.
- `${CLAUDE_PLUGIN_ROOT}/examples/animation-scene/`: the Keystone story's jammed conveyor,
  animated from the story's own drawing and facts.
