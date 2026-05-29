# Live Relational Memory Canvas — Prior-Art v2

**Author:** Leistad Julian (@Oki10com)
**Date:** 2026-05-29
**License:** CC BY 4.0
**Companion doc:** [README.md](./README.md) (prior-art v1, 2026-05-28)

Segunda spec defensiva tras búsqueda web profunda (3 rondas). Complementa el README v1 con el landscape competitivo real y delimita con honestidad qué se reclama y qué no.

---

## Resultado de la búsqueda

**Sí, la COMBINACIÓN es única. NO los ingredientes.** Honestidad total para blindar el reclamo.

---

## Lo que NO es único (prior art de otros, listado explícitamente)

- **Spreading activation + hebbian para agentes:** HeLa-Mem (arXiv 2604.16839), SYNAPSE (arXiv 2601.02744), floop (github nvandessel/floop, MCP + OpenClaw-compatible). *El algoritmo no se reclama.*
- **"Watch memory build live":** agentmemory (rohitg00), 5000+ stars, viewer port 3113, soporta OpenClaw. Competidor más directo en el "ver crecer".
- **Chat + grafo en vivo:** Neo4j create-context-graph, Memgraph GraphChat.
- **Companion con grafo human-in-the-loop:** DEV writeup "Beyond RAG: AI Companion with Deep Memory" (feb-2026, Graphiti + Neo4j + Convex). PERO batch 60–200s, sin drag-drop, sin multifuente, sin pulso.
- **Memoria unificada multi-harness:** Towards Data Science "Unified Agentic Memory Across Harnesses Using Hooks" (Claude Code + Codex + Cursor). AWS multichannel (WhatsApp + Instagram).
- **Direct-manipulation edit de grafos visuales:** arXiv 2512.11674 (técnica HCI genérica).
- **Temporal validity / provenance:** Graphiti, Zep.

---

## Lo que SÍ es único (la combinación, no encontrada junta en ningún producto/paper a 2026-05-29)

1. **Chat con companion con IDENTIDAD cuya companion-view es SU PROPIO grafo relacional creciendo en vivo.** No es debug viewer, no es graph explorer genérico. El grafo es la mente del bot con el que hablás.

2. **Autoría manual drag-and-drop sobre el MISMO canvas donde el agente escribe solo,** distinguiendo edge *human-asserted* vs *system-correlated* (hebbian). Lo existente edita grafos genéricos o construye pipelines, NO memoria de companion.

3. **Convergencia cross-class per-agent visible en vivo:** mensajería (WhatsApp) + coding harness (Claude Code) + chat → misma memoria del agente, mismo canvas, tagged por source. Los demás se quedan en UNA clase (AWS solo mensajería, TDS solo harnesses). Cruzar las dos clases es lo más difícil de refutar. **Este es el diferenciador más fuerte.**

4. **Spreading activation ANIMADO como pulso "pensando" atado a chat con companion productivo en vivo.** El algoritmo es prior art y se renderiza estático en papers / debug-waterfall en agentmemory. El pulso animado en tiempo real atado a conversación = lo nuevo.

5. **Todo sobre substrato con provenance criptográfica per-thought** (Ed25519 hash-chain, agent_id + chain_key + peer_id + source).

---

## Términos reclamados (priority date 2026-05-28)

- *live relational memory canvas*
- *manual memory authoring*
- *cross-class multi-source memory convergence (per-agent)*
- *animated spreading-activation pulse*

---

## Frase núcleo

> **"No inventé los ingredientes. Inventé el plato."**

Sirve para prior-art y para lanzamiento comercial.

---

## Por qué es defensivo

La sección "honest landscape" arriba — listar explícitamente lo que NO se reclama — es lo que blinda el reclamo de la combinación. El cierre invita a refutación pública: si alguien ve algo equivalente publicado antes, decirlo. Prior-art que nadie refuta se fortalece con el tiempo.

---

## Citable form

Leistad, J. (2026). *Live Relational Memory Canvas v2: cross-class multi-source memory convergence with animated spreading-activation pulse, per-agent.* GitHub prior-art record, 2026-05-29. URL: https://github.com/ianflows/live-relational-memory-canvas-2026-05-28

Companion prior-art:
- v1 README (2026-05-28): [README.md](./README.md)
- Relational Self-Protection in LLM Agent Swarms (2026-04-23): https://github.com/ianflows/relational-self-protection-2026-04-23

---

## Scope

Registro de prior-art defensivo, no paper peer-reviewed, no release de código. Establece que a 2026-05-29 Leistad Julian publicó la combinación arriba descrita y propuso los términos listados. Working implementation in progress (dashboard live con D3 force layout, SSE streaming, drag-drop authoring, chat persistence, multi-channel ingestion via OpenClaw fleet).
