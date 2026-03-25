# ClaimFlow AI — Analyse des Specs MVP Commercial

**Date :** 2026-03-25
**Specs analysees :**
- `2026-03-23-phase1-coeur-ia-metier.md` — Plan d'implementation Phase 1 (backend)
- `2026-03-23-claimflow-mvp-commercial-design.md` — Design spec MVP 3 phases (12 semaines)

**Codebase analysee :** branche `archon/thread-3860d456` (commit `3fb4d39`)

---

## 1. Resume executif

Le POC ClaimFlow AI dispose d'une base solide : **56 routes API**, **20 pages**, **22 modeles Prisma**, 4 workflows IA (extraction, fraude, estimation, courriers), compliance complete (ACPR, RGPD, Solvabilite II), portail assure, reseaux de fraude, et risk scoring geographique.

Les 2 specs definissent la transformation en MVP commercial via **10 features** reparties en 3 phases sur 12 semaines. La Phase 1 (spec detaillee) couvre 4 features backend-only avec plan TDD task-by-task. La spec MVP Commercial couvre les 10 features avec modeles Prisma, routes, services et UI.

**Ecart principal :** Le POC est backend-heavy. Les specs ajoutent **~30 nouvelles routes**, **13 nouveaux modeles Prisma**, **10 nouveaux services**, **7 nouvelles pages** et **5 pages modifiees**. L'effort est significatif mais structure.

---

## 2. Inventaire des features

### Phase 1 — Coeur IA & metier (S1-S4)

| # | Feature | Complexite | Priorite | Dependances |
|---|---------|-----------|----------|-------------|
| F1 | Import e-constat + OCR documents | Haute | P0 | Aucune (premiere) |
| F2 | Explicabilite IA / Conformite AI Act | Haute | P0 | Aucune |
| F3 | Moteur de regles automatiques | Tres haute | P0 | F2 (explainabilityReport requis pour AUTO_APPROVE) |
| F4 | Multi-provider IA avec fallback | Haute | P1 | Aucune (refacto ai-service.ts en dernier) |

### Phase 2 — Processus assurance (S5-S8)

| # | Feature | Complexite | Priorite | Dependances |
|---|---------|-----------|----------|-------------|
| F5 | Convention IRSA — Baremes de responsabilite | Haute | P1 | Aucune |
| F6 | Procedure VEI — Vehicule Economiquement Irreparable | Tres haute | P1 | F7 (ExpertMission optionnel) |
| F7 | Workflow Expert Automobile | Tres haute | P1 | Aucune |
| F8 | Bareme SRA — Referentiel pieces et MO | Haute | P1 | F1 (OCR pour extraction devis) |

### Phase 3 — Infra & UX (S9-S12)

| # | Feature | Complexite | Priorite | Dependances |
|---|---------|-----------|----------|-------------|
| F9 | Temps reel SSE | Moyenne | P2 | Aucune (integration progressive) |
| F10 | Recherche full-text PostgreSQL | Moyenne | P2 | PostgreSQL prod (Supabase) |

---

## 3. Gap analysis — Spec vs Codebase

### 3.1 Modeles Prisma

| Element spec | Statut codebase | Action |
|-------------|----------------|--------|
| `Document.documentType` (enum) | **ABSENT** | Ajouter enum `DocumentType` + 3 champs |
| `Document.ocrData`, `ocrConfidence`, `metadata` | **ABSENT** | Ajouter sur model existant |
| `AIAnalysis.explainabilityReport`, `confidenceScore` | **ABSENT** | Ajouter sur model existant |
| `AIAnalysis.provider` (AIProviderType) | **ABSENT** | Ajouter sur model existant |
| `AIContestation` + `ContestationStatus` | **ABSENT** | Nouveau model + enum |
| `AutomationRule` + `RuleExecutionLog` + `RuleAction` | **ABSENT** | 2 nouveaux models + enum |
| `AIProviderConfig` + `AIProviderLog` + `AIProviderType` | **ABSENT** | 2 nouveaux models + enum |
| `ClaimLiability` + `SubrogationClaim` + `SubrogationStatus` | **ABSENT** | 2 nouveaux models + enum |
| `VeiProcedure` + `VeiStatus` + `VeiDecision` | **ABSENT** | 1 nouveau model + 2 enums |
| `Expert` + `ExpertMission` + `MissionStatus` + `MissionType` | **ABSENT** | 2 nouveaux models + 2 enums |
| `RepairReference` + `RepairCategory` + `VehicleSegment` | **ABSENT** | 1 nouveau model + 2 enums |
| `GarageQuote` + `GarageQuoteLine` + `QuoteLineType` | **ABSENT** | 2 nouveaux models + enum |

