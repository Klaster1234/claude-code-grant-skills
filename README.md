# Claude Code Grant Skills

System 7 skilli do pisania wnioskow grantowych w [Claude Code](https://claude.ai/claude-code). Obsluguje programy Erasmus+ (wszystkie sektory i akcje) oraz polskie granty krajowe (FESL, FERS, NOWEFIO, CERV, ESC, KPO, FEnIKS, RITA).

**44 pliki, ~7000 linii wiedzy domenowej.**

---

## Architektura

```
grant-core/          <- wspolna baza (ladowana automatycznie przez inne skille)
erasmus-plan/        <- planowanie projektow Erasmus+
erasmus-write/       <- pisanie sekcji wnioskow Erasmus+
erasmus-review/      <- recenzja/scoring wnioskow Erasmus+
pl-grant-plan/       <- planowanie projektow krajowych
pl-grant-write/      <- pisanie sekcji wnioskow krajowych
pl-grant-review/     <- recenzja/scoring wnioskow krajowych
```

## Skille — opisy

### grant-core (6 plikow)
Wspolna baza wiedzy dla wszystkich skilli grantowych:
- **forbidden-words.md** — 49 zakazanych slow/fraz AI (PL+EN) z alternatywami
- **writing-patterns.md** — 5 rotacyjnych wzorcow pisania (Numbers Sandwich, Humanization, Differentiation, SMART-without-SMART, Evidence Chain)
- **anti-ai-naturalness.md** — 7 technik naturalnosci tekstu (zmiennosc zdan, regionalna specyfika, konkretne liczby)
- **quality-checks.md** — 15-punktowa checklista pre-submission (Content, Technical, Anti-AI, Administrative)
- **green-standards.md** — 6 standardow ekologicznych Erasmus+ (Zero Waste, Green Travel, Sustainable Food, Eco-Education, Digitalization, Monitoring)

### erasmus-plan (8 plikow)
Interaktywny planer projektow Erasmus+ — wszystkie sektory (Youth/Adult/VET/Sport) i akcje (KA152/153/154/210/220/122/182/KA3):
- **action-types.md** — drzewo decyzyjne wyboru typu akcji
- **sector-specs.md** — wymagania sektorowe
- **budget-rates-2026.md** — stawki jednostkowe 2026 dla Polski
- **priorities-2026.md** — priorytety horyzontalne + sektorowe 2026
- **partnership-db.md** — baza 8 klastrow organizacji partnerskich z OID
- **good-practice-stats.md** — statystyki z 72 projektow
- **accreditation.md** — system akredytacji KA151-YOU

### erasmus-write (6 plikow)
Pisarz sekcji Erasmus+ — swiadomy formularzy (limity znakow per akcja):
- **form-structures.md** — dokladne limity znakow per typ akcji (KA210, KA220, KA152 itd.)
- **evaluation-criteria.md** — wagi scoringowe dla 6 typow akcji
- **section-templates.md** — sprawdzone szablony dla Objectives, Activities, Impact, Needs, Partnership
- **non-formal-methods.md** — 10 metod NFE, 12 energizerow, 6 metod refleksji, mapowanie Youthpass
- **common-mistakes.md** — 15 czestych bledow z przykladami/poprawkami

### erasmus-review (5 plikow)
Symulator ewaluatora Erasmus+ — scoring 100-punktowy:
- **scoring-rubrics.md** — 5-poziomowe deskryptory per kryterium z wagami
- **ai-detection.md** — 9 automatycznych checkow z progami i sugestiami poprawek
- **evaluation-examples.md** — wzorce z 27+ ewaluacji, rozklady wynikow per runda
- **compliance-checks.md** — 14-punktowa checklista formalnej zgodnosci

### pl-grant-plan (7 plikow)
Planer polskich grantow krajowych — drzewo decyzyjne dla 10 programow:
- **program-catalog.md** — FESL/FERS/NOWEFIO/SL/NIW/ESC/KPO/FEnIKS/CERV/RITA z drzewem ASCII
- **fesl-specs.md** — bramy formalne FESL, kryteria punktowe, Standard Minimum, KOFM
- **fers-specs.md** — regulamin KOP FERS, SOWA/CST2021, 100% finansowanie NGO
- **nowefio-specs.md** — priorytety P1-P4, scoring 100-punktowy, Slaskie Lokalnie
- **budget-rules-pl.md** — standard cen rynkowych, koszty posrednie, wklad wlasny
- **project-examples.md** — 24+ projektow z portfolio

### pl-grant-write (6 plikow)
Pisarz sekcji grantow krajowych — swiadomy systemow (Witkac/LSI/SOWA):
- **form-systems.md** — struktury formularzy Witkac, LSI, SOWA, SL2021, Generator NIW
- **indicator-framework.md** — wskazniki ESF+ (produktu/rezultatu/monitoringu)
- **section-templates-pl.md** — szablony: diagnoza, grupa docelowa, monitoring, partnerstwo, trwalosc, ryzyka
- **participant-mgmt.md** — model DKI (19 dokumentow, 15-kompetencyjna KARTA DIAGNOZY)
- **promotion-rules.md** — 3 obowiazkowe logotypy NIW-CRSO, formuly, wymogi kanalowe

### pl-grant-review (6 plikow)
Symulator ewaluatora polskich grantow — karty oceny per program:
- **fesl-scoring.md** — struktura KOFM (czesci A-I), bramy formalne, scoring merytoryczny
- **fers-scoring.md** — ewaluacja 2-etapowa KOP, Standard Minimum, skala 100 pkt
- **nowefio-scoring.md** — skala merytoryczna 100 pkt, bonus strategiczny, Slaskie Lokalnie 50 pkt
- **cerv-scoring.md** — ewaluacja EACEA Bruksela, studium przypadku PCSYPL
- **evaluation-examples-pl.md** — rozklady wynikow, top 5 powodow odrzucen per program

---

## Instalacja

### Szybka (kopiuj do skills)
```bash
git clone https://github.com/Klaster1234/claude-code-grant-skills.git
cp -r claude-code-grant-skills/grant-core ~/.claude/skills/
cp -r claude-code-grant-skills/erasmus-plan ~/.claude/skills/
cp -r claude-code-grant-skills/erasmus-write ~/.claude/skills/
cp -r claude-code-grant-skills/erasmus-review ~/.claude/skills/
cp -r claude-code-grant-skills/pl-grant-plan ~/.claude/skills/
cp -r claude-code-grant-skills/pl-grant-write ~/.claude/skills/
cp -r claude-code-grant-skills/pl-grant-review ~/.claude/skills/
```

### Automatyczne wywolywanie (opcjonalne)
Dodaj do `CLAUDE.md` w katalogu projektu:
```markdown
## Grant Skills — Automatic Invocation

When the user works on ANY grant-related task, invoke the matching skill BEFORE responding:

| User intent | Skill to invoke |
|---|---|
| Planning Erasmus+ project | `erasmus-plan` |
| Writing Erasmus+ sections | `erasmus-write` |
| Reviewing Erasmus+ application | `erasmus-review` |
| Planning Polish national grant | `pl-grant-plan` |
| Writing Polish grant sections | `pl-grant-write` |
| Reviewing Polish grant | `pl-grant-review` |

Rules:
1. Always invoke `grant-core` alongside any other grant skill.
2. Never write grant text without first loading the relevant skill.
```

---

## Uzycie

Po instalacji Claude Code automatycznie widzi skille. Przykladowe komendy:

```
/erasmus-plan          -> planowanie projektu Erasmus+
/erasmus-write         -> pisanie sekcji wniosku Erasmus+
/erasmus-review        -> recenzja wniosku Erasmus+
/pl-grant-plan         -> planowanie projektu krajowego
/pl-grant-write        -> pisanie sekcji wniosku krajowego
/pl-grant-review       -> recenzja wniosku krajowego
/grant-core            -> sprawdzenie tekstu (forbidden words, AI detection)
```

---

## Wymagania

- [Claude Code](https://claude.ai/claude-code) CLI
- Model: Claude Opus 4.6 / Sonnet 4.6 (rekomendowany Opus dla review)

## Licencja

MIT

## Autor

Klaster1234 — [Stowarzyszenie Klaster Spoleczny / Social Cluster Association](https://klaster.org.pl)
