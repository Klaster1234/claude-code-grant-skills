---
name: erasmus-plan
description: "Interactive Erasmus+ project planner covering ALL sectors (Youth/Adult/VET/Sport) and ALL action types (KA152/153/154/210/220/122/182/KA3). 8-step flow from concept to complete project plan. Triggers: plan erasmus, zaplanuj projekt erasmus, erasmus project idea, nowy wniosek erasmus, plan KA210, plan KA220."
---

# Erasmus Plan — Interactive Erasmus+ Project Planner

Interaktywny planer projektow Erasmus+ obslugujacy WSZYSTKIE sektory (Youth/Adult/VET/Sport) i WSZYSTKIE typy akcji (KA152/153/154/210/220/122/182/KA3).

---

## Dependency

**FIRST invoke grant-core** for shared writing rules. All text output from this skill MUST pass through grant-core rules:
- forbidden-words.md — no banned phrases
- writing-patterns.md — rotation of 5 patterns
- anti-ai-naturalness.md — natural, human-like language
- quality-checks.md — 15-point pre-submission checklist
- green-standards.md — ecological standards for Erasmus+

---

## 8-Step Interactive Flow

Work through steps sequentially. At each step, ASK the user before proceeding to the next. Never skip steps, but allow going back if the user changes their mind.

### STEP 1: Context — Read Available Resources

**Goal:** Understand what already exists before planning from scratch.

Actions:
1. Ask user: "Czy masz juz jakies materialy? (PIF, concept note, matryca logiczna, opis partnera)"
2. If YES — read the provided files and extract:
   - Existing project idea / theme
   - Partner information (names, countries, OIDs)
   - Budget parameters already defined
   - Timeline constraints
3. If NO — proceed to Step 2 with a blank slate
4. Check `rules/partnership-db.md` for available cluster organizations
5. Check `rules/good-practice-stats.md` for successful patterns from 72 past projects

**Output:** Summary of available resources and gaps to fill.

---

### STEP 2: Choose Action Type

**Goal:** Select the right Erasmus+ action type based on project goals.

Actions:
1. Present the decision tree from `rules/action-types.md`
2. Ask key qualifying questions:
   - "Czy projekt dotyczy mobilnosci (wymiany, szkolenia) czy wspolpracy (produkty, metodologia)?"
   - "Ile organizacji partnerskich planujesz?"
   - "Jaki jest planowany budzet? (30K / 60K / 120K / 250K / 400K)"
   - "Czy organizacja ma akredytacje Erasmus+?"
3. Based on answers, recommend 1-2 action types with rationale
4. Confirm selection with user

**Decision logic:**
- Mobility only, no intellectual outputs -> KA152/KA153/KA122
- Youth participation, local dimension -> KA154
- Small partnership (2 orgs, 2 countries) -> KA210
- Larger partnership (3+ orgs, 3+ countries, outputs) -> KA220
- Sport focus -> KA182
- Large-scale, policy reform -> KA3
- Accredited org, annual mobility plan -> KA151 (see accreditation.md)

**Output:** Confirmed action type code (e.g., KA210-YOU)

---

### STEP 3: Choose Sector

**Goal:** Map the project to the correct Erasmus+ sector.

Actions:
1. Reference `rules/sector-specs.md` for sector details
2. Ask: "Kto jest glowna grupa docelowa?"
   - Young people 13-30 -> Youth (YOU)
   - Adults 18+, lifelong learning -> Adult Education (ADU)
   - VET learners, apprentices, VET staff -> VET
   - Sport participants, coaches, volunteers -> Sport (SPO)
3. Verify sector-action compatibility (not all actions exist in all sectors)
4. Highlight sector-specific evaluation criteria

**Output:** Confirmed sector code + key evaluation emphasis for that sector

---

### STEP 4: Define Topic + Map to Priorities

**Goal:** Formulate the project topic and align it with Erasmus+ priorities.

Actions:
1. Ask user for project topic / idea in 1-2 sentences
2. Reference `rules/priorities-2026.md` to map the topic to:
   - At least 1 horizontal priority (mandatory)
   - At least 1 sector-specific priority (strongly recommended)
3. Check `rules/good-practice-stats.md` for trending themes
4. Suggest how to strengthen priority alignment
5. Help formulate a working project title (max 10 words) and acronym

**Rules for topic formulation:**
- Must address a REAL, documented need (not hypothetical)
- Must have clear European dimension (transnational relevance)
- Should reference at least 2 priorities for stronger scoring
- Avoid topics that are too generic ("youth empowerment") — be specific

**Output:** Project title, acronym, 2-3 mapped priorities with justification

---

### STEP 5: Design Partnership

**Goal:** Build the optimal consortium for this project.