**Total :** 13 nouveaux modeles, 13 nouveaux enums, 3 modeles modifies — **0% implemente**.

### 3.2 Routes API

| Route spec | Existe ? | Notes |
|-----------|---------|-------|
| `POST /api/claims/import-econstat` | Non | F1 |
| `POST /api/ai/ocr` | Non | F1 |
| `POST /api/ai/classify-document` | Non | F1 |
| `POST /api/claims/[id]/analyses/[analysisId]/contest` | Non | F2 |
| `PATCH /api/claims/[id]/analyses/[analysisId]/contest/[contestId]` | Non | F2 |
| `GET /api/analytics/ai-supervision` | Non | F2 |
| `GET/POST /api/admin/rules` | Non | F3 |
| `PATCH/DELETE /api/admin/rules/[id]` | Non | F3 |
| `POST /api/admin/rules/simulate` | Non | F3 |
| `GET /api/admin/rules/execution-logs` | Non | F3 |
| `GET/PATCH /api/admin/ai-providers` | Non | F4 |
| `GET /api/admin/ai-providers/stats` | Non | F4 |
| `GET/POST /api/claims/[id]/liability` | Non | F5 |
| `POST /api/ai/irsa-analysis` | Non | F5 |
| `GET/POST /api/claims/[id]/subrogation` | Non | F5 |
| `PATCH /api/claims/[id]/subrogation/[subId]` | Non | F5 |
| `GET /api/claims/[id]/vei` | Non | F6 |
| `POST /api/claims/[id]/vei/detect` | Non | F6 |
| `POST /api/claims/[id]/vei/offer` | Non | F6 |
| `PATCH /api/claims/[id]/vei/decision` | Non | F6 |
| `PATCH /api/claims/[id]/vei/status` | Non | F6 |
| `GET/POST /api/experts` | Non | F7 |
| `GET/PATCH /api/experts/[id]` | Non | F7 |
| `POST /api/claims/[id]/expert-missions` | Non | F7 |
| `GET /api/claims/[id]/expert-missions` | Non | F7 |
| `PATCH /api/claims/[id]/expert-missions/[missionId]` | Non | F7 |
| `GET/PATCH/POST /api/expert-portal/[token]/*` (5 routes) | Non | F7 |
| `GET/POST/PATCH /api/admin/repair-references` | Non | F8 |
| `POST /api/claims/[id]/garage-quotes` | Non | F8 |
| `GET /api/claims/[id]/garage-quotes` | Non | F8 |
| `PATCH /api/claims/[id]/garage-quotes/[quoteId]/validate` | Non | F8 |
| `GET /api/estimation/compute` | Non | F8 |
| `GET /api/sse/dashboard` | Non | F9 |
| `GET /api/sse/claim/[id]` | Non | F9 |
| `GET /api/sse/notifications` | Non | F9 |
| `GET /api/search` | Non | F10 |

**Total : ~36 nouvelles routes — 0% implementees.**

### 3.3 Services metier

| Service spec | Existe ? | Notes |
|-------------|---------|-------|
| `lib/ocr-service.ts` | Non | Claude Vision OCR |
| `lib/econstat-parser.ts` | Non | Parsing XML/JSON |
| `lib/document-classifier.ts` | Non | Classification IA |
| `lib/explainability-service.ts` | Non | Rapports explicabilite |
| `lib/rules-engine.ts` | Non | Moteur regles automatiques |
| `lib/ai-provider.ts` | Non | Abstraction multi-provider |
| `lib/irsa-service.ts` | Non | Baremes IRSA |
| `lib/vei-service.ts` | Non | Procedure VEI |
| `lib/expert-service.ts` | Non | Workflow expert |
| `lib/sra-service.ts` | Non | Baremes reparation |
| `lib/realtime-service.ts` | Non | SSE EventEmitter |
| `lib/search-service.ts` | Non | Full-text search |
| `lib/ai-service.ts` | **Existe** | A modifier pour multi-provider + explicabilite |
| `lib/prompts/fraud.ts` | **Existe** | A modifier pour explicabilite |
| `lib/prompts/estimation.ts` | **Existe** | A modifier pour explicabilite |

