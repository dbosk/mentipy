# Poll results in the notes, and `mentipy export --format latex`

Design note for the `notes-results` branch, 2026-12-04.  It is the plan
approved before the work began, with its per-kind table mended, and a
closing section, "What was built differently", that records where the
implementation departs from it.  Where the two disagree, that section
and the code win.

## Context

A Mentipy question in a didactic deck shows a slide with a QR code. In the
notes (the article side of a beamer deck, `layout="auto"` or `"article"`),
the helper shows only the prompt, on purpose: "the reader should not be able
to tell that the question was ever a poll" (`latex.nw`,
`_render_article_question`). The lecturer wants the answers the class gave to
appear in the notes when there are any. The notes are read by students, as a
record of what the class answered, and by the lecturer, to reflect on it or
compare with next year. The lecturer also wants a command that prints a
question's results as LaTeX, to paste or `\input` elsewhere by hand.

## Decisions taken with the user

- Readers: students and the lecturer (both).
- Which answers: every answer ever (`window="all"`) by default, plus an
  optional **since** cut (date or datetime) to keep one class's answers when a
  store is reused across rounds. No session window: it moves on every server start.
- Free text (open answers, pin comments): **summary only by default**;
  verbatim only with an explicit switch (`notes_answers=True`,
  `--answers`). Word-cloud frequencies count as a summary.
- Opt-in: a per-call **keyword plus a config key**; the keyword wins.
  Exception: `notes_since` is **keyword only**. The config file is per user,
  not per deck (`store.config_path()`), so a global since would silently cut
  answers in every deck. A deck passes it with its shared keywords, like `locale=`.
