# Kazaar Global Search — UI Specification

## Context

Kazaar is a B2B SaaS platform for the print & PLV (Point-of-Sale) advertising industry. It connects **Advertisers** (brands ordering print materials), **Brokers** (account managers at Kazaar), and **Suppliers** (printers/manufacturers).

The platform is building a **Global Search** feature in two phases:
- **V1**: Keyword search with structured filters (search & find)
- **V2**: AI-powered conversational/agentic search (search, understand & act)

The search lives on the **homepage** as a central entry point. It **unifies** the currently separate search bars (catalog search, orders search) into a single global search. It searches across all entities: orders, products (catalog), documents, messages, tasks, contacts.

---

## Design Direction

- **Brand**: Kazaar uses a dark navy (`#0A0E2A`) primary background, purple/violet accents (`#7C3AED`, `#A855F7`), white text
- **Tone**: Professional, clean, data-dense but not cluttered. Think Stripe/Linear meets enterprise B2B.
- **Typography**: Modern sans-serif, clear hierarchy
- **The search bar is THE hero element** — prominent, centered, inviting
- Refer to the attached maquette for the existing UI layout (sidebar nav, homepage structure)

---

## V1 — Smart Keyword Search

### Concept
A powerful search bar with structured results, faceted filters, and entity-based grouping. No AI interpretation — just fast, precise retrieval.

### UI Components

#### 1. Search Bar (Hero)
- Centered on homepage, large input field
- Placeholder adapts to persona:
  - Advertiser: `"Search orders, products, documents..."`
  - Broker: `"Search clients, orders, suppliers..."`
  - Supplier: `"Search orders, specs, documents..."`
- Keyboard shortcut hint (⌘K)
- On focus: expands into a modal/dropdown overlay with recent searches + suggested filters
- **Suggested search chips**: Include keyword and ID-based examples. ID chips display a **tooltip on hover** explaining the ID type (e.g. `"ID Devis"`, `"ID Purchase Order"`, `"Référence commande"`)

#### 2. Search Results Panel — Grouped Sections View (default)
- Full-page or large modal overlay
- **Default view: Grouped sections** — All matching entities displayed in collapsible sections, top 2-3 results per entity, with a "Voir tout →" link to expand
- **"Voir tout" view: Entity detail** — Clicking "Voir tout" on a section switches to full filtered view for that entity type (with entity-specific filters)
- **ID-based search** — When a recognized ID pattern is typed (KZ-, DEV-, PO-, REF-), show a single direct result without grouping
- **Smart ranking** — The entity with the most relevant results appears first

##### Entity Sections:
  - **📦 Commandes** — Reference, project name, status badge, client name, date. Searchable by **order ID** (ex: `KZ-2025-0142`), **quote/devis ID**, **purchase order ID**, and **reference ID**
  - **📋 Catalogue** — Product type, thumbnail if available, specs summary, product reference
  - **📄 Documents** — Searchable by **title only** (not content). File name, linked order, type (BAT, devis, facture), date
  - **💬 Messages** — Searchable by **title/subject only** (not message body). Subject line, sender, linked project, date
  - **⚡ Tasks** — Task title, linked order/document, assignee, due date, status (À faire, En cours, Terminée)
  - **👤 Contacts** — Name, role, company

##### Results Filtering Logic:
- Results **MUST be filtered** based on the search query — only matching entities are shown
- Entities with zero matches are **hidden** (not shown with empty state)
- Keyword matching applies on the searchable fields defined in the V1 Search Fields table below

#### 3. Filter Sidebar (or top bar)
- Filters adapt to entity type:
  - **Status**: En cours, Livré, En attente validation, En production
  - **Date range**: Période personnalisée, Ce mois, Ce trimestre
  - **Client** (broker/supplier view)
  - **Product type**: Leaflet, Poster, Kakemono, Brochure, PLV…
  - **Supplier** (broker view)

> **Note V1**: Le filtre "En retard" est exclu de la V1 car il nécessite une logique de vérification de dates (date prévue vs date actuelle). Il sera ajouté en V2 avec un agent capable de calculer les retards dynamiquement.

