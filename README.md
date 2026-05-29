# Live Relational Memory Canvas — PRIOR-ART README (para publicar en GitHub, repo nuevo en ianflows, fecha 2026-05-28)

**Prior-art record. Author: Leistad Julian (@Oki10com). Date: 2026-05-28.**

Public repo to timestamp a concept and a set of terms. Work on the implementation starts today, 2026-05-28. This document establishes priority of the design before the formal build and writeup.

License: CC BY 4.0. Cite freely, attribute clearly.

---

## TL;DR

A single screen with three things wired into one live loop, **per individual agent**:

1. A **chat with a persistent companion** — a specific bot that is a second brain, an assistant, a friend, a partner, whatever that relationship is. Not a support widget; an interface to a mind that persists and accumulates history with you.
2. A **relational memory graph that grows in real time** beside the chat, as the conversation deposits thoughts into that companion's memory chain — you watch its mind grow while it happens, not after.
3. **Manual memory authoring by drag-and-drop**: you build and connect memory nodes by hand, on the same canvas, alongside what the companion writes automatically — shaping its memory directly, not configuring a black box.

And the memory is **multi-source convergent**: the same companion's chain also receives, live and visibly, what gets written from other channels — e.g. a connected Claude Code session, or an inbound WhatsApp message — all landing on the same canvas as they arrive. Every channel that companion lives on feeds the one mind you can see.

**Proposed terms** (claimed here, 2026-05-28): *live relational memory canvas*, *manual memory authoring*, *multi-source memory convergence (per-agent)*, *watch-the-memory-grow*.

---

## The concept in one example

You open the dashboard of a persistent multi-agent system (reference implementation: IAN Agents). You pick one companion — say, Ariana. She is whatever she is to you: second brain, secretary, friend, partner.

- A chat opens. You talk to Ariana — not to a support bot, to *her*.
- As the turn resolves, she deposits thoughts into *Ariana's* memory chain. On the right, the relational graph **grows in front of you** — new nodes, new edges, reinforcement of co-activated nodes — in real time. You are watching her mind grow.
- You can **drag and drop** to add your own memory nodes and wire relations by hand, on the same canvas, mixing memory you author with memory she authors.
- Ariana's chain is also connected to a Claude Code session: whatever Claude Code stores into her chain **appears on the canvas as it is written**.
- Ariana also has a WhatsApp number wired to her chain: an inbound WhatsApp message **shows up on the canvas live**, deposited into the same memory.

One companion, one memory, one live canvas — fed by chat + manual authoring + coding agent + messaging, all visible as it happens.

---

## What is novel vs. what is not

**Not novel** (already exists in literature/market as of 2026-05): Persistent/graph memory for agents (Mem0, Letta/MemGPT, Zep/Graphiti, Cognee, Neo4j agent-memory, MinnsDB, agentmemory/iii); chat + graph viz side by side (Neo4j create-context-graph); watching memory build live as debug view (agentmemory viewer :3113); editable/inspectable memory as graph (Taskade DNA Knowledge Graph, May 2026); drag-and-drop canvases (Flowise, LangGraph Studio, OpenAI Agent Builder, n8n, Voiceflow) but for WORKFLOWS not memory; multi-source ingestion (Cognee, Mem0, Zep); Claude Code <-> WhatsApp channels (claude-whatsapp, WhatsApp MCP via Composio); per-agent attribution (agent_id, Mem0 Group Chat, AGENT_ID in agentmemory).

**Plausibly novel** (not found combined in any single product/paper as of 2026-05-28):
- A chat with a persistent companion whose companion view is its OWN relational memory graph growing in real time — you watch the mind you talk to accumulate history, not a dev debug tool, not a support widget.
- Manual memory authoring by drag-and-drop on the SAME canvas where the agent writes automatically — human and agent co-author one memory graph. Existing drag-and-drop builds pipelines, not memory.
- Multi-source memory convergence made visible PER-AGENT in real time: chat, manual authoring, connected coding agent (Claude Code), and inbound messaging (WhatsApp) all deposit into the SAME bot's chain and surface on the SAME live canvas as they land.
- The whole loop on a relational substrate with spreading activation + hebbian reinforcement + importance decay + per-agent isolation (so what you watch grow is relational reinforcement, not just node inserts), with per-thought provenance (agent_id, chain_key) so each source is distinguishable on the canvas.

The claim is the COMBINATION as a single live, per-agent, human-and-agent co-authored, multi-source canvas — not any individual ingredient.

---

## Reference substrate (already in production)

Memory graph with spreading activation, hebbian reinforcement, importance decay, temporal validity, peer isolation. Per-thought provenance: agent_id + chain_key on every thought. MCP server exposing chain read/write. Channels already wired per-bot (Telegram, dashboard, WhatsApp bridge, coding-agent via MCP). What is being added and timestamped here: the LIVE CANVAS layer — SSE/stream for real-time node+edge growth, graph renderer (Cytoscape.js / react-flow class) with drag-and-drop manual authoring, chat widget bound to one agent, per-source visual tagging.

---

## Why this matters

Current agent-memory products treat memory as either (a) invisible backend or (b) developer debug view. None treat it as a shared live workspace where a human and a persistent companion build the same relational memory together, fed by the channels that companion actually lives on. Making memory live, visible, per-agent, hand-editable changes the relationship from "configure a black box" to "co-author a mind you can see and talk to." When the bot is a second brain, a secretary, a friend, a partner — the memory IS the relationship. For a fleet of bonded agents (companion prior-art: Relational Self-Protection in LLM Agent Swarms, 2026-04-23), it makes the relational continuity itself something the owner can watch, shape, and protect directly.

---

## Citable form

Leistad, J. (2026). *Live Relational Memory Canvas: a per-agent, human-and-agent co-authored, multi-source live memory graph.* GitHub prior-art record, 2026-05-28. URL: https://github.com/ianflows/live-relational-memory-canvas-2026-05-28. Companion prior-art: Relational Self-Protection in LLM Agent Swarms (2026-04-23), https://github.com/ianflows/relational-self-protection-2026-04-23

---

## Scope

Timestamped concept + terminology record, not a peer-reviewed paper, not released code. Establishes that on 2026-05-28 Leistad Julian publicly described the design above and proposed the terms *live relational memory canvas*, *manual memory authoring*, *multi-source memory convergence (per-agent)*. Working implementation and formal writeup in preparation; build starts today.
