# Project Context — Staff SDE Mastery Course

This file captures full project context for continuity across sessions and machines.

## User Profile

- **Background**: Electrical and Electronics Engineering
- **Programming**: C, C++, Python, Rust
- **Current role**: Senior Staff Software Development Engineer
- **Goal**: Become extremely proficient SDE over 3 months
- **Key gap**: Algorithm pattern recognition under interview pressure, plus systems design, SWE practices, and staff-level skills

## Learning Style

- Prefers **EE analogies** to explain software concepts
- Learns via **name → picture → movie → skeleton** + learn-by-doing
- **Visual + precise feedback**; text coach preferred over speech synthesis
- Method of Loci (memory palace) for memorization
- Pattern recognition training first, coding second
- Hands-free voice sessions preferred for daily commute (30-45 min)

## What Has Been Built

### 1. Python CLI Tool (stdlib only, Python 3.12+)

| Module | Role |
| --- | --- |
| `main.py` | CLI entry (catalog, quiz, drill, train, patterns, report, …) |
| `curriculum.py` | Undergrad-shaped tracks / modules / lessons |
| `patterns.py` | **21** algorithm patterns + `DECISION_TREE` + 9 `ENGINEERING_PATTERNS` |
| `trainer.py` | **30** classification scenarios |
| `generator.py` / `drill.py` | Procedural problems + grading |
| `tutor.py` / `quiz.py` / `progress.py` | Offline tutor, quizzes, SRS (`results/progress.json`) |
| `problems.py` / `runner.py` / `analyzer.py` | Fixed **26**-problem bank + gap reports |
| `scripts/serve_course.py` | Local static server for `html/` |
| `scripts/vendor_pyodide.py` | Offline Pyodide under `html/vendor/pyodide/` |
| `scripts/scan_course.py` | Link / count / movie completeness scan |

### 2. Markdown Study Guides (`guides/`)

10 files: mental models, systems design, SWE, CS fundamentals, staff level, 3-month plan, daily overview, months 1–3.

### 3. HTML Course (`html/`)

**~30 pages** in the offline catalog (see `offline-manifest.json`), including:

| Area | Pages |
| --- | --- |
| Home | `index.html`, `catalog.html`, `progress.html` |
| Practice | `algo_memory.html`, `practice.html`, `decision_tree.html` |
| Algorithms | `patterns.html` (21), `sorting.html`, `deep_dives.html`, `provability.html` |
| Foundation | `mental_models.html`, `memory_palace.html`, `discrete_math.html` |
| Theory | `theory.html`, `compilers.html` |
| Systems | `architecture.html`, `cs_fundamentals.html`, `systems_design.html`, `security.html` |
| Professional | `software_engineering.html`, `engineering_patterns.html`, `staff_level.html`, `readings.html` |
| Plan | `three_month_plan.html`, `daily_*.html` |

#### Shared JS / CSS

- `css/style.css` — design system
- `js/nav.js` — sidebar (includes Engineering Patterns + Patterns (21))
- `js/animations.js` — `AlgoAnimation` + SVG helpers
- `js/course.js` — quizzes, SRS flashcards, browser progress
- `js/practice-arena.js` + `js/arena-coach.js` — in-browser Python (Pyodide), micro-drills, text coach, deliberate mode, skeleton ghost, diff feedback, model-vs-yours
- `js/algo-memory-data.js` + `js/algo-memory.js` + `js/algo-memory-movies.js` — full 21-pattern memory lab with movies
- `js/offline-pack.js` + `sw.js` — flight-mode caching

## Key Design Decisions

1. Pattern recognition separated from coding (`--train` vs `--drill` / Practice Arena)
2. Local HTTP server required for Pyodide (not `file://`)
3. Browser progress (`localStorage`) separate from CLI (`results/progress.json`)
4. EE analogies throughout; etymology callouts on many pages
5. No pip/npm runtime deps for the course itself
6. Practice Arena: text coach (no speech); optional tiny Web Audio blips
7. Implementation Games: burn idiomatic bases into LTM before Arena adaptation
8. Coached session: escalate coaching (question → hint → lesson → repair); any aid used disqualifies a clean solve

## Daily Recommended Loop

1. Algorithm Memory Lab (SRS + catalog movie + skeleton)
2. Implementation Games (idiomatic type / scramble / cloze / bug hunt → mastery 5/5)
3. Practice Arena — coached session (plan gate → code → Run → gap diagnosis → escalating coaching → clean-solve bar → report)
3. One catalog track lesson
4. Optional CLI: `--train`, `--drill`, `--quiz`

## Cross-machine / Flight

Copy entire repo including `html/vendor/pyodide/`. Run `serve_course.py`, then **Prepare for flight** once per browser profile before offline use.

## Scan / health check

```bash
python scripts/scan_course.py
```

Checks nav/catalog/manifest links, outdated pattern/scenario counts in docs, curriculum HTML paths, and memory-movie coverage for all pattern IDs.

---

## Progress Summary (as of 2026-12-14)

All core algorithm patterns and supporting structures from the original 21-pattern course have been covered at the **concept + invariant + SCADA-mapping + counterexample/proof** level through voice deep-dives. The original gap list is closed. Course direction has shifted from rote template memorization to high-leverage mental models anchored in edge/cloud SCADA realities, real-time constraints, and AI-assisted coding verification.

### Completed Modules (Voice Deep-Dive 2026-12-13 + prior)