#### 4. Quick Actions on Results
- Click → navigate to entity detail
- Hover → preview card with key info
- Actions: "Voir la commande", "Télécharger le document", "Ouvrir le projet"

### Priority Queries by Persona

#### Advertiser
| Query Intent | Example | Result Type |
|---|---|---|
| Find order by name/ref | `"Campagne Noël 2025"` | Orders |
| Find order by ID | `"KZ-2025-0142"` | Orders |
| Find by devis ID | `"DEV-2025-0087"` | Orders / Documents |
| Find by purchase order ID | `"PO-2025-0034"` | Orders |
| Find by reference ID | `"REF-ALT-2025-001"` | Orders |
| Filter by status | `"commandes en cours"` | Orders (filtered) |
| Find product in catalog | `"kakemono 200x80"` | Products |
| Retrieve document by title | `"BAT Carrefour janvier"` | Documents |
| Check message by subject | `"sujet: validation BAT"` | Messages |

#### Broker
| Query Intent | Example | Result Type |
|---|---|---|
| Client's orders | `"commandes Altavia"` | Orders (filtered) |
| Find by purchase order ID | `"PO-2025-0034"` | Orders |
| Pending validations | `"en attente validation BAT"` | Orders / Documents |
| Find supplier | `"imprimeur leaflet A5"` | Suppliers |
| Project context | `"projet Leclerc Q4"` | Orders + Messages + Docs |

#### Supplier
| Query Intent | Example | Result Type |
|---|---|---|
| My current orders | `"commandes en production"` | Orders |
| Order specs by ID | `"specs commande KZ-2025-1234"` | Orders → detail |
| Find by devis ID | `"DEV-2025-0087"` | Documents |
| Documents by title | `"facture janvier"` | Documents |
| Find by reference | `"REF-PP-2025-012"` | Orders |

---

## V2 — AI Conversational Search (Agentic)

### Concept
The search bar becomes a **conversational interface**. Users type natural language questions. An AI agent interprets intent, queries multiple data sources, cross-references entities, and returns synthesized answers — sometimes with follow-up suggestions.

### UI Components

#### 1. Search Bar → Conversational Input
- Same prominent position, but with a mode toggle or auto-detection:
  - 💬 AI mode (natural language) vs 🔍 Classic mode (keyword)
- Typing a question triggers AI mode automatically (heuristic: starts with "Quel", "Montre", "Compare", "Pourquoi"…)
- Suggested prompts beneath the bar, persona-aware:
  - Advertiser: `"Quel est le statut de ma dernière commande ?"`, `"Combien ai-je dépensé ce trimestre ?"`
  - Broker: `"Quels clients ont des commandes à risque cette semaine ?"`, `"Résumé du portefeuille Altavia"`
  - Supplier: `"Quelles commandes arrivent la semaine prochaine ?"`, `"Mon taux de refus BAT ce mois"`

#### 2. Intent Detection System
- The agent detects the user's intent from the query using regex heuristics
- **4 intent types** with distinct responses:
  - 📊 **Analytics** — KPIs, charts, tables, metrics aggregation. Triggered by: `combien, statut, résumé, compare, taux, budget, performance`
  - 📋 **Brief Produit** — Structured product brief form + price estimation. Triggered by: `je veux X flyers, estime le coût, besoin de, devis pour, commander`
  - ⚠️ **Alerte** — Risk detection, alerts, blockers. Triggered by: `risque, retard, bloqué, problème, urgent, relancer, impact`
  - 📅 **Planning** — Timeline, forecasts, upcoming orders. Triggered by: `semaine prochaine, planning, arrivent, volume prévu`
- Each intent displays a **colored badge** in the header (blue/purple/red/green)
- Confidence score adapts to intent type

#### 3. AI Response Panel
- Replaces or overlays the classic results
- **Answer card**: Synthesized response in natural language with key data highlighted
- **Source references**: Links to the entities used to generate the answer (clickable)
- **Data visualizations**: Inline mini-charts when relevant (spend over time, order funnel)
- **Follow-up suggestions**: 2-3 clickable next questions that trigger new intent-aware responses
  - Clicking a follow-up preserves conversation history (shown at top of panel)
  - "Voir le détail par fournisseur" / "Comparer avec le trimestre dernier" / "Créer un brief produit"