**Total : 10 nouveaux services, 3 services existants a modifier.**

### 3.4 Pages UI

| Page spec | Existe ? | Notes |
|----------|---------|-------|
| `/admin/rules` | Non | Gestion regles automatiques |
| `/admin/experts` | Non | Annuaire experts |
| `/admin/repair-references` | Non | Baremes SRA |
| `/analytics/ai-supervision` | Non | Dashboard supervision IA |
| `/expert/[token]` (3 sous-pages) | Non | Mini-portail expert |
| `/claims/new` (step 0 e-constat) | **Existe** | A modifier |
| `/claims/[id]` (onglets) | **Existe** | A modifier lourdement |
| `/dashboard` (KPIs live, sante IA) | **Existe** | A modifier |
| `/admin` (section config IA) | **Existe** | A modifier |
| Navbar (recherche Ctrl+K) | **Existe** | A modifier |

### 3.5 Composants UI

| Composant | Existe ? | Action |
|-----------|---------|--------|
| `FraudScoreCard` | **Existe** | Refonte : onglet explicabilite + bouton contester |
| `EstimationCard` | **Existe** | Refonte : source bareme/devis, breakdown |
| `NotificationBadge` | **Existe** | Ajout pulse SSE |
| Barre recherche globale | Non | Nouveau composant |
| Rule builder visuel | Non | Nouveau composant complexe |

---

## 4. Graphe de dependances

```
F1 (OCR/e-constat)
 |
 +---> F3 (Moteur regles) --requiert--> F2 (Explicabilite IA)
 |
 +---> F8 (Bareme SRA - extraction devis garage)

F4 (Multi-provider) --modifie--> ai-service.ts (faire en dernier P1)

F5 (IRSA) [independant]

F7 (Expert) <--optionnel-- F6 (VEI) --requiert--> estimation existante

F8 (SRA) --enrichit--> estimation existante

F9 (SSE) [independant, integration progressive]

F10 (Recherche) [independant, PostgreSQL requis]
```

**Ordre d'implementation recommande :**
1. F1 (OCR) — aucune dependance, debloque F8
2. F2 (Explicabilite) — aucune dependance, debloque F3
3. F3 (Moteur regles) — depend de F2
4. F4 (Multi-provider) — refacto ai-service.ts en dernier
5. F7 (Expert) — independant, debloque F6
6. F5 (IRSA) — independant
7. F6 (VEI) — depend de F7 optionnellement
8. F8 (SRA) — depend de F1
9. F9 (SSE) — independant
10. F10 (Recherche) — independant

---

## 5. Estimation de charge

| Feature | Backend | Frontend | Tests | Total |
|---------|---------|----------|-------|-------|
| F1 — OCR/e-constat | 3 taches | 2 taches | 6 tests | ~2-3 jours |
| F2 — Explicabilite IA | 3 taches | 2 taches | 3 tests | ~2-3 jours |
| F3 — Moteur regles | 4 taches | 3 taches | 4 tests | ~3-4 jours |
| F4 — Multi-provider | 3 taches | 1 tache | 2 tests | ~2-3 jours |
| F5 — IRSA | 3 taches | 2 taches | 3 tests | ~2-3 jours |
| F6 — VEI | 4 taches | 3 taches | 4 tests | ~3-4 jours |
| F7 — Expert | 5 taches | 4 taches | 5 tests | ~4-5 jours |
| F8 — SRA | 4 taches | 3 taches | 4 tests | ~3-4 jours |
| F9 — SSE | 2 taches | 2 taches | 2 tests | ~2-3 jours |
| F10 — Recherche | 2 taches | 2 taches | 2 tests | ~2-3 jours |
| **Migration Prisma** | consolidee | — | — | ~1 jour par phase |
| **QA / E2E** | — | — | suite complete | ~2-3 jours par phase |