- Union-Find / Disjoint Set (incl. un-merge catch, rebuild patterns, union-by-rank)
- Greedy vs DP-plus-prune (matroid axioms, dominance pruning, branch-and-bound)
- State-space pruning (hard vs soft invariants)
- Complexity axes (T-S-C-D-P mnemonic)
- Out-of-order telemetry (sequence + from/to state)
- Backpressure & flow control (DNP3, OPC UA, IEC 61850, IT protocols)
- Divide and Conquer + Master Theorem
- Shortest path (Dijkstra, Bellman-Ford, A*)
- Topological sort (Kahn’s)
- Minimum spanning tree (Kruskal + cut property)
- Binary search, sliding window, FIR/IIR, monotonic stack
- Prefix sums, segment trees, Fenwick trees
- Trie (prefix tree)
- Graph representation (adj list vs matrix)
- String matching (KMP / LPS)
- Backtracking
- Bit manipulation (status words)
- Concurrency primitives (mutex, priority inheritance vs ceiling)
- BFS vs DFS (shape vs question, three-color cycle detection)

### Design Preferences Locked In
- Opportunistic rebuild on spare cycle budget + staleness alarms
- Separate low-priority process for heavy work (double-buffer handoff)
- Critical path stays deterministic; everything else degrades gracefully
- Hands-free voice for commute sessions

## Forward Plan (Next Sessions)

1. **Pattern Recognition Drills** — Rapidly map real SCADA problems to the mental models above (spot the pattern, state the invariant, name the failure mode).
2. **AI Verification Drills** — Review AI-generated code for complexity traps, missing invariants, race conditions, and resource blow-ups on edge hardware.
3. **Systems Design & Staff-Level Trade-offs** — Architecture patterns, eventual consistency, observability, and technical leadership communication applied to Megapack / SCADA deployments.
4. **Targeted Deep-Dives** — Any specific pattern the user wants to pressure-test with a concrete feeder, island, or telemetry scenario.
5. **Course Content Updates** — Incrementally align HTML guides and CLI scenarios with the SCADA-anchored mental models (starting with high-leverage lenses).

## Session Log — 2026-12-13 (Voice Deep-Dive)

Voice-based session covering algorithm mental models mapped to edge/cloud SCADA realities. Focus shifted from rote pattern memorization to invariants, trade-offs, and real-time constraints.

### Topics Covered & Key Insights

- **Union-Find / Disjoint Set**: No native split operation (un-merge catch). Rebuild from closed breakers (opportunistic on spare cycle time + staleness alarm, or separate low-priority process with double-buffer handoff). Union-by-rank + path compression for near-constant time. Versioned breaker list for topology changes.
- **Greedy vs DP-plus-prune**: Matroid axioms (hereditary + exchange) for proving greedy safety. Dominance pruning in DP tables. Branch-and-bound for sparse unique state. Hard vs soft invariants as state-space bouncer.
- **Complexity Axes**: T-S-C-D-P mnemonic (Time, Space, Correctness, Determinism, Parallelizability). Domain axes (jitter, energy) collapse pure CS axes into hard requirements.
- **Out-of-order Telemetry**: Sequence number + from-state/to-state on transition events. State messages overwrite freely. Idempotent handlers.
- **Backpressure**: DNP3 has none (drop-oldest + IIN flag). OPC UA client-server strongest (PublishRequests). IEC 61850 MMS partial. IT: RSocket true demand-based, HTTP/2 windowing, Kafka dumb log.
- **Divide and Conquer**: Recurrence + Master Theorem. Split must respect physical boundaries. Overlap test distinguishes from DP. Incremental computation (delta-caching) vs DP (intra-solve reuse).
- **Shortest Path**: Dijkstra (priority queue by cumulative cost, settle-once). Bellman-Ford for negative weights + cycle detection. A* with admissible heuristic (never overestimates).
- **Topological Sort**: Kahn's algorithm (indegree zero queue, FIFO). Built-in cycle detection.
- **Minimum Spanning Tree**: Kruskal (sort edges + Union-Find cycle filter) or Prim. Cut property.
- **Binary Search**: Sorted precondition. Historian threshold searches.
- **Sliding Window / Filters**: Count vs time windows. FIR (finite buffer, linear phase) vs IIR (recursive, smaller memory, stability risk). Monotonic stack for peak detection.
- **Prefix Sums**: Range queries in O(1). Inverse for subarray sum = K via hash map. Segment trees (arbitrary ranges + updates) vs Fenwick/BIT (prefix only, n+1 memory).
- **Trie**: Shared prefixes for point-name / alarm lookup.
- **Graph Representation**: Adjacency list (sparse, power networks) vs matrix (dense or O(1) edge queries).
- **String Matching**: KMP with LPS/failure table (stream-based exact match, no full restarts). Better for long unframed streams than framed protocol headers.
- **Backtracking**: Depth-first search with constraint pruning and explicit undo on retreat. Switching sequence generation.
- **Bit Manipulation**: Status words, masks, shifts for IED flags. Shift-right + AND 1 for single-bit extraction.
- **Concurrency**: Mutex / semaphore. Priority inheritance (reactive boost to highest waiter) vs priority ceiling (proactive fixed boost). Priority inversion risk on Linux RT.
- **BFS vs DFS**: Shape drives cost (bushy/wide → BFS memory, skinny/deep → DFS). Question drives eligibility (shortest path → BFS always). Three-color (white/gray/black) cycle detection falls out free in DFS.

### Design Preferences Confirmed
- Opportunistic rebuild on spare cycle budget over fixed-interval.
- Separate low-priority process for heavy work.
- Alarms on staleness and integrity-poll frequency.
- Hands-free voice sessions preferred for commute.

### Course Direction Shift
Emphasize mental models, SCADA-anchored invariants, real-time decomposition (critical path deterministic, everything else degrades gracefully), and AI-verification drills over rote 21-pattern memorization. Patterns grouped into high-leverage lenses (dynamic connectivity, priority/stream ordering, search boundaries & pruning, greedy proofs vs DP, AI code review).