- A question asked twice in a run: results at the **first ask only**. Later
  asks show the prompt alone (the pool is shared, issue #94).
- Word clouds in whole-answer mode (no splitting): their "words" are whole
  answers, so their list follows `notes_answers` like open text (my call,
  following from summary-only).
- Approach **A + B**:
  - A: the helpers attach results right after the prompt in the article branch.
  - B: a standalone helper the author places anywhere (e.g. after the
    explanation, keeping try-first-tell-later in the notes), plus
    `mentipy export PREFIX --format latex`.

## Approaches considered

- **A only** (keyword attaches results after the prompt): smallest, but in the
  notes the results then come before the explanation, and there's no way to show
  them anywhere else.
- **B only** (placeable helper): flexible, but the author has to name the
  question a second time for every poll.
- **Frozen snapshot files** (export after each lecture, notes `\input` them):
  reproducible, but it adds a manual step per lecture. Rejected in favour of a
  live read with `since`.
- **Chosen: A + B**, sharing one renderer.

## Design

### One renderer: `results_latex(results, *, catalogue, answers=False) -> str`

In `src/mentipy/latex.nw` (new section "Results in LaTeX"). It takes the dict
from `Store.results()` and returns plain LaTeX that needs no extra packages
(`tabular` plus `\rule` bars), so it works in any preamble. It returns `""`
when `results["total"] == 0`. Text goes through the existing escapers:
`_render_inline` for prompts and options (code spans), `_render_plain` for
scale labels, `_escape_latex` for answers. Per kind:

| Kind | Default (summary) | With `answers=True` |
|---|---|---|
| MC | row per option: label, bar ∝ percentage, `count (pct %)`; mode in bold; multi notes "% of respondents" | same |
| Scale | row per value low..high (end labels), bar, count; mean, median, sd, n | same |
| Ranking | options in `order`, mean rank, number who ranked it; unranked last | same |
| Word cloud (split) | the rendered cloud (below); unique/total tokens | same |
| Word cloud (whole answer) | unique/total counts only | plus the rendered cloud |
| Open text | responses, mean length | plus a list of answers (text part; files named, not inlined) |
| Pin image | heat map composited onto the image (below), pin count | plus a list of non-empty comments |
| Pin text | the content with per-character heat (below), pin count | plus comments |

### Word clouds in LaTeX (user's requirement: the rendered cloud)

LaTeX cannot include the web's inline SVG, so each `render` mode gets its
LaTeX counterpart (`server.nw:3472`):

- `render="svg"`: if the optional `wordcloud` package imports, build the
  `WordCloud` with **the same parameters** as `_render_wordcloud_svg_with_package`
  (720×480, `random_state=0`, `prefer_horizontal=1.0`, `#111`), but with a white
  background (`mode="RGB"`) for print. Then `generate_from_frequencies(...)
  .to_image()` gives a PNG `Q-<prefix>-cloud.png` in the QR directory (with
  `write_whole`), included with `\includegraphics[width=\linewidth]`. Move the
  shared parameters into one constant used by both server and LaTeX, so the
  layouts stay the same. Any exception falls back, as on the web (warning).
- Without the package, and for `render="scaled"`: a typeset flow layout. Each
  word is escaped (`_escape_latex`) and `\scalebox`'d (graphicx) by
  `_wordcloud_font_scale` (move it to `questions.nw` so both use it), centred,
  separated by `\quad`, and allowed to wrap.
- `render="table"`: a `tabular` of word, count and share, like
  `_render_wordcloud_table`.

Tests: the PNG case is skipped without `wordcloud`; the typeset case escapes
`%`, `_` and `{`; a whole-answer cloud gives nothing visual unless `answers` is
on.

### Pin heat maps in LaTeX (user's requirement)

**Pin image: composite PNG.** At build time Pillow (already a dependency)
draws the web's heat map onto a copy of the image. It uses the same recipe as
`_render_pin_heatmap` (`server.nw:4277`): `bin_pins`, then `smooth_pin_grid`
with `PIN_HEATMAP_KERNEL`, then normalising to the smoothed peak,
`pin_heat_color`, `_pin_heat_opacity` and the floor, then a Gaussian blur
matching `stdDeviation=0.5` cell. The bins come from the `heatmap_bins`
setting. The image bytes come from the store's sidecar. Move the shared
constants and the opacity function out of `server.nw` into `questions.nw`, next
to `pin_heat_color`, so that both use one recipe. The PNG is written with
`write_whole` (unchanged bytes keep the file) into the QR directory as
`Q-<prefix>-heat.png`, and the LaTeX path is given as the author would write it
(the base-directory rule: files resolve, LaTeX paths don't). It is rendered as
`\includegraphics[width=\linewidth]{...}`. `export --format latex` writes the
PNG beside the output path's directory, or into `--qr-dir` (builder's call;
say where in the help).

**Pin text: per-character heat, the way `mentipy view` does it** (user's
call). `_render_terminal_pin_text_heatmap` (`cli.nw:1554`) already maps pins to
characters: `bin_pins(pins, columns=longest line, rows=line count)`, then
`smooth_pin_grid` with `TERMINAL_PIN_TEXT_KERNEL` (along the line) and
`TERMINAL_PIN_TEXT_ROW_KERNEL` (nearly a point across lines), so an inexact
column is absorbed. No change to the web. Move that grid computation into
`questions.nw` as `pin_text_heat(content, pins) -> (lines, grid, peak)`, with
the two kernels and the floor, and have both the terminal and LaTeX call it.
The terminal's output must stay byte-identical (its existing tests pin it). The
notes reprint the content in `\ttfamily`, a line per source line padded to the
grid width, as the terminal does. Each character is escaped
(`_escape_latex_code`; spaces made visible-width with `\ ` or `~`) and set in
a `\colorbox` (`\fboxsep=0pt`) whose colour is `pin_heat_color(intensity)`
blended toward white by `_pin_heat_opacity` (no transparency is needed). Runs
of the same colour are merged, and cells below the floor stay plain. It needs
`xcolor`: check in the real compile whether beamer and beamerarticle load it.
If not, the manual and `mentipy.sty` state the requirement. Like the terminal,
this applies to every `language`, prose and `latex` included, whose web
layout wraps, so their columns are rougher. It is a known limit the terminal
already has (my call: one rule for both; mention it in the manual).

Labels ("Responses", "Mean", "Median", "Standard deviation", "Mean rank", …) are
`notes.*` entries in `MESSAGES` (`catalogue.nw`, en+sv), emitted as
`\providecommand` macros so a deck can override them, by reusing `_SlideLabels`
(generalise it to take a macro table; add `NOTES_LABEL_MACROS` with a parity
test like the one for `SLIDE_LABEL_MACROS`). Numbers keep the decimal point.

### `since` in the store

`Store.results(full_hash, *, window="all", since=None)`: `since` is a
`datetime`; the effective cutoff is the later of the window's cutoff and
`since`. The `"since"` echo is an ISO string or `None`, because `export`
does `json.dumps` on the dict. `store.parse_since(value: str | date | datetime) -> datetime`: an ISO
date means local midnight; a naive datetime is local time; an aware one is kept.
Compare only through `parse_timestamp` (CLAUDE.md). `results()["since"]`
echoes the value used (or `None`).

### A: keywords on every helper

`question()` and all seven wrappers (`mc`, `open_text`, `scale`, `word_cloud`,
`ranking`, `pin_text`, `pin_image`) get
`notes_results: bool | None = None`, `notes_since: str | date | datetime | None = None`,
`notes_answers: bool | None = None`. `None` falls back to new config keys
`notes_results` (default `False`) and `notes_answers` (default `False`) via
`store.nw` (`<X>_CONFIG`, `DEFAULT_<X>`, `DEFAULT_SETTINGS`, and the boolean
tuple in `_coerce_setting_value`). `notes_since` has no config key. Repeats:
`question()` asks the store whether the hash was already registered earlier in
this run (from `_REGISTERED_THIS_RUN`, before this registration), and if so it
skips the results. When on, at a first ask, and the question has answers,
`_render_article_question` (thread `catalogue` into it from `_render_question`
and `_render_auto_question`) appends
`\par\medskip` + `results_latex(...)`, for both the `article` and `auto`
layouts (also `article+qr`). The slide never changes. These are rendering
options: not on `Question`, not stored, never hashed. Catalogue: the slide's
(`_slide_catalogue(locale)`).

Freshness: notes read the answer log at every PythonTeX run, and the user keeps
`--rerun=always`, so each build shows the current answers. Reading touches no
store bytes.

### Options in the notes: `notes_options`

This was requested by the SSE lecture deck's session, and the user approved it
here. Readers of the notes cannot try an MC poll, and prose about "its four
options" points at nothing. `notes_options: bool | None = None` on
`question()` and the seven wrappers, plus the config key `notes_options`
(default `False`, so existing notes don't change). When on, the article
branch prints the choices after the prompt, escaped like the slide's options
(`_render_inline`), with no instructions such as "Choose exactly one" and no
type: MC and ranking options as an `itemize`; scale as its range with end
labels (builder's call on the exact form); nothing extra for other kinds. When
the results table is printed, it already lists every option, so the plain list
is left out. CLI: `--notes-options` on the render subcommands. It replaces the
deck's `with_options` post-processing hack (reply to that session with the
name and the released version). Update the mentipy skill's
`references/beamer-decks.md` line "The notes show the prompt alone … no
options" after the release (memory: skill update on release, released
behaviour only).

### B: `poll_results(target=None, *, store=None, since=None, answers=False, locale=None) -> str`

**The helpers' return value carries the question** (user's choice). Today
`question()` and the seven wrappers return a plain `str`. They will return
`Poll(str)`, a `str` subclass in `latex.nw` with read-only `.prefix`, `.hash`
and `.question` (the frozen `Question`). It stays a string, so every existing
deck (`print(mc(...))`) is unchanged. String operations (`+`, `rpartition`)
give a plain `str` and drop the attributes; document that in the manual.
`Poll` goes into the facade. Test: `isinstance(result, str)`, equality with
the old LaTeX, and the attributes match `store.metadata(...)`.