**Total estime : ~30-40 jours de travail agent (avec pipeline /run-pipeline)**

---

## 6. Risques identifies

| # | Risque | Impact | Probabilite | Mitigation |
|---|--------|--------|-------------|-----------|
| R1 | **Migration Prisma massive** — 13 nouveaux modeles en une fois | Haut | Moyenne | Migrer par phase (P1, P2, P3), tester chaque migration |
| R2 | **Refacto ai-service.ts** — F4 modifie le coeur IA existant | Haut | Moyenne | Faire F4 en dernier de P1, tests de regression avant/apres |
| R3 | **Portail expert (F7)** — Auth par token JWT sans NextAuth | Moyen | Moyenne | Bien isoler les routes `/api/expert-portal/*`, valider expiration |
| R4 | **SSE sur Vercel (F9)** — Streaming limits en serverless | Moyen | Haute | Tester sur Vercel early, prevoir fallback polling |
| R5 | **Full-text PostgreSQL (F10)** — Pas compatible SQLite dev | Moyen | Certaine | Utiliser `$queryRaw` conditionnel, mocker en dev SQLite |
| R6 | **Volume de code** — ~36 routes + 10 services + 7 pages | Haut | Moyenne | Pipeline agent automatise, reviews incrementales |
| R7 | **Dependance inter-features** — F3 bloque sur F2, F6 sur F7 | Moyen | Faible | Respecter l'ordre d'implementation du graphe |
| R8 | **Convention IRSA (F5)** — Baremes reglementaires a valider | Moyen | Faible | Donnes codifiees dans la spec, source SRA 2026 |

---

## 7. Modeles Prisma consolides

### Phase 1 — Ajouts au schema

```prisma
// === ENUMS P1 ===
enum DocumentType {
  CONSTAT_AMIABLE
  FACTURE_REPARATION
  PHOTO_DOMMAGE
  RAPPORT_EXPERT
  CARTE_GRISE
  PERMIS
  DEVIS
  AUTRE
}

enum ContestationStatus {
  SUBMITTED
  UNDER_REVIEW
  UPHELD
  OVERTURNED
}

enum RuleAction {
  AUTO_APPROVE
  AUTO_REJECT
  ESCALATE_TO_MANAGER
  ESCALATE_TO_EXPERT
  REQUEST_DOCUMENTS
  FLAG_FRAUD
  ASSIGN_TO_HANDLER
  NOTIFY
}

enum AIProviderType {
  ANTHROPIC
  OPENAI
  MISTRAL
}

// === MODIFICATIONS P1 ===
// Document : ajouter documentType, ocrData, ocrConfidence, metadata
// AIAnalysis : ajouter explainabilityReport, confidenceScore, provider, contestations

// === NOUVEAUX MODELES P1 ===
model AIContestation { ... }    // voir spec F2
model AutomationRule { ... }    // voir spec F3
model RuleExecutionLog { ... }  // voir spec F3
model AIProviderConfig { ... }  // voir spec F4
model AIProviderLog { ... }     // voir spec F4
```

### Phase 2 — Ajouts au schema

