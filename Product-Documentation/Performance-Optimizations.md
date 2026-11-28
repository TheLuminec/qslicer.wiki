This page records how the slicer was made responsive on large circuits: how the time was measured, where it went, what was changed and why, what was deliberately left alone, and the traps hit along the way. It is written for whoever works on performance next, person or AI session, so they can start from the numbers instead of rediscovering them.

> [!note] Summary:
>
> - **The benchmark is the Shor example** (`qslicer/examples/shors_algorithm.py`): 12,776 instructions on 13 qubits, 23,953 dependency edges, 11 circuits. Every number below is for its main circuit.
> - **The lag was in the browser, not the slicer.** The graph rebuilt all 141,560 of its SVG elements on every click, slice, filter and drag; a node click blocked the page for about 2 s, while the server computed the slice in 20 to 40 ms.
> - **The fix was to draw only what is in view** and to turn state changes into class changes. The page now holds about 350 graph elements, a click blocks for under 1 ms, and a slice shows 33 ms after the click. SVG, the layout, the PNG export and server-side slicing all stayed.
> - **The server sends half as much, once.** Gate reference cards go once per response instead of once per node (11.3 MB to 5.8 MB, 280 KB gzipped), the linters share the analysis's dependence graph, and an identical request is answered from a cache.
> - **The desktop viewer (`qslicer viz`) was rewritten the same way:** only what is in view becomes matplotlib artists, labels are glyph outlines rather than `Text`, and a pan or hover redraws only the graph over a saved background. On Shor a pan step or hover takes about 25 ms, a click-to-slice about 50 to 70 ms. See [The desktop viewer](#the-desktop-viewer-qslicer-viz).
> - **Still slow:** the first, cold analysis of a large file (about 2.2 s of static parsing for Shor). See [What is left](#what-is-left).
> - **The numbers on this page are from early November.** Since `if_test` bodies became their own nodes, Shor rebuilds to 12,821 instructions and 22,444 edges. The tool paper measured about 2 s to parse and build the graph and 8 ms for one slice (Intel Xeon W-2140B, 32 GB). The page has not been re-measured as a whole.

---

### Contents

1. [The benchmark](#the-benchmark)
2. [Where the time went](#where-the-time-went)
3. [Decisions](#decisions)
4. [Browser: the graph](#browser-the-graph)
5. [Browser: the instruction table](#browser-the-instruction-table)
6. [Browser: keeping analyses in the tab](#browser-keeping-analyses-in-the-tab)
7. [Server](#server)
8. [The desktop viewer (qslicer viz)](#the-desktop-viewer-qslicer-viz)
9. [Results](#results)
10. [How to measure](#how-to-measure)
11. [Traps](#traps)
12. [Tests that guard this](#tests-that-guard-this)
13. [What is left](#what-is-left)
14. [References](#references)

---

## The benchmark

`qslicer/examples/shors_algorithm.py` is Shor's algorithm end to end, factoring 21 with Beauregard's 2n+3 qubit circuit and a semiclassical QFT. It is listed on the Slicer page as "Shor's algorithm (parser stress test)" under Analysis showcases.

| | |
|---|---|
| Main circuit | `order_finding(a=2, N=21)`: 13 qubits, 10 classical bits, 12,776 instructions, 23,953 edges |
| Other circuits | 10, from the Circuit picker: each `c-U(a)` (1,269 instructions), each `cmult(a)` and its inverse (632) |
| Graph width | 1,060,414 px of content. At the default zoom (0.55) about 1,330 px of it is on screen, roughly 0.1 % |
| Why it is useful | It is large, it is built inside functions from `main()`, and its doubly controlled phase gates (`mcphase`) make long, dense edge sets |

The file has three changes from the program it came from, so it analyzes without asking for anything: `--a` defaults to 2 (0 picks a random base), `main()` passes `args.a or None`, and the same circuit is kept at module level as `qc`, so the tests can check the static rebuild against Qiskit's own.

## Where the time went

Measured before any change, on the developer laptop. Browser numbers are script time from inside the page (see [How to measure](#how-to-measure)); paint comes on top of them.

| Step | Cost | Cause |
|---|---|---|
| Analyze request, warm | 1.35 s, 11.3 MB | Linters about 1.0 s of it (a second dependence graph, ten overlapping slices in QD01); `_describe_nodes` 0.54 s, mostly `_format_param`; **10.1 MB of the response was `nodes`**, because each node carried a full copy of its gate's reference card |
| First render | 550 ms | `render()` built every node `<g>` (4 to 8 children each) and every edge `<path>` with its own `<title>` |
| `fit()` | 1,686 ms | `getBoundingClientRect()` on the SVG forced a layout of all 141,560 elements |
| Second render | 690 ms | `handleAnalysis` called `setData` and then `setActiveDeps`, which rendered everything again |
| Instruction table | (not timed) | 12,776 rows built up front, three listeners each |
| **Node click** | **~2.1 s blocked** | `endDrag` re-rendered (830 ms), then `setSlice` re-rendered (675 ms), then a forced layout (578 ms), then every table row was rewritten |
| Slice on the server | 20 to 40 ms | Plain BFS over the cached dependence graph. Never the problem |
| Pan step | ~30 ms + repaint | One transform on the root, but the browser repaints all 141,560 elements, about 38,000 of them `<text>` |
| Drag a node | ~150 ms per mouse move | `_renderEdges()` rebuilt all 23,953 edges on every `pointermove` |
| Switching circuits | ~5 s | A new request, then tearing down and rebuilding all of the above |

The lesson: almost all of the graph was off screen all of the time, and the code paid for all of it on every interaction.

## Decisions

Asked of the project owner, with the option chosen:

| Question | Chosen | Not chosen, and why |
|---|---|---|
| Where are slices computed? | **On the server.** The Python slicer stays the only implementation; a slice costs one round trip (~50 ms locally). | In the browser: instant, but the reachability logic would exist twice. |
| Keep analyses in the browser? | **Yes, about 60 MB**, sized by nodes plus edges, oldest dropped first. | 200 MB, or none. |
| How to see a whole long circuit? | **An overview strip** under the graph. The main view keeps its zoom limit (0.15), which is what keeps the drawn set small. | Full zoom-out with simplified drawing: zooming all the way out would put every node back in the DOM. |
| The instruction table | **Draw only the rows in view.** Find-in-page then only sees drawn rows. | Build lazily in chunks: simpler, but still 12,776 rows. |

Decided without asking: keep SVG rather than move to canvas. With the zoom limit, at most a few hundred nodes are ever visible, so culling gets canvas-like speed while keeping CSS styling, hover cards, the PNG export and the existing tests.

## Browser: the graph

All of this is in `webapp/static/js/graph.js` (`QGraph`). Its public API did not change, so `slicer.js` calls it as before.

### Only what is in view exists

- **The drawn window** is the view in content coordinates, plus half a view (`OVERSCAN = 0.5`) on every side. `_cull` makes the DOM hold exactly the nodes and edges whose boxes overlap it.
- **It is recomputed only when the view leaves the window** (`_afterViewChange`). Panning inside the window changes one transform and nothing else. Zooming out past the window, a resize, a range change or the end of a drag recomputes it.
- **The test is a linear scan** of all nodes and all edges, a few milliseconds even for Shor. No spatial index was needed; add one only if circuits get ten times bigger.
- **Boxes:** a node's box covers its shape, the wires its span reaches and the classical wires its ticks drop to (`_nodeBox`). An edge's box covers both ends plus `EDGE_BOW` (70 px) above and below for the curve, and the classical wire it runs along (`_edgeBox`). Long edges are kept correctly because the box spans both ends.
- **What exists is tracked** in `mountedNodes`, `mountedTicks` and `mountedEdges` (id or edge index to element). A node that leaves the DOM while hovered gets `onHoverEnd` called, because the browser never sends its `mouseout`.

### State changes are class changes

- `setSlice`, `setMarked`, `setActiveDeps`, `setSelectedQubit` and hover only call `_refreshClasses`, which rewrites the `class` attribute of what exists. Elements created later read the same state through `_nodeClass`, `_edgeClass` and `_tickClass`.
- **Rule for future edits:** a new visual state goes into those class functions and into `_refreshClasses`, never into a rebuild. `render()` (rebuild the lanes and what is in view) is only for the lint toggle, the range, and a layout reset.
- **Edge metadata is computed once per graph** (`prepareEdges`): each edge's rank among parallel edges and, for an edge carried by a classical bit, which bit. Before, this was recomputed inside every render. `routed`, the bits an edge already runs along, is recomputed when the range changes.

### One set of listeners

- Hover, click and drag are handled once, on the node layer (`_installNodeEvents`), found through `event.target.closest('.node')`. Before, every node had six listeners, about 77,000 for Shor, torn down and added again on every render.
- Hover uses `mouseover`/`mouseout` with a `relatedTarget` check, since `mouseenter` does not bubble.
- A drag captures the pointer on the node's `<g>`; captured events still bubble to the layer.
- **Dragging moves only the node, its ticks and its own edges** (`_moveNode`, using `edgesByNode`). A click that did not move no longer re-renders anything; it just calls `onNodePick`.

### Smaller things that mattered

- **The SVG's size is cached** (`viewW`, `viewH`) and kept current with a `ResizeObserver`. Nothing on a hot path calls `getBoundingClientRect()` any more; `_view()` measures only when the cache is empty.
- **Labels by zoom level.** Below 0.4 the index and line labels are hidden (`lod-mid` on the root), below 0.25 the gate names too (`lod-far`). Text is the costliest thing to paint and unreadable at that size. The PNG export's stylesheet has the same rules.
- **`fit()` on a strip too long to fit** even at the zoom limit anchors on its left end rather than showing its middle.

### The overview strip

- A `<canvas class="graph-overview">` that `graph.js` creates under the graph. It appears only when the circuit is wider than the view, and is an overlay, so showing it does not resize the graph.
- **Drawing:** each instruction is a mark on every wire it touches, colored by category; the slice, the criterion and source marks in their own colors; instructions outside the range dimmed. Marks of one color are batched into one `Path2D` and filled once. This base image is drawn to an offscreen canvas only when data, slice, marks, range, lint or size change (`_overviewDirty`); a pan only redraws the view outline over it.
- **Marks on wires, not bars across them.** The first version drew a bar from each gate's first wire to its last. Most Shor gates span the register, so the strip was solid purple. Marks per wire show which wires are busy where.
- **Lint:** with Lint markers on, a 5 px band along the top marks every instruction a finding is about, in its worst severity's color (errors drawn last), and a wire a finding is about (QD07) is tinted red.
- **Interaction:** click or drag to centre the view there, scroll over it to pan.

## Browser: the instruction table

In `webapp/static/js/slicer.js` (`renderInstructions`, `drawTableRows`, `wireInstructionTable`).

- **Only the rows in view exist**, plus 30 either side, between two spacer rows whose heights stand in for the rest. Redrawn on scroll (once per animation frame), when the tab is shown, on resize, and when slice or mark state changes.
- **Rows are one line high** (`white-space: nowrap` on the cells), so a row's height is measured once and row positions are arithmetic.
- **State lives in a `table` object** (`slice`, `criterion`, `picked`) and rows are drawn from it. A slice now redraws about 70 rows instead of rewriting 12,776.
- **One set of listeners** on the `<tbody>` for click, line links and hover.
- **The scroll container must have a bounded height.** Below 1,000 px wide the panes stack and the output pane used to grow with its content, a 400,000 px page for Shor. It now has a fixed height (85vh) there.
- **No top padding on that scroll container.** The sticky header stops at the container's padding edge, and with padding rows showed through a 12 px strip above it.

## Browser: keeping analyses in the tab

Also in `slicer.js` (`analysisCache`, `cacheGet`, `cachePut`, `analyze(fresh)`).

- **Key:** the whole request body as JSON (source, filename, profile, language, sorted lint selection, picked values, circuit index). Only successful analyses are kept.
- **Budget:** 150,000 nodes plus edges across all entries, which is about 60 MB. Shor's main circuit is about 37,000, roughly 15 MB once parsed; the tab's heap was 25 to 29 MB with the main circuit and one sub-circuit kept.
- **A forgotten token is recovered.** A cached analysis carries the server's token, and the server keeps only 24 analyses and loses them on restart. When a slice comes back `stale`, the page drops that cache entry, analyzes again with `analyze(true)`, and then repeats the slice.
- **Known gap:** the page's first analysis can run before the Lint picker has loaded, and the selection it records then differs from the picker's, so the first switch back to that circuit misses this cache once (it then hits the server's response cache, about 0.5 s).

## Server

Done by a subagent working in parallel on the server files only, then reviewed and re-tested.

| Change | Where | Effect |
|---|---|---|
| Gate reference cards once per response: top-level `gates` `{name: card}`, nodes keep `name` and `category` | `webapp/analysis.py` (`_describe_gates`) | 11.3 MB to 5.8 MB raw. `graph.js` reads `data.gates[node.name]`, with `node.gate` as a fallback |
| One dependence graph per analysis | `LintContext(dependence_graph=...)` in `qslicer/lint/registry.py`; `graph_once()` in `analysis.py` | The dependence linter used to build its own. Without a provider (CLI, benchmark) a context still builds and memoizes one |
| QD01 in one walk | `_live_nodes` in `qslicer/lint/plugins/dependence_checks.py` | One backward walk from all classical-bit writers, instead of one slice per writer. Same live set, checked on every example |
| Parameter formatting memoized | `_format_number` (`lru_cache`) in `analysis.py` | `_describe_nodes` 0.48 s to 0.125 s; output byte-identical, checked on 900+ values |
| Response cache | `response_key`, `cached_response`, `store_response` in `analysis.py`; `/api/analyze` in `webapp/app.py` | An identical request is answered in under 1 ms with the same body and token. A stored response lives inside its token's `_CACHE` entry, so it can never outlive the dependence graph its token slices; 64 MB cap. Header `X-Analysis-Cache: hit\|miss` |
| gzip | `webapp/app.py` | JSON API responses of 4 KB or more are gzipped (level 5) for clients that accept it; `/api/analyze` stores the gzipped body with the response, so a hit never recompresses. The nginx config in `deploy/` does not gzip JSON, so this matters on the deployed site |
| Parse shared with the linters | `LintContext(parse=...)` | Already true for Python; the `qasm-static` route now shares its parse and dependence graph too |

A warm miss for Shor now splits roughly as: Dependence graph 0.22 s, quick checks 0.17 s, other dependence checks 0.19 s, node descriptions 0.125 s, edge descriptions 0.08 s, JSON encoding 0.065 s, gzip 0.04 s.

## The desktop viewer (qslicer viz)

`qslicer/viz/visualizer.py` was a networkx drawing that called `draw_networkx_edges` once per edge and put a `Text` on every node: fine for twenty instructions, unusable for Shor, where it had not finished building its first frame after 15 minutes (Agg canvas, killed by a timeout). It was rewritten to look and behave like the web page's graph (same layout, colors, classical-bit routing, lint markers, overview strip, circuit picker) and to stay responsive on Shor. The data side is `qslicer/viz/model.py`, which does not import matplotlib.

### Decisions

| Question | Chosen | Not chosen, and why |
|---|---|---|
| What renders it? | **matplotlib**, still the `[viz]` extra | An HTML page built from `graph.js`: identical to the web page, but the package would have to ship the web app's JavaScript, and slicing would need a server or a second implementation |
| Lint | **On by default, on a background thread**; `l` hides the markers, `--no-lint` skips running them | Off by default: the findings are half of what the web page shows |

### What made it fast

- **Culling, as on the page.** x grows with the instruction index, so the nodes in a strip are one run of ids found by bisection (`Graph.nodes_in`), and the edges are one numpy mask over their x extents (`Graph.edges_in`), about 20 µs for Shor. The drawn window is the view plus a quarter of a view either side (`OVERSCAN = 0.25`, less than the page's 0.5: matplotlib redraws every artist on every frame, so overscan is not free here). About 50 nodes and 150 edges are drawn at the default zoom, 170 and 360 at the zoom limit.
- **A fixed set of collections.** Boxes, edges, arrowheads, spans and ticks are one `PolyCollection` or `LineCollection` each, whose data is replaced on a rebuild. Curves are sampled quadratic Béziers built for all visible edges at once in numpy.
- **No `Text` in the graph.** A `Text` costs about 0.3 ms per draw in font lookup and layout; 140 labels were half the frame. Labels are now glyph outlines in one `PathCollection`: the font is monospaced, so each character's `TextPath` is made once and a label is a few array copies (`_Glyphs`). As a side effect the text scales with the zoom, as the page's SVG text does. The wire names are drawn the same way, pinned to the view's left edge.
- **Blitting.** The 17 buttons and the legend cost 31 ms per draw and almost never change. In a window, the graph axes, the overview and the three status lines are `animated`; a full draw saves the rest (`draw_event` -> `copy_from_bbox`), and a pan, hover or slice restores it and draws only those parts. A change to a button or chip (direction, lint, a dependency filter, another circuit) asks for one full draw. Redraws requested while events are still queued are merged into one (a 1 ms single-shot timer), so a drag cannot fall behind the pointer.
- **The linters off the main thread.** The quick checks import Qiskit's API tables on first use (about 1.5 s for any file), so the window opens first and the markers appear when the thread finishes, polled by a 120 ms canvas timer.

### Numbers (Shor's main circuit)

Agg canvas, time for the action and its redraw:

| | First rewrite (culled, `Text` labels, full draws) | After |
|---|---|---|
| Idle frame | 95 ms | 19 ms with blitting |
| Pan step | 257 ms | 19 to 27 ms |
| Hover | 257 ms | 25 ms |
| Click to slice | 243 ms | 48 ms (22 ms of it the slicer's BFS) |
| Pan at the zoom limit | 177 ms | 27 ms |
| Switch circuit (kept / first time) | | 50 to 65 ms / 120 ms |

In a real TkAgg window (driven with synthetic events) the Tk blit adds about 20 ms: click to slice 65 to 70 ms, drag and scroll steps 23 to 45 ms, and the markers arrived 1.5 to 1.8 s after the window opened. Opening Shor takes about 1.6 s of parsing plus 0.2 s for the dependence graph before the window shows.

### Traps

- **A collection broadcasts its widths and dash styles to the least common multiple of their lengths**, every time either is set (`Collection._bcast_lwls`). Setting a 170-long width list while the 160-long dash list of the last view is still there builds 2,720 dash patterns; that was 60 ms per pan. Set a single style first, then the widths, then the dashes (`_set_lines`).
- **On the Agg canvas `draw_idle` draws at once**, so a benchmark that calls an action and then `canvas.draw()` counts two draws. In a window it is deferred and merged.
- **`savefig` skips `animated` artists.** The toolbar's Save and `--save` would write an empty graph. `fig.savefig` is wrapped to clear the flag for the save, and the draw event skips its own pass while the flag is off, or the status lines are drawn twice.
- **Matplotlib's default keys** take `left`, `right`, `l`, `k`, `f`, `g`, `h`, `s` and more. The default handler is disconnected and called only for the keys the viewer does not use.

## Results

Shor's main circuit, same machine, before and after:

| | Before | After |
|---|---|---|
| Graph elements in the DOM | 141,560 | ~350 |
| Drawing the graph after a load | ~2.9 s | 45 ms |
| Load until the graph shows (cold server) | ~9.5 s | ~3.8 s, mostly the static parse |
| Node click, time the page is blocked | ~2.1 s | 0.7 ms |
| Click until the slice shows | several seconds | 33 ms |
| Pan step | ~30 ms + repainting everything | ~4 ms average, 9 ms worst |
| 20-step node drag | ~3 s (estimated: one ~150 ms edge rebuild per step) | 14 ms in total |
| Opening the Instructions tab | rows already built (part of the load) | 4 ms |
| Switching circuits | ~5 s | 38 to 90 ms when kept in the tab, 160 to 460 ms otherwise |
| Analyze, warm / repeated | 1.0 to 1.35 s / same | 0.45 to 0.58 s / under 1 ms |
| Response size | 11.3 MB | 5.8 MB, 280 KB gzipped |

## How to measure

**Server.** Use the Flask test client, so no network or reloader is involved, and `cProfile` for the split:

```python
import sys, time, json, cProfile, pstats
sys.path.insert(0, "webapp"); sys.path.insert(0, ".")
from app import app
src = open("qslicer/examples/shors_algorithm.py", encoding="utf-8").read()
client = app.test_client()
payload = dict(source=src, filename="shors_algorithm.py", language="qiskit-static")
t = time.time(); r = client.post("/api/analyze", json=payload); print(time.time() - t, len(r.get_data()))
profile = cProfile.Profile(); profile.enable()
client.post("/api/analyze", json=dict(payload, profile="baseline", circuit=1))   # a miss
profile.disable(); pstats.Stats(profile).sort_stats("cumulative").print_stats(25)
```

Change something in the request (here `circuit`) to get past the response cache, and run it twice to tell a cold parse from a warm one.

**Browser.** In the page's console, or through the browser tool's JavaScript:

- **Time `QGraph` methods** by wrapping them on the prototype; the graph instance picks up the wrappers:
  ```js
  window.__t = [];
  ['setData', 'fit', '_cull', 'setSlice', '_drawOverviewBase'].forEach(name => {
    const orig = QGraph.prototype[name];
    QGraph.prototype[name] = function () {
      const t = performance.now(); const r = orig.apply(this, arguments);
      __t.push([name, +(performance.now() - t).toFixed(1)]); return r;
    };
  });
  ```
- **Count what is in the DOM:** `document.querySelectorAll('#graph *').length`.
- **Measure forced layout:** after an action, time `document.body.offsetHeight`.
- **Drive it with synthetic events:** `pointerdown` and `pointerup` on a `.node` for a click, `pointermove` on `#graph` for a pan, `change` on `#example-select` or `#circuit-select` to load or switch. Wait for the status line (`#status-main`) to change rather than for a fixed time.
- **Load the stress test:** set `#example-select` to `shors_algorithm` and dispatch `change`.

## Traps

Things that cost time during this work, for the next session to skip:

- **A hidden browser pane does not run `requestAnimationFrame`.** A test that awaits it never finishes, and the table's scroll redraw (which uses it) does not happen. Wait with timers, and trigger a table redraw by dispatching `resize` on `window`. Screenshots of a hidden pane are stale or show the wrong layout.
- **Seeing a canvas when screenshots do not work:** read it with `canvas.toDataURL()` and post it to a tiny local HTTP server that decodes the base64 and saves a PNG, then open the PNG. The graph itself can go the same way through `QGraph.prototype.toPngBlob`. Base64 is too large to pass back through a tool result directly.
- **Synthetic pointer events need a live pointer id.** `setPointerCapture` throws `InvalidPointerId` for an id that is not an active pointer; id 1 (the mouse) works. The overview now jumps before capturing, inside a `try`.
- **A canvas does not stretch with `left` and `right`.** It is a replaced element, so it needs an explicit CSS `width`, and `clientWidth` is 0 while it is hidden: decide visibility before measuring. A hidden overview once produced `NaN` transforms.
- **The Flask dev server reloads on Python edits** and loses its in-memory caches, so slices come back "no longer cached" while someone is editing `analysis.py`. That is not a bug in the page; the page now re-analyzes on its own.
- **Concurrent work distorts timings.** Fetch times tripled while a subagent ran the test suite on the same machine. Measure on a quiet machine, and compare script time rather than wall time when in doubt.
- **`node:test` with `vm` contexts:** arrays made inside the `vm` have the other realm's `Array` prototype, and `assert.deepStrictEqual` counts that as a difference even when the values match. Copy them first (`Array.from(x)`, `[...x]`). This, not a graph bug, was why three graph tests failed.
- **Measure after the layout settles.** The editor's colored layer took its width before the line-number gutter grew from 1 digit to 3 and stayed too wide, so lines wrapped differently from the textarea above it. The same ordering mistake is easy to make anywhere a width is cached.
- **`getBoundingClientRect()` on a huge SVG costs a full layout:** 1.7 s in `fit()` here. Cache sizes and keep them current with a `ResizeObserver`.
- **The narrow layout (below 1,000 px) behaves differently:** the panes stack and heights become automatic. Check virtualized lists there too.

## Tests that guard this

| Test | Guards |
|---|---|
| `tests/js/graph_swatches.test.js` | The culling geometry (`drawWindow`, `contains`, `overlaps`), `prepareEdges` ranks and classical bits, layout and routing helpers |
| `tests/webapp/test_webapp_response.py` | One `DependenceGraph.__init__` per analysis (Python and OpenQASM), linter findings equal to a standalone run, the response cache (same bytes, a token that still slices, nothing outliving its token, byte cap), gzip negotiation |
| `tests/benchmark/test_linters.py` | `LintContext.dependence_graph()`, and that the one-walk QD01 equals the old one-slice-per-writer result on every example |
| `tests/webapp/test_webapp_analysis.py` | Node shape without `gate`, `gates` covering every node name, `_format_param` identical to the old implementation |
| `tests/webapp/test_webapp_examples.py` | The Shor example's size, edges and circuits. The slice sweep slices from every node only up to 400 nodes and samples an even spread beyond, otherwise Shor alone would take minutes |
| `tests/core/test_static_parser.py` | The Shor example's static rebuild matches executed Qiskit instruction for instruction |
| `tests/core/test_viz.py` | The viewer's culling against a brute-force scan, classical-edge bits, slices equal to `qslicer`'s, lint findings on their instructions, run-time values, a few hundred artists at most for Shor at any zoom, the circuit picker, blitting and `savefig`, the `viz` command line |

None of these measure speed. A slowdown would show up only in use, or by repeating the measurements above.

## What is left

- **Cold static parse:** about 2.2 s of a cold Shor analysis is the Python interpreter in `staticqiskitparser.py` rebuilding the circuit (with every sub-circuit). It was outside this work. Profiling `_Interpreter` is the next step; the [chunking proposal](Research/Static-Parsing#proposal-chunking-large-programs) is the larger idea.
- **Payload shape:** 5.8 MB raw is still mostly `nodes` and `edges` as objects. Edges as arrays, or dropping fields that repeat (`line` duplicates `source.line`), would shrink it further but changes what the JavaScript reads.
- **The first switch back after a page load** misses the tab's cache once (see above).
- **The `qasm` route** (`qiskit.qasm3`, API only) still builds two dependence graphs, because its linters read a different parse.
- **If circuits grow another order of magnitude:** the linear scans in `_cull` and the per-node loop in the overview are the first things to replace (a sorted index by x; drawing the overview incrementally).

## References

- Commits on `module-refactor`: `596c3f2` (following `main()`, values only a run decides, the Circuit picker, the Shor example) and `93320e3` (everything on this page).
- Code (viewer): `qslicer/viz/model.py`, `qslicer/viz/visualizer.py`.
- Code: `webapp/static/js/graph.js`, `webapp/static/js/slicer.js`, `webapp/static/css/style.css`, `webapp/analysis.py`, `webapp/app.py`, `qslicer/lint/registry.py`, `qslicer/lint/plugins/dependence_checks.py`.
- `webapp/README.md`: "The graph view", "Large circuits" and "JSON API".
- [Static Parsing](Research/Static-Parsing): how the circuit is rebuilt without running the file.
