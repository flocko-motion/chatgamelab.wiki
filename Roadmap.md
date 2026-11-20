<!-- GENERATED: do not edit. Written by .github/workflows/roadmap.yml from the issues; any edit here is overwritten. -->

> [!WARNING]
> **Generated automatically — do not edit this page.** It is rebuilt from the issues after every change, and edits here are overwritten.
> To change the roadmap, change the issues: their epic, priority label (`P1`–`P3`) and *blocked by* relations.

# Roadmap

## Next up

- [#349](https://github.com/flocko-motion/chatgamelab/issues/349) schemaf port 6e: web app
- [#398](https://github.com/flocko-motion/chatgamelab/issues/398) Adventure A: a ToolCall block for rephrase
- [#399](https://github.com/flocko-motion/chatgamelab/issues/399) Adventure B: a threaded conversation on the story model
- [#401](https://github.com/flocko-motion/chatgamelab/issues/401) Adventure D: Adventure's prompts
- [#403](https://github.com/flocko-motion/chatgamelab/issues/403) Adventure F: narration

## Phases

- `▓▓▓▓▓▓▓▓▓▓  1/1 ` **[#197 Login](https://github.com/flocko-motion/chatgamelab/issues/197)**
- `▓▓▓▓▓▓░░░░  5/9 ` **[#341 v2: run the platform on schemaf, starting with identity providers in schemaf](https://github.com/flocko-motion/chatgamelab/issues/341)**
- `░░░░░░░░░░  0/7 ` **[#397 Epic: Adventure on real blocks](https://github.com/flocko-motion/chatgamelab/issues/397)**
- `░░░░░░░░░░  0/5 ` **[#406 Epic: guardrails for agent-written code](https://github.com/flocko-motion/chatgamelab/issues/406)**

## Order

Top to bottom: what comes first. No scale, only order.

```mermaid
flowchart TB
  subgraph E197["#197 Login — 1/1"]
    D197["✓ #200 Login Alert"]:::done
  end
  subgraph E341["#341 v2: run the platform on schemaf, starting with identity providers in schemaf — 5/9"]
    D341["✓ #345 schemaf port 6a: layout<br/>✓ #346 schemaf port 6b: database<br/>✓ #347 schemaf port 6c: auth<br/>✓ #342 Native session cookie replaces the play cookie<br/>✓ #348 schemaf port 6d: endpoints"]:::done
    I349["<b>#349</b> schemaf port 6e: web app"]:::ready
    I350["<b>#350</b> schemaf port 6f: tests"]:::blocked
    I351["<b>#351</b> schemaf port 6g: deployment"]:::blocked
    I343["<b>#343</b> Migration tool: move a v1 database into v2"]:::blocked
    D341 ~~~ I349
  end
  subgraph E397["#397 Epic: Adventure on real blocks — 0/7"]
    I398["<b>#398</b> Adventure A: a ToolCall block for rephrase"]:::ready
    I399["<b>#399</b> Adventure B: a threaded conversation on the story model"]:::ready
    I400["<b>#400</b> Adventure C: Outline's structured result"]:::blocked
    I401["<b>#401</b> Adventure D: Adventure's prompts"]:::ready
    I402["<b>#402</b> Adventure E: wiring the spec in, the world opens"]:::blocked
    I403["<b>#403</b> Adventure F: narration"]:::ready
    I404["<b>#404</b> Adventure G: voice input"]:::blocked
  end
  subgraph E406["#406 Epic: guardrails for agent-written code — 0/5"]
    I344["<b>#344</b> Secure core: one place that decides what a caller may see and change"]:::blocked
    I405["<b>#405</b> Conformance tests: a protected suite the code follows, ratcheted in CI"]:::blocked
    I394["<b>#394</b> Agent guidance in docs/rules and docs/workflows; retire .windsurf"]:::ready
    I392["<b>#392</b> Review helper: check a branch against the repo's judgement rules, one rule at a time"]:::blocked
    I393["<b>#393</b> Lists in the web app: headless list objects from the API layer, tables on top"]:::blocked
  end
  I349 --> I350
  I350 --> I351
  I351 --> I343
  I399 --> I400
  I398 --> I402
  I400 --> I402
  I401 --> I402
  I398 --> I404
  I350 --> I344
  I350 --> I405
  I394 --> I392
  I349 --> I393
  classDef done fill:#e6e6e6,color:#8a8a8a,stroke:#c8c8c8
  classDef ready fill:#d8f5d8,color:#1f3d1f,stroke:#4caf50
  classDef blocked fill:#fbe3e3,color:#5c2a2a,stroke:#d98c8c
```

### How to read it

- **Top to bottom is the order:** what has to happen first is higher up. There is no time scale; nothing is said about how long a step takes.
- **An arrow** runs from an issue to one that waits for it (*blocked by* on GitHub). An issue starts only once everything pointing at it is done. Done issues leave the graph but keep their chain: if A blocks B, B is done and B blocks C, the arrow runs from A to C.
- **A box** groups the issues of one epic; its title shows how many are done.
- **Each card** shows the issue's number and title, then who is assigned (👤) and its labels (🏷).

| Colour | Means |
|---|---|
| 🟩 green | **ready**: open, and nothing it waits for is still open; can be started now |
| 🟥 pale red | **blocked**: open, but waiting for at least one open issue |
| ⬜ grey | **done**: closed; the done issues of an epic share one card at its top |

## Order as a list

1. [#349](https://github.com/flocko-motion/chatgamelab/issues/349) schemaf port 6e: web app
2. [#350](https://github.com/flocko-motion/chatgamelab/issues/350) schemaf port 6f: tests — after #349
3. [#351](https://github.com/flocko-motion/chatgamelab/issues/351) schemaf port 6g: deployment — after #350
4. [#343](https://github.com/flocko-motion/chatgamelab/issues/343) Migration tool: move a v1 database into v2 — after #351
5. [#398](https://github.com/flocko-motion/chatgamelab/issues/398) Adventure A: a ToolCall block for rephrase
6. [#399](https://github.com/flocko-motion/chatgamelab/issues/399) Adventure B: a threaded conversation on the story model
7. [#400](https://github.com/flocko-motion/chatgamelab/issues/400) Adventure C: Outline's structured result — after #399
8. [#401](https://github.com/flocko-motion/chatgamelab/issues/401) Adventure D: Adventure's prompts
9. [#402](https://github.com/flocko-motion/chatgamelab/issues/402) Adventure E: wiring the spec in, the world opens — after #398, #400, #401
10. [#403](https://github.com/flocko-motion/chatgamelab/issues/403) Adventure F: narration
11. [#404](https://github.com/flocko-motion/chatgamelab/issues/404) Adventure G: voice input — after #398
12. [#344](https://github.com/flocko-motion/chatgamelab/issues/344) Secure core: one place that decides what a caller may see and change — after #350
13. [#393](https://github.com/flocko-motion/chatgamelab/issues/393) Lists in the web app: headless list objects from the API layer, tables on top — after #349
14. [#394](https://github.com/flocko-motion/chatgamelab/issues/394) Agent guidance in docs/rules and docs/workflows; retire .windsurf
15. [#392](https://github.com/flocko-motion/chatgamelab/issues/392) Review helper: check a branch against the repo's judgement rules, one rule at a time — after #394
16. [#405](https://github.com/flocko-motion/chatgamelab/issues/405) Conformance tests: a protected suite the code follows, ratcheted in CI — after #350