#### 4. Brief Produit (Product Brief Generation)
- When a user types a natural language product request (e.g. `"Je veux 5000 flyers A5 mat 350g pour Noël"`), the agent:
  1. **Parses** the query to extract: product type, format, quantity, paper/support, finishing, colors, campaign name
  2. **Generates** a structured brief form with fields auto-filled (highlighted in purple)
  3. **Estimates** pricing based on historical similar orders (low / average / high)
  4. **Shows** similar past orders for reference (horizontal scrollable chips)
  5. **Proposes actions**: "Demander un devis" or "Modifier le brief"
- AI-filled fields are visually distinct from manual fields
- The brief can be edited before requesting a quote
- Available for **all personas** (Advertiser, Broker, Supplier)

#### 5. Agent Thinking Indicator
- When processing: show a subtle "thinking" state with steps **adapted to the detected intent**:
  - Analytics: `🔍 Recherche → 📊 Analyse → 📈 Métriques → ✅ Prêt`
  - Brief: `🔍 Analyse demande → 📋 Construction brief → 💰 Estimation → ✅ Prêt`
  - Alert: `🔍 Scan commandes → ⚠️ Détection anomalies → 📋 Impacts → ✅ Prêt`
  - Planning: `🔍 Recherche commandes → 📅 Construction planning → 📋 Vérification specs → ✅ Prêt`
- Builds trust and transparency on what the AI is doing

#### 6. Action Capabilities
- The AI can propose **actions**, not just answers:
  - "Voulez-vous que j'envoie une alerte au fournisseur ?"
  - "Je peux créer un rapport récapitulatif — le générer ?"
  - "Ce BAT est en attente depuis 5 jours — relancer le client ?"
  - "Demander un devis pour ce brief produit ?"
- Actions require user confirmation (button click), never auto-executed

#### 7. Conversation History
- Follow-up questions preserve the conversation context
- Previous queries are shown at the top of the panel with their intent badge
- The follow-up input bar supports Enter key and click to submit

### Priority Queries by Persona (Agentic)

#### Advertiser
| Query | What the Agent Does | Response Type |
|---|---|---|
| "Quel est mon budget restant sur Q1 ?" | Aggregates validated quotes, compares to budget | Answer + mini chart |
| "Montre-moi des campagnes similaires à celle de sept. dernier" | Searches past orders by product type, volume, client profile | Cards + comparison |
| "Quels produits ont le meilleur rapport qualité/délai ?" | Cross-references delivery times, refusal rates, product types | Ranked list + insights |
| "Résumé de mes commandes en retard avec les raisons" | Filters late orders, pulls workflow blockers, summarizes | Structured report |
| "Estime le coût pour 5000 flyers A5 mat 350g" | Looks up price history for similar specs | Cost estimate + similar orders |
| "Je veux 5000 flyers A5 mat 350g pour une campagne Noël" | Parses specs, generates structured brief, estimates price | Brief form + estimation + similar orders |

#### Broker
| Query | What the Agent Does | Response Type |
|---|---|---|
| "Quels clients ont des commandes à risque cette semaine ?" | Scans all orders, detects delays/blockers, groups by client | Alert dashboard |
| "Compare la perf livraison de mes 3 top fournisseurs sur 6 mois" | Aggregates delivery data, refusal rates, avg time per supplier | Comparison table + chart |
| "Résumé exécutif du portefeuille [Client X]" | Pulls all orders, spend, open issues, recent activity | Executive summary card |
| "Si je décale cette livraison de 5 jours, quel impact ?" | Checks downstream dependencies, client deadlines | Impact analysis |
| "Quels projets sont bloqués en attente de validation ?" | Scans workflows for stale validation steps | Action list with "relancer" buttons |

