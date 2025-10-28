
# 🎴 Salem Trails: Game Bible

**Version:** 1.0  
**Author:** Katie Flynn (FlyKatie7)  
**Collaborator:** Peg (AI Narrative Systems Partner)  
**Project:** *Salem’s Trails: Missionaries, Mysteries, and Mayhem*  
**Repository Folder:** `/salems-trails/docs/`  

---

### 📘 Overview
This Game Bible unifies the conceptual world, data architecture, and gameplay systems of *Salem’s Trails* — a historical-narrative game rooted in the evolving story of Salem, Oregon.

Each subsystem (Entities, Relations, Chains, Events, and Grid View) contributes to the broader *Entanglement Codex*, forming a data-driven simulation of Salem’s cultural and temporal connectivity.

---

### 🧭 Table of Contents
1. [Chains Scoring Subsystem (Finalized)](#1-chains-scoring-subsystem-finalized)  
2. [In-Progress Systems](#2-in-progress-systems)  
   - [Event Scoring Subsystem](#event-scoring-subsystem-conceptual)  
   - [Salem Grid View System](#salem-grid-view-system-partial)  
   - [Game Phase Blueprint](#game-phase-blueprint)  
3. [Integration Summary](#3-integration-summary)  
4. [Next Steps](#4-next-steps)  

---
# Salem Trails: Game Bible

This Game Bible unifies the gameplay, data systems, and development
phases of *Salem's Trails: Missionaries, Mysteries, and Mayhem.*

------------------------------------------------------------------------

## 1) Chains Scoring Subsystem (Finalized)

A **Chain** is a sequential or thematic run of connected entities,
functioning like card-game hands (straights, flushes, pairs). Players
score points for identifying continuity across time, type, or influence.

**Core Tables:** - `chain_types` --- defines scoring archetypes
(chronological, type, influence, etc.) - `chains` --- metadata for each
chain, including temporal bounds - `chain_links` --- ordered sequence of
entity connections within a chain

**Formula:**

    Chain Score = BasePoints + (LinkCount × 2) + (DistinctTypes × 3) + (CrossEraBonus ? 5 : 0) - (Gaps × 2)

**Integration:** Chains connect to existing relations through
`relation_id`, with triggers populating entity/date data automatically.
The `compute_chain_score()` SQL function calculates scores dynamically
for gameplay and leaderboards.

------------------------------------------------------------------------

## 2) In-Progress Systems

### Event Scoring Subsystem (Conceptual)

Events represent discrete historical or cultural moments that can
generate or modify relationships and chains.

**Scoring Factors:** - **Significance** --- Historical or local impact
(+10 major, +5 minor) - **Participation** --- Number of linked entities
(+1 each) - **Ripple Depth** --- Number of subsequent relations
triggered (+2 per layer) - **Temporal Rarity** --- Events far from main
timeline (+3)

### Salem Grid View System (Partial)

Merges street-level data for mapping early Salem grids using
`gridcord_details` and `address_details`.\
Displays cross-street context and connects map coordinates with entity
locations and trails.

**Example View:**

``` sql
CREATE OR REPLACE VIEW v_grid_cross_streets AS
SELECT g.grid_label,
       n.name AS north_street,
       s.name AS south_street,
       e.name AS east_street,
       w.name AS west_street
FROM gridcord_details g
LEFT JOIN address_details n ON g.north_street_id = n.street_id
LEFT JOIN address_details s ON g.south_street_id = s.street_id
LEFT JOIN address_details e ON g.east_street_id  = e.street_id
LEFT JOIN address_details w ON g.west_street_id  = w.street_id;
```

### Game Phase Blueprint

  -----------------------------------------------------------------------
  Phase                     Name                Focus
  ------------------------- ------------------- -------------------------
  **1**                     Backend Foundations PostgreSQL schema,
                                                triggers, normalization

  **2**                     RAG Pipeline        Extraction (HTML/PDF →
                            Integration         JSON → Pinecone →
                                                Postgres)

  **3**                     Unified Scoring &   Chains + Relationships +
                            Events              Events

  **4**                     Visual Layer        Grid maps, dynamic chips

  **5**                     Live Gameplay Loop  Player interaction and
                                                AI-driven trivia rewards
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 3) Integration Summary

  System                 Role                    Status
  ---------------------- ----------------------- ----------------
  Entities / Relations   Core data backbone      ✅ Active
  Chains Subsystem       Sequential scoring      ✅ Finalized
  Event Scoring          Historical weighting    ⚙️ In progress
  Grid View              Spatial visualization   ⚙️ Partial
  Entanglement Codex     Conceptual framework    ✅ Canonized
  RAG Extractor          External data intake    ⚙️ Active Dev

------------------------------------------------------------------------

## 4) Next Steps

1.  Add `events` table with scoring triggers.\
2.  Create unified `v_player_scores` view.\
3.  Integrate Gridcord system into map UI.\
4.  Export full Salem Trails Game Bible (Markdown or PDF).

------------------------------------------------------------------------

This document represents the living design system of *Salem's Trails*,
merging narrative history, data-driven mechanics, and player-driven
discovery.
