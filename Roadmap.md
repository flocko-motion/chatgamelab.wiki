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
  subgraph E197["<a href='https://github.com/flocko-motion/chatgamelab/issues/197' style='text-decoration:none;color:inherit'><b>#197</b></a> Login — 1/1"]
    I200["<a href='https://github.com/flocko-motion/chatgamelab/issues/200' style='text-decoration:none;color:inherit'><b>#200</b></a> Login Alert<br/><small>👤 flocko-motion<br/>🏷 bug</small>"]:::done
  end
  subgraph E341["<a href='https://github.com/flocko-motion/chatgamelab/issues/341' style='text-decoration:none;color:inherit'><b>#341</b></a> v2: run the platform on schemaf, starting with identity providers in schemaf — 5/9"]
    I345["<a href='https://github.com/flocko-motion/chatgamelab/issues/345' style='text-decoration:none;color:inherit'><b>#345</b></a> schemaf port 6a: layout"]:::done
    I346["<a href='https://github.com/flocko-motion/chatgamelab/issues/346' style='text-decoration:none;color:inherit'><b>#346</b></a> schemaf port 6b: database"]:::done
    I347["<a href='https://github.com/flocko-motion/chatgamelab/issues/347' style='text-decoration:none;color:inherit'><b>#347</b></a> schemaf port 6c: auth"]:::done
    I342["<a href='https://github.com/flocko-motion/chatgamelab/issues/342' style='text-decoration:none;color:inherit'><b>#342</b></a> Native session cookie replaces the play cookie"]:::done
    I348["<a href='https://github.com/flocko-motion/chatgamelab/issues/348' style='text-decoration:none;color:inherit'><b>#348</b></a> schemaf port 6d: endpoints"]:::done
    I349["<a href='https://github.com/flocko-motion/chatgamelab/issues/349' style='text-decoration:none;color:inherit'><b>#349</b></a> schemaf port 6e: web app"]:::ready
    I350["<a href='https://github.com/flocko-motion/chatgamelab/issues/350' style='text-decoration:none;color:inherit'><b>#350</b></a> schemaf port 6f: tests"]:::blocked
    I351["<a href='https://github.com/flocko-motion/chatgamelab/issues/351' style='text-decoration:none;color:inherit'><b>#351</b></a> schemaf port 6g: deployment"]:::blocked
    I343["<a href='https://github.com/flocko-motion/chatgamelab/issues/343' style='text-decoration:none;color:inherit'><b>#343</b></a> Migration tool: move a v1 database into v2"]:::blocked
    I345 ~~~ I348
    I346 ~~~ I349
    I347 ~~~ I349
    I342 ~~~ I349
    I348 ~~~ I349
  end
  subgraph E397["<a href='https://github.com/flocko-motion/chatgamelab/issues/397' style='text-decoration:none;color:inherit'><b>#397</b></a> Epic: Adventure on real blocks — 0/7"]
    I398["<a href='https://github.com/flocko-motion/chatgamelab/issues/398' style='text-decoration:none;color:inherit'><b>#398</b></a> Adventure A: a ToolCall block for rephrase"]:::ready
    I399["<a href='https://github.com/flocko-motion/chatgamelab/issues/399' style='text-decoration:none;color:inherit'><b>#399</b></a> Adventure B: a threaded conversation on the story model"]:::ready
    I400["<a href='https://github.com/flocko-motion/chatgamelab/issues/400' style='text-decoration:none;color:inherit'><b>#400</b></a> Adventure C: Outline's structured result"]:::blocked
    I401["<a href='https://github.com/flocko-motion/chatgamelab/issues/401' style='text-decoration:none;color:inherit'><b>#401</b></a> Adventure D: Adventure's prompts"]:::ready
    I402["<a href='https://github.com/flocko-motion/chatgamelab/issues/402' style='text-decoration:none;color:inherit'><b>#402</b></a> Adventure E: wiring the spec in, the world opens"]:::blocked
    I403["<a href='https://github.com/flocko-motion/chatgamelab/issues/403' style='text-decoration:none;color:inherit'><b>#403</b></a> Adventure F: narration"]:::ready
    I404["<a href='https://github.com/flocko-motion/chatgamelab/issues/404' style='text-decoration:none;color:inherit'><b>#404</b></a> Adventure G: voice input"]:::blocked
  end
  subgraph E406["<a href='https://github.com/flocko-motion/chatgamelab/issues/406' style='text-decoration:none;color:inherit'><b>#406</b></a> Epic: guardrails for agent-written code — 0/5"]
    I344["<a href='https://github.com/flocko-motion/chatgamelab/issues/344' style='text-decoration:none;color:inherit'><b>#344</b></a> Secure core: one place that decides what a caller may see and change"]:::blocked
    I405["<a href='https://github.com/flocko-motion/chatgamelab/issues/405' style='text-decoration:none;color:inherit'><b>#405</b></a> Conformance tests: a protected suite the code follows, ratcheted in CI"]:::blocked
    I394["<a href='https://github.com/flocko-motion/chatgamelab/issues/394' style='text-decoration:none;color:inherit'><b>#394</b></a> Agent guidance in docs/rules and docs/workflows; retire .windsurf"]:::ready
    I392["<a href='https://github.com/flocko-motion/chatgamelab/issues/392' style='text-decoration:none;color:inherit'><b>#392</b></a> Review helper: check a branch against the repo's judgement rules, one rule at a time"]:::blocked
    I393["<a href='https://github.com/flocko-motion/chatgamelab/issues/393' style='text-decoration:none;color:inherit'><b>#393</b></a> Lists in the web app: headless list objects from the API layer, tables on top"]:::blocked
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
  click I200 href "https://github.com/flocko-motion/chatgamelab/issues/200" _blank
  click I345 href "https://github.com/flocko-motion/chatgamelab/issues/345" _blank
  click I346 href "https://github.com/flocko-motion/chatgamelab/issues/346" _blank
  click I347 href "https://github.com/flocko-motion/chatgamelab/issues/347" _blank
  click I342 href "https://github.com/flocko-motion/chatgamelab/issues/342" _blank
  click I348 href "https://github.com/flocko-motion/chatgamelab/issues/348" _blank
  click I349 href "https://github.com/flocko-motion/chatgamelab/issues/349" _blank
  click I350 href "https://github.com/flocko-motion/chatgamelab/issues/350" _blank
  click I351 href "https://github.com/flocko-motion/chatgamelab/issues/351" _blank
  click I343 href "https://github.com/flocko-motion/chatgamelab/issues/343" _blank
  click I398 href "https://github.com/flocko-motion/chatgamelab/issues/398" _blank
  click I399 href "https://github.com/flocko-motion/chatgamelab/issues/399" _blank
  click I400 href "https://github.com/flocko-motion/chatgamelab/issues/400" _blank
  click I401 href "https://github.com/flocko-motion/chatgamelab/issues/401" _blank
  click I402 href "https://github.com/flocko-motion/chatgamelab/issues/402" _blank
  click I403 href "https://github.com/flocko-motion/chatgamelab/issues/403" _blank
  click I404 href "https://github.com/flocko-motion/chatgamelab/issues/404" _blank
  click I344 href "https://github.com/flocko-motion/chatgamelab/issues/344" _blank
  click I405 href "https://github.com/flocko-motion/chatgamelab/issues/405" _blank
  click I394 href "https://github.com/flocko-motion/chatgamelab/issues/394" _blank
  click I392 href "https://github.com/flocko-motion/chatgamelab/issues/392" _blank
  click I393 href "https://github.com/flocko-motion/chatgamelab/issues/393" _blank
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
| ⬜ grey | **done**: closed; done issues sit in a row at the top of their epic, in the order they closed |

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