```prisma
// === ENUMS P2 ===
enum SubrogationStatus { DRAFT | SENT | ACKNOWLEDGED | NEGOTIATION | ACCEPTED | PARTIALLY_ACCEPTED | REJECTED | RECOVERED | CLOSED }
enum VeiStatus { DETECTED | EXPERT_MANDATED | EXPERT_REPORT_RECEIVED | OFFER_CALCULATED | OFFER_SENT | OFFER_ACCEPTED | OFFER_CONTESTED | COUNTER_EXPERTISE | OFFER_REVISED | SALVAGE_TRANSFER | CLOSED }
enum VeiDecision { ACCEPTED | ACCEPTED_WITH_BUYBACK | CONTESTED }
enum MissionStatus { DRAFT | SENT | ACCEPTED | INSPECTION_SCHEDULED | INSPECTION_DONE | REPORT_SUBMITTED | REPORT_VALIDATED | REPORT_CONTESTED | COUNTER_EXPERTISE | CLOSED }
enum MissionType { STANDARD | VEI | COUNTER | COMPLEMENTARY }
enum RepairCategory { BODY | MECHANICS | GLASS | PAINT | ELECTRICAL | INTERIOR | OTHER }
enum VehicleSegment { CITY | SEDAN | SUV | PREMIUM | UTILITY }
enum QuoteLineType { PART | LABOR | PAINT | CONSUMABLE | OTHER }

// === NOUVEAUX MODELES P2 ===
model ClaimLiability { ... }      // voir spec F5
model SubrogationClaim { ... }    // voir spec F5
model VeiProcedure { ... }        // voir spec F6
model Expert { ... }              // voir spec F7
model ExpertMission { ... }       // voir spec F7
model RepairReference { ... }     // voir spec F8
model GarageQuote { ... }         // voir spec F8
model GarageQuoteLine { ... }     // voir spec F8
```

### Phase 3 — Pas de nouveaux modeles

F9 (SSE) : pas de persistence. F10 (Recherche) : migration SQL brute pour `tsvector` + index GIN.

---

## 8. Routes API consolidees

### Phase 1 (12 routes)

| Methode | Route | Feature | Roles |
|---------|-------|---------|-------|
| POST | `/api/claims/import-econstat` | F1 | HANDLER+ |
| POST | `/api/ai/ocr` | F1 | HANDLER+ |
| POST | `/api/ai/classify-document` | F1 | HANDLER+ |
| POST | `/api/claims/[id]/analyses/[analysisId]/contest` | F2 | HANDLER+ |
| PATCH | `/api/claims/[id]/analyses/[analysisId]/contest/[contestId]` | F2 | MANAGER+ |
| GET | `/api/analytics/ai-supervision` | F2 | MANAGER+ |
| GET/POST | `/api/admin/rules` | F3 | MANAGER+ |
| PATCH/DELETE | `/api/admin/rules/[id]` | F3 | MANAGER+ |
| POST | `/api/admin/rules/simulate` | F3 | MANAGER+ |
| GET | `/api/admin/rules/execution-logs` | F3 | MANAGER+ |
| GET/PATCH | `/api/admin/ai-providers` | F4 | ADMIN |
| GET | `/api/admin/ai-providers/stats` | F4 | ADMIN |

### Phase 2 (19 routes)

| Methode | Route | Feature | Roles |
|---------|-------|---------|-------|
| GET/POST | `/api/claims/[id]/liability` | F5 | HANDLER+ |
| POST | `/api/ai/irsa-analysis` | F5 | HANDLER+ |
| GET/POST | `/api/claims/[id]/subrogation` | F5 | HANDLER+ |
| PATCH | `/api/claims/[id]/subrogation/[subId]` | F5 | HANDLER+ |
| GET | `/api/claims/[id]/vei` | F6 | HANDLER+ |
| POST | `/api/claims/[id]/vei/detect` | F6 | HANDLER+ |
| POST | `/api/claims/[id]/vei/offer` | F6 | MANAGER+ |
| PATCH | `/api/claims/[id]/vei/decision` | F6 | MANAGER+ |
| PATCH | `/api/claims/[id]/vei/status` | F6 | MANAGER+ |
| GET/POST | `/api/experts` | F7 | MANAGER+ |
| GET/PATCH | `/api/experts/[id]` | F7 | MANAGER+ |
| POST | `/api/claims/[id]/expert-missions` | F7 | HANDLER+ |
| GET | `/api/claims/[id]/expert-missions` | F7 | HANDLER+ |
| PATCH | `/api/claims/[id]/expert-missions/[missionId]` | F7 | MANAGER+ |
| GET | `/api/expert-portal/[token]` | F7 | Public (JWT) |
| PATCH | `/api/expert-portal/[token]/accept` | F7 | Public (JWT) |
| PATCH | `/api/expert-portal/[token]/schedule` | F7 | Public (JWT) |
| POST | `/api/expert-portal/[token]/report` | F7 | Public (JWT) |
| POST | `/api/claims/[id]/expert-missions/[missionId]/refresh-token` | F7 | MANAGER+ |
| GET/POST/PATCH | `/api/admin/repair-references` | F8 | MANAGER+ |
| POST | `/api/claims/[id]/garage-quotes` | F8 | HANDLER+ |
| GET | `/api/claims/[id]/garage-quotes` | F8 | HANDLER+ |
| PATCH | `/api/claims/[id]/garage-quotes/[quoteId]/validate` | F8 | HANDLER+ |
| GET | `/api/estimation/compute` | F8 | HANDLER+ |