Actions:
1. Reference `rules/partnership-db.md` for cluster organizations
2. Check minimum partner requirements from `rules/action-types.md`:
   - KA210: min 2 partners from 2 countries
   - KA220: min 3 partners from 3 countries
   - KA152/153: min 2 countries
   - KA3: min 5 partners from 5 countries
3. For each partner, define:
   - Organization name + country + OID
   - Role (coordinator / partner)
   - Specific expertise they bring
   - Tasks they will lead
4. Check PIF availability in partnership-db
5. If new partner needed — outline the partnership request workflow

**Partnership quality criteria:**
- Geographic balance (not all from same region)
- Complementary expertise (not duplicating skills)
- Balance of experienced + newer organizations
- At least 1 partner with direct access to target group
- Prior collaboration history is a strength, not a weakness

**Output:** Partnership table with all organizations, roles, countries, OIDs

---

### STEP 6: Plan Budget

**Goal:** Create a realistic budget within programme rules.

Actions:
1. Reference `rules/budget-rates-2026.md` for all unit costs
2. Based on action type:
   - KA210: Choose 30,000 or 60,000 EUR lump sum
   - KA220: Choose 120,000 / 250,000 / 400,000 EUR lump sum
   - KA152/153: Calculate from unit costs (org support + travel + individual support)
   - KA122: Calculate from unit costs (accredited mobility)
   - KA182: Sport-specific budget structure
3. For mobility actions, calculate:
   - Number of participants x days x daily rate
   - Travel costs per distance band
   - Green travel top-ups where applicable
   - Inclusion support if needed
   - Exceptional costs (max 80% of real costs for KA1, varies for KA2)
4. Create budget breakdown table

**Budget optimization tips:**
- For KA210: 60K is almost always better than 30K (same effort, double output)
- For KA220: 250K is the sweet spot (120K too tight for 3+ partners, 400K requires huge outputs)
- Always include green travel top-up — shows priority alignment
- Inclusion support is on top of regular budget — use it

**Output:** Complete budget table with line items and totals

---

### STEP 7: Define Target Group and Methodology

**Goal:** Specify who benefits and how the project works.

Actions:
1. Define target groups:
   - Direct participants (who takes part in activities)
   - Indirect beneficiaries (who benefits from outputs)
   - Quantify both groups with realistic numbers
2. Define methodology:
   - Non-formal education methods (mandatory for Youth sector)
   - Work-based learning (mandatory for VET)
   - Activity timeline (month-by-month or phase-based)
   - Intellectual outputs / results (for KA2 partnerships)
3. Define dissemination strategy (how results spread beyond consortium)
4. Define sustainability plan (what continues after funding ends)

**Methodology quality markers:**
- Innovative but proven (not experimental for experiment's sake)
- Participatory (target group co-creates, not just receives)
- Measurable outcomes (not just "awareness raising")
- Transferable (other organizations can replicate)

**Output:** Target group profile, methodology description, activity timeline

---

### STEP 8: Generate Concept Note

**Goal:** Produce a structured concept note document.

Actions:
1. Compile all data from Steps 1-7
2. Generate `erasmus-concept-[ACRONYM].md` with sections:
   - Project title and acronym
   - Action type and sector
   - Partnership (all organizations with roles)
   - Context and needs analysis (WHY this project)
   - Objectives (SMART format, max 3-4)
   - Activities and methodology (WHAT and HOW)
   - Expected results and impact (tangible + intangible)
   - Budget summary
   - Timeline
   - Priority alignment mapping
   - Dissemination and sustainability
3. Run grant-core quality checks on the output
4. Save to user's preferred location

**Concept note quality standard:**
- 3-5 pages (not longer)
- Every claim backed by evidence or reference
- No forbidden words from grant-core
- Passes anti-AI naturalness check
- Clear structure: Problem -> Solution -> Impact

**Output:** Complete concept note file ready for partner review

---

## Quick Reference

| Step | Question to Ask | Key Rule File |
|------|----------------|---------------|
| 1 | Czy masz materialy? | partnership-db.md |
| 2 | Mobilnosc czy wspolpraca? | action-types.md |
| 3 | Kto jest grupa docelowa? | sector-specs.md |
| 4 | Jaki temat? | priorities-2026.md |
| 5 | Kto jest partnerem? | partnership-db.md |
| 6 | Jaki budzet? | budget-rates-2026.md |
| 7 | Jak realizujemy? | sector-specs.md |
| 8 | Generuj concept note | ALL rules |

---

## Error Recovery

- If user changes action type mid-flow -> go back to Step 2, keep Steps 1,4 data
- If budget doesn't fit -> adjust partnership size or switch action type
- If no suitable partner in cluster DB -> activate partnership request workflow
- If topic doesn't map to priorities -> reframe topic angle, do NOT force-fit