`target`: a `Poll`, a `Question`, a prefix string, or `None` = **the question
this run registered last in this store** (read from `_REGISTERED_THIS_RUN`; a
new public `Store.last_registered()` in `store.nw`). The usual use is
`q = mc(...)`, then `print(q)`, then, after the discussion,
`print(poll_results(q))`. Variables persist across `pycode` blocks of a
session, because one PythonTeX run is one process, which
`_REGISTERED_THIS_RUN` already relies on. With no argument, it is the last
poll asked. `None` with no
registration in the run raises `ValueError` with a clear message. Plain
LaTeX, no `\mode` wrapping: the author places it (in `\mode<article>{…}` for
notes only, or on a slide such as "last year's answers"). An unknown prefix
raises. It returns `""` when there are no answers. Exported from the package
facade.

### Export subcommand

`mentipy export PREFIX --format latex [--since D] [--answers] [--locale L]`
prints `results_latex(...)`. `--since` applies to every format (json/csv
too); `--answers` and `--locale` apply only to latex (warning otherwise, builder's call).
`EXPORT_FORMAT_OPTION` help: `json, csv or latex`.

### `mentipy render`

`--notes-results/--no-notes-results`, `--notes-since`, `--notes-answers` on all
seven render subcommands, via `_render_common_kwargs`, for render-built decks.

## Non-goals

- pgfplots/TikZ charts.
- Changing the slide, the web pages, the hash, the stored question, or the
  stored answer format.
- A session window for notes.

## Implementation steps (literate: edit `.nw`, tangle, never hand-edit `.py`)

1. `store.nw`: `parse_since`, `since=` in `results()` (+ `"since"` echo),
   `last_registered()`, a "registered earlier in this run" query, three config
   keys (`notes_results`, `notes_answers`, `notes_options`). Tests: date/naive/aware parsing; since cuts; since + window takes the
   later; `"since"` echo JSON-serialisable; `last_registered` per store path.
2. `catalogue.nw`: `notes.*` messages en+sv (parity tests cover them).
3. `latex.nw`: `NOTES_LABEL_MACROS`, generalised label collector,
   `results_latex` per kind, `poll_results`, keywords on `question()` and the
   seven wrappers, article-branch appending; update `HELPER_FACTORIES` tests.
   Tests per kind (escaping of `_`, `%`, `<`, code spans, blank lines); empty →
   `""`; summary vs answers for open/pin/whole-answer cloud; mode<article>
   contains results and mode<presentation> doesn't; repeat in a run shows
   results once; config fallback; keyword wins; `notes_options` lists escaped
   options (with `%`, `_`, `<`, a code span, a leading `[`), is absent by default,
   and is left out when the results table is shown.
4. `mentipy.nw`: export `results_latex`, `poll_results`; extend facade test.
5. `cli.nw`: `export --format latex --since --answers --locale`;
   render flags; `CONFIG_KEY_HELP` for the new keys; `_latex_reference()`
   text plus its test; thin tests per flag.
6. `doc/mentipy.nw`: a subsection "Answers in the notes" with a PythonTeX
   example (A and B), the export command, privacy note on `notes_answers`,
   `\ltnote`; extend the excerpt filters. `make -C doc clean` first (new pycode
   blocks).
7. `questions.nw`/`server.nw`/`cli.nw`: move the image heat recipe constants
   and the opacity function into `questions.nw`, and the terminal's pin-text
   grid into `pin_text_heat` (the terminal tests stay green, unchanged). LaTeX
   pin-text heat with tests: the hottest character is the pinned one; a pin past
   a short line's end shows on the padding; escaping of `\`, `{`, `%`, `~`.
   Pillow compositing in `latex.nw` with a test that decodes the PNG and finds
   the hottest pixel at the pin. The word-cloud PNG and its typeset fallback.
8. Design note committed as `docs/superpowers/specs/2026-12-04-notes-results-design.md`
   (this section); update CLAUDE.md (new keys, renderer location, design principle
   "notes results are rendering, never identity").

## Verification

- `make -C tests unit/test_store.py unit/test_latex.py unit/test_cli.py unit/test_catalogue.py unit/test_mentipy.py`
  then `poetry run pytest tests/unit -q`; full `make test`.
- A real compile: a beamer deck plus a beamerarticle notes file with one question
  of each kind, answers recorded through `Store.record`, built with
  `pdflatex`+`pythontex` (`-interaction=nonstopmode`). Check that the notes PDF
  has the tables, that the slides PDF is unchanged, and that a Swedish locale gives
  Swedish labels. Add it as a skipped-without-pdflatex integration test like the
  sty one.
- `mentipy export <prefix> --format latex --since 2026-12-01` on that store,
  and `\input` the output in a plain `article`.
- Mutation check: drop the `since` cut, and the `total == 0` guard; tests must fail.
- `make -C doc mentipy.pdf LATEXFLAGS="-shell-escape -interaction=nonstopmode"`;
  grep for `^!`, `Maximum runs`.

## What was built differently

- **Pillow is a direct dependency.**  The plan assumed Pillow was one
  already; it was only a transitive one.  `pyproject.toml` now lists
  `pillow (>=13.0.0,<14.0.0)`, which the pin image's heat map and the
  word cloud's PNG need.  `wordcloud` stays optional: without it a
  `render="svg"` cloud is typeset (`\scalebox`ed words) instead.
- **No package is required, but pictures and colours are guarded.**
  Compiling showed that `beamerarticle` loads `xcolor` but not
  `graphicx`, and a plain `article` neither.  Each picture, the typeset
  cloud's `\scalebox`, the heat colours and the code listing therefore
  sit in `\ifdefined\includegraphics` (`\scalebox`, `\colorbox`,
  `\Verbatim`) with a text fallback after `\else`.  The manual tells a
  notes document to load `graphicx`.
- **`results_latex` takes the picture paths.**  Its signature is
  `results_latex(results, *, catalogue=ENGLISH, answers=False,
  picture_dir=None, picture_path=None, image=None)`: files resolve under
  `picture_dir`, the LaTeX names `picture_path` (default `picture_dir`),
  and `image` is the pin image's bytes.  Without `picture_dir` it is pure
  and writes nothing.  The helpers and `poll_results(..., qr_dir=None)`
  pass the QR directory; `mentipy export` has `--picture-dir`.
- **A code pin text is a Pygments listing in a file.**  The plan's
  `\ttfamily` reprint with `\colorbox`es stays for prose, `latex` targets
  and languages without a lexer.  A target with a lexer is typeset from
  Pygments' tokens (`LatexFormatter`, default style, commands prefixed
  `mentipyPY`) in fancyvrb's `Verbatim`, each run of heat a `\colorbox`
  around the tokens' own colours.  `Verbatim` cannot stand in the
  argument of `\mode<article>{...}`, so the listing is written to
  `Q-<prefix>-code.tex` in the QR directory and `\input`; the style's
  definitions go to `mentipy-pygments.tex`, read once per document.  A
  deck's `\setminted{style=...}` is not followed.
- **Tabs count as the browser counts them.**  `pin_text_heat` expands
  tabs to 8-column stops, so a pin on an indented line lands on the
  character the respondent saw.  This changed the terminal's view for
  content with tabs; for content without tabs it stayed byte-identical.
- **Respondent text is made typesettable.**  Characters `pdflatex`
  cannot set (emoji, Greek, Cyrillic) in answers, comments and cloud
  words become `?` (`_typesettable`), so a student's input cannot stop
  the lecturer's build.  The lecturer's own text keeps the slide's
  escaping rules.
- **`--notes-options` on the render subcommands**, as on the helpers,
  together with the three flags the plan named.
- **`mentipy export`**: an unknown format is rejected before anything
  else; `--answers`, `--locale` and `--picture-dir` with another format
  give a warning on stderr; a `--since` that `parse_since` cannot read is
  a usage error naming the accepted forms.

- **A cloud split at custom separators counts as phrases.**  Review
  found that `separators=","` leaves each item as the student wrote it
  ("john smith is lazy"), so the lecturer chose to gate it like a cloud
  of whole answers: only a cloud split at the default separators
  (`effective_separators() is None`) is drawn without `notes_answers`.