#### Supplier
| Query | What the Agent Does | Response Type |
|---|---|---|
| "Quelles commandes arrivent la semaine prochaine ?" | Filters upcoming orders assigned to supplier | Timeline view |
| "Y a-t-il des specs inhabituelles sur les commandes en attente ?" | Compares specs to supplier's historical norms | Flagged specs list |
| "Mon taux de refus BAT ce trimestre vs le précédent" | Aggregates BAT refusal data, compares periods | Metric + trend |
| "Quel est mon volume prévu pour février ?" | Forecasts from pipeline data | Projection + chart |
| "Estime le coût pour 10 000 leaflets A5 couché 250g" | Parses specs, estimates from history | Brief form + estimation |

---

## Technical Notes for Implementation

### V1 Search Fields & Scope

#### Searchable Fields per Entity

| Entity | Searchable Fields | NOT Searchable (V1) |
|---|---|---|
| **Orders** | Order ID (`KZ-2025-XXXX`), Devis ID (`DEV-XXXX`), Purchase Order ID (`PO-XXXX`), Reference ID (`REF-XXX`), project name, client name, product type | Order content/details, workflow steps |
| **Documents** | Document title/filename only | Document content (PDF body, text inside files) |
| **Messages** | Message subject/title only | Message body/content |
| **Products** | Product name, specs keywords, product type, product reference | Price ranges (V2) |
| **Tasks** | Task title, linked order ID, assignee name, status | Task description/details |
| **Contacts** | Name, company, role | Email, phone |

#### ID-based Search
The V1 search supports direct lookup by multiple ID types:
- **Order ID**: `KZ-2025-XXXX` — Primary order reference
- **Devis ID**: `DEV-2025-XXXX` — Quote/estimate identifier
- **Purchase Order ID**: `PO-2025-XXXX` — Client purchase order reference
- **Reference ID**: `REF-XXX-YYYY-ZZZ` — Cross-system reference identifier

ID search is exact-match and takes priority over keyword search when a recognized ID pattern is detected.

### Data Dependencies
- All search data comes from the **Kazaar backend data platform** (not behavioral data)
- Entities: Orders, Workflows, Products, Specs, Users, Workspaces, Messages, Documents, Prices
- V1 needs: indexed search on these entities with proper ACL (data isolation per client/supplier)
- V2 needs: semantic search layer + LLM orchestration + tool-calling architecture (MCP-style)

### Search Architecture Hints
- **V1**: Elasticsearch or similar for full-text + structured filtering. API returns grouped results by entity.
- **V2**: Hybrid search (keyword + vector similarity) → LLM agent with tools for each entity type:
  ```
  Agent Kazaar Search
   ├── tool: search_orders(filters, query)
   ├── tool: search_documents(filters, query)
   ├── tool: search_products(query, specs)
   ├── tool: get_client_summary(client_id)
   ├── tool: get_order_details(order_id)
   ├── tool: compute_kpi(metric, period, filters)
   ├── tool: compare_suppliers(supplier_ids, metrics)
   ├── tool: estimate_cost(product_specs)
   ├── tool: generate_brief(natural_language_query)
   └── tool: find_similar_orders(product_specs)
  ```

### Permissions & Data Isolation
- **Advertiser**: Sees only their workspace's data
- **Broker**: Sees all clients they manage
- **Supplier**: Sees only orders assigned to them
- Search results MUST respect these boundaries

### UI States to Handle
- Empty state (no results)
- Loading / skeleton states
- Error state (search failed)
- Partial results (some entities found, others not)
- V2: Agent thinking / streaming response
- V2: Confidence indicator on AI answers

---

## Deliverable

Build a **React prototype** showing both V1 and V2 as toggleable views:
- A homepage with the search bar as hero
- V1: Click into search → keyword results with filters and entity grouping
- V2: Click into search → conversational AI mode with sample responses
- Use realistic mock data based on the print/PLV domain (flyers, leaflets, posters, kakemonos, brochures)
- Adapt the UI per persona (advertiser by default, with a persona switcher for demo purposes)
- Match Kazaar's brand: dark navy background, purple accents, clean modern typography