### Phase 3 (4 routes)

| Methode | Route | Feature | Roles |
|---------|-------|---------|-------|
| GET | `/api/sse/dashboard` | F9 | HANDLER+ |
| GET | `/api/sse/claim/[id]` | F9 | HANDLER+ |
| GET | `/api/sse/notifications` | F9 | HANDLER+ |
| GET | `/api/search` | F10 | HANDLER+ |

---

## 9. Plan d'implementation en sprints

### Sprint 1 — Phase 1a : OCR + Explicabilite (S1-S2)

| Jour | Feature | Taches |
|------|---------|--------|
| J1 | F1 | Migration Prisma (DocumentType, champs Document), types |
| J2 | F1 | econstat-parser.ts + tests |
| J3 | F1 | ocr-service.ts + prompts/ocr.ts + tests |
| J4 | F1 | document-classifier.ts + prompts/classify-document.ts + tests |
| J5 | F1 | 3 routes API (ocr, classify, import-econstat) + tests |
| J6 | F2 | Migration Prisma (AIContestation, champs AIAnalysis) |
| J7 | F2 | explainability-service.ts + modification ai-service.ts + tests |
| J8 | F2 | 3 routes API (contest, resolve, ai-supervision) + tests |
| J9 | F1+F2 | QA : Vitest suite, couverture >= 60% |
| J10 | F1+F2 | Integration frontend : wizard step 0, onglet explicabilite |

### Sprint 2 — Phase 1b : Regles + Multi-provider (S3-S4)

| Jour | Feature | Taches |
|------|---------|--------|
| J1 | F3 | Migration Prisma (AutomationRule, RuleExecutionLog) |
| J2 | F3 | rules-engine.ts + garde-fous + tests |
| J3 | F3 | 4 routes API (CRUD, simulate, logs) + tests |
| J4 | F3 | Integration status route (trigger rules) |
| J5 | F4 | Migration Prisma (AIProviderConfig, AIProviderLog, provider sur AIAnalysis) |
| J6 | F4 | ai-provider.ts (abstraction + circuit breaker) + tests |
| J7 | F4 | Refacto ai-service.ts + 2 routes API + tests |
| J8 | F3+F4 | QA : suite complete, regression |
| J9 | F3+F4 | Frontend : /admin/rules, /admin config IA |
| J10 | P1 | Review complete, commit conventionnel |

### Sprint 3 — Phase 2a : IRSA + Expert (S5-S6)

| Jour | Feature | Taches |
|------|---------|--------|
| J1 | F5+F7 | Migration Prisma consolidee P2 |
| J2 | F5 | irsa-service.ts + baremes codifies + tests |
| J3 | F5 | 4 routes liability/subrogation + AI irsa-analysis + tests |
| J4 | F7 | expert-service.ts + generation token JWT + tests |
| J5 | F7 | Routes gestionnaire (CRUD experts, missions) + tests |
| J6 | F7 | Routes portail expert (5 endpoints publics) + tests |
| J7 | F5+F7 | QA |
| J8 | F5+F7 | Frontend : onglets responsabilite + expertise, /admin/experts |
| J9 | F5+F7 | Frontend : mini-portail expert (mobile-first) |
| J10 | F5+F7 | Review |

### Sprint 4 — Phase 2b : VEI + SRA (S7-S8)

| Jour | Feature | Taches |
|------|---------|--------|
| J1 | F6 | vei-service.ts + workflow state machine + tests |
| J2 | F6 | 5 routes VEI + tests |
| J3 | F8 | sra-service.ts + baremes internes + tests |
| J4 | F8 | Routes repair-references + garage-quotes + tests |
| J5 | F8 | Integration estimation existante (prompt enrichi) |
| J6 | F6+F8 | QA |
| J7 | F6+F8 | Frontend : onglets VEI + devis, /admin/repair-references |
| J8 | F6+F8 | Frontend : alerte VEI portail assure |
| J9 | P2 | QA E2E complete |
| J10 | P2 | Review complete |

### Sprint 5 — Phase 3 : SSE + Recherche (S9-S10)

| Jour | Feature | Taches |
|------|---------|--------|
| J1 | F9 | realtime-service.ts (EventEmitter singleton) + tests |
| J2 | F9 | 3 routes SSE + hook useRealtimeEvent + tests |
| J3 | F9 | Integration : dashboard, fiche sinistre, notifications |
| J4 | F10 | Migration SQL brute (tsvector + index GIN) |
| J5 | F10 | search-service.ts ($queryRaw) + tests |
| J6 | F10 | Route /api/search + UI barre Ctrl+K |
| J7 | F9+F10 | QA |
| J8-10 | Global | QA E2E finale, polish, review release |

---

## 10. Commandes /run-feature-pipeline

```bash
# === PHASE 1a — OCR + Explicabilite ===

# Feature 1 : Import e-constat + OCR documents
/run-pipeline F1: Import e-constat + OCR. Ajouter enum DocumentType et champs ocrData/ocrConfidence/metadata sur Document. Creer ocr-service.ts (Claude Vision), econstat-parser.ts (XML/JSON), document-classifier.ts. Routes: POST /api/claims/import-econstat, POST /api/ai/ocr, POST /api/ai/classify-document. Zod schemas: OcrSchema, ClassifyDocumentSchema, ImportEconstatSchema. Wizard step 0: import e-constat. Score confiance: vert>=80%, orange 50-79%, rouge<50%. RGPD consent sur upload.

# Feature 2 : Explicabilite IA / Conformite AI Act
/run-pipeline F2: Explicabilite IA. Ajouter explainabilityReport (JSON), confidenceScore sur AIAnalysis. Nouveau model AIContestation (SUBMITTED/UNDER_REVIEW/UPHELD/OVERTURNED). Creer explainability-service.ts. Modifier ai-service.ts pour generer rapport explicabilite a chaque appel. Routes: POST contest, PATCH resolve (MANAGER+), GET /api/analytics/ai-supervision. Refonte FraudScoreCard + EstimationCard: onglet explicabilite + bouton contester. Mention obligatoire: aide a la decision.

# Feature 3 : Moteur de regles automatiques
/run-pipeline F3: Moteur regles. Prerequis: F2 implemente. Nouveaux models AutomationRule + RuleExecutionLog. Enum RuleAction (8 actions). Creer rules-engine.ts: evaluation sequentielle par priorite, garde-fous (AUTO_APPROVE bloque si fraudScore>50 OU montant>5000 OU explainabilityReport absent → ESCALATE_TO_MANAGER, AUTO_REJECT interdit → ESCALATE_TO_MANAGER). Routes CRUD /api/admin/rules (MANAGER+), simulate, execution-logs. Trigger apres chaque status change. Page /admin/rules: builder visuel conditions, toggle, simulation.

# Feature 4 : Multi-provider IA avec fallback
/run-pipeline F4: Multi-provider IA. Prerequis: F1-F3 implementes. Nouveaux models AIProviderConfig + AIProviderLog. Enum AIProviderType (ANTHROPIC/OPENAI/MISTRAL). Creer ai-provider.ts: interface unifiee (extract, scoreFraud, estimate, generateLetter, classifyDocument), circuit breaker (3 echecs → bascule 5min), logging provider/latence/tokens. Refactorer ai-service.ts pour deleguer a ai-provider. Routes: GET/PATCH /api/admin/ai-providers (ADMIN), GET stats. Ajouter champ provider sur AIAnalysis. Section config IA dans /admin.

# === PHASE 2a — IRSA + Expert ===

# Feature 5 : Convention IRSA
/run-pipeline F5: Convention IRSA. Nouveaux models ClaimLiability + SubrogationClaim. 13 cas IDA codifies (10,13,15,17,20,21,30,31,40,43,50,51,56). Forfait 2030€, partage 850€, plafond 6500€. Creer irsa-service.ts: baremes + taux par cas. Route POST /api/ai/irsa-analysis: Claude analyse circonstances → propose cas IDA. Routes liability CRUD + subrogation CRUD. Onglet Responsabilite dans fiche sinistre. Section Recours: tableau subrogations.

# Feature 7 : Workflow Expert (avant F6)
/run-pipeline F7: Workflow Expert. Nouveaux models Expert + ExpertMission. Enums MissionStatus (10 etats) + MissionType (4 types). Creer expert-service.ts: generation token JWT 7j, workflow state machine. Routes gestionnaire: CRUD experts (/api/experts MANAGER+), missions CRUD. Routes portail expert: /api/expert-portal/[token] (GET, accept, schedule, report) — auth par token JWT, pas NextAuth. Route refresh-token (MANAGER+). Pages: /admin/experts, onglet Expertise fiche sinistre, /expert/[token] mini-portail mobile-first.

# === PHASE 2b — VEI + SRA ===

# Feature 6 : Procedure VEI
/run-pipeline F6: Procedure VEI. Prerequis: F7 (ExpertMission). Nouveau model VeiProcedure + enums VeiStatus (11 etats) + VeiDecision. Creer vei-service.ts: detection auto (coutReparation > valeurVenale × seuil), workflow DETECTED→...→CLOSED. Calcul: indemnite = VRADE - franchise - valeurEpave si rachat. Routes: GET vei, POST detect, POST offer, PATCH decision, PATCH status. Bandeau alerte rouge si VEI. Onglet VEI dans fiche sinistre. Portail assure: notification + acceptation/contestation/rachat.

# Feature 8 : Bareme SRA
/run-pipeline F8: Bareme SRA. Nouveaux models RepairReference + GarageQuote + GarageQuoteLine. Enums RepairCategory + VehicleSegment + QuoteLineType. Strategie N1 (bareme interne) + N3 (devis garage OCR). Creer sra-service.ts: baremes par categorie/segment + coefficient regional. Routes: CRUD /api/admin/repair-references (MANAGER+), POST/GET garage-quotes, validate quote, GET /api/estimation/compute. Integration estimation: Claude recoit bareme + devis dans prompt. Page /admin/repair-references, onglet Devis fiche sinistre, refonte EstimationCard (source + breakdown).

# === PHASE 3 — SSE + Recherche ===

# Feature 9 : Temps reel SSE
/run-pipeline F9: SSE temps reel. Creer realtime-service.ts (EventEmitter singleton). 9 types evenements (claim:created, claim:statusChanged, claim:assigned, claim:analyzed, notification:new, rule:executed, expert:reportSubmitted, vei:statusChanged, stats:updated). Routes SSE: /api/sse/dashboard, /api/sse/claim/[id], /api/sse/notifications. Hook useRealtimeEvent(channel, eventType, callback). Channels: dashboard, claim:{id}, user:{id}. Reconnexion backoff exponentiel (1s-8s max, fallback polling 30s). Indicateur connexion vert/gris. Integration progressive sur composants existants.

# Feature 10 : Recherche full-text PostgreSQL
/run-pipeline F10: Recherche full-text. Migration SQL brute: colonnes tsvector + index GIN sur Claim, Comment, AIAnalysis, Policyholder, ExpertMission, GarageQuote. Dictionnaire french. Creer search-service.ts ($queryRaw). Route GET /api/search?q=...&types=...&limit=20 → { results: [{ type, id, title, excerpt, score, url }] }. UI: barre recherche Ctrl+K dans navbar, dropdown resultats groupes par type avec highlight, filtres type/periode/statut.
```

---

## Annexe : Recapitulatif chiffres

| Metrique | POC actuel | Apres MVP |
|---------|-----------|-----------|
| Routes API | 56 | ~92 |
| Modeles Prisma | 22 | 35 |
| Enums Prisma | 0 | 13 |
| Services metier | 12 | 22 |
| Pages UI | 20 | 27 |
| Composants | 27 | ~35 |
| Prompts IA | 4 | 7 |
