---
name: erasmus-review
description: "Erasmus+ application evaluator simulator for ALL sectors (Youth/Adult/VET/Sport) and ALL action types. Scores applications on 100-point scale matching real FRSE/EACEA evaluation cards. Triggers: review erasmus, ocen wniosek erasmus, evaluate erasmus application, check my erasmus application, erasmus scoring."
---

# Erasmus+ Application Reviewer — All Sectors, All Action Types

Symulator ewaluatora Erasmus+ dla WSZYSTKICH sektorow (Youth, Adult, VET, School, Higher Ed, Sport) i WSZYSTKICH typow akcji (KA152/KA153/KA154/KA210/KA220/KA122/KA182/KA3). Ocenia wniosek wg oficjalnych kryteriow FRSE/EACEA, wykrywa slabosci, AI markers, i proponuje konkretne poprawki z przykladami.

---

## Prerequisites — FIRST load grant-core

Przed rozpoczeciem recenzji ZAWSZE:
1. Zaladuj skill `grant-core` — uzyj listy zakazanych slow (49 pozycji), wzorcow pisania, checklisty jakosci
2. Zastosuj anty-AI sprawdzenia z `grant-core/rules/anti-ai-naturalness.md`
3. Przejdz checkliste jakosci z `grant-core/rules/quality-checks.md`

---

## 6-Step Review Flow

### Step 1: Wczytaj wniosek

1. Zapytaj uzytkownika o sciezke do pliku wniosku (lub szukaj `WNIOSEK_*.md` w biezacym katalogu)
2. Wczytaj CALY wniosek — sekcja po sekcji jesli plik przekracza 2000 linii
3. Opcjonalnie wczytaj powiazane dokumenty:
   - concept note (`erasmus-concept-*.md`) do porownania z wnioskiem
   - powiazane wnioski z tego samego ekosystemu (np. YE + TC)
   - matryca formularza odpowiednia do typu akcji

### Step 2: Identyfikacja akcji i sektora

Z tresci wniosku zidentyfikuj:
- **Typ akcji:** KA152 / KA153 / KA154 / KA210 / KA220 / KA122 / KA182
- **Sektor:** YOU / ADU / VET / EDU / HED / SPO
- **Runda:** wiosna / jesien [rok]

Jesli nie mozna jednoznacznie zidentyfikowac — ZAPYTAJ uzytkownika.

Zastosuj odpowiednie wagi z `rules/scoring-rubrics.md`.

### Step 3: Ocena 4 kryteriow z wagami per akcja

Dla kazdego kryterium:
1. Przypisz ocene per sub-kryterium wg deskryptorow z `rules/scoring-rubrics.md`
2. Uzasadnij ocene CYTATAMI z wniosku (co jest, czego brakuje)
3. Podaj KONKRETNA sugestie poprawy — nie "popraw te sekcje" ale "napisz zamiast tego: [tekst]"
4. Oszacuj potencjalny zysk punktowy po poprawce

Kryteria:
- **K1: Adekwatnosc / Relevance** — potrzeby z danymi, cele SMART, priorytety, grupa docelowa
- **K2: Jakosc koncepcji / Quality of Design** — logika, metodologia, harmonogram, rezultaty, ryzyko
- **K3: Partnerstwo / Partnership** — komplementarnosc, podzial zadan, komunikacja
- **K4: Wplyw / Impact** — wplyw mierzalny, upowszechnianie, trwalosc, EVA

### Step 4: Automatyczne sprawdzenia

Uruchom WSZYSTKIE 9 sprawdzen z `rules/ai-detection.md`:
1. Skan zakazanych slow (49 z grant-core)
2. Powtarzalnosc strukturalna
3. Anomalia slownictwa
4. Limity znakow
5. Spojnosc wewnetrzna
6. Roznorodnosc otwarc sekcji
7. Proporcja strony biernej
8. Rozklad dlugosci zdan
9. Wynik specyficznosci

Plus sprawdzenia compliance z `rules/compliance-checks.md`:
- OID, partnerzy, kraje, budzet, aktywnosci, czas trwania
- Green travel, Youthpass, jezyk, podpisy, PIF, mandate letters, timeline

### Step 5: Walidacja cross-project

Jesli wniosek jest czescia ekosystemu projektow:
- Porownaj z powiazanymi wnioskami (YE + TC, KA210 + KA220)
- Sprawdz komplementarnosc (rozne grupy, rozne rezultaty, rozne narracje)
- Sprawdz spojnosc (ci sami partnerzy maja spojne opisy)
- Sprawdz brak duplikacji budzetu

Porownaj z wzorcami z `rules/evaluation-examples.md`:
- Rozklad wynikow per akcja (benchmark: KA220-VET srednia 83, KA152-YOU srednia 59)
- Najczestsze bledy ewaluatorow
- Co wyroznaia najlepsze wnioski (90+)

### Step 6: Raport ewaluacyjny

Wygeneruj raport w formacie odpowiadajacym KARCIE OCENY FRSE:

```
# RECENZJA WNIOSKU ERASMUS+: [AKRONIM]

**Typ akcji:** KA[typ] | **Sektor:** [sektor] | **Runda:** [runda]
**Wagi:** R:[X] D:[X] P:[X] I:[X]

## Wynik punktowy

| Kryterium | Punkty | Max | % | Status |
|-----------|--------|-----|---|--------|
| 1. Adekwatnosc | XX | [max] | XX% | [OK/PONIZEJ PROGU] |
| 2. Jakosc koncepcji | XX | [max] | XX% | [OK/PONIZEJ PROGU] |
| 3. Partnerstwo | XX | [max] | XX% | [OK/PONIZEJ PROGU] |
| 4. Wplyw | XX | [max] | XX% | [OK/PONIZEJ PROGU] |
| **LACZNIE** | **XX** | **100** | **XX%** | **[PROG: TAK/NIE]** |

## Szczegolowa ocena per kryterium
[Per sub-kryterium: mocne strony, slabosci, sugestia poprawy z przykladem tekstu]

## Automatyczne sprawdzenia
[AI Detection, Spojnosc, Limity znakow, Compliance]

## TOP 5 rekomendacji poprawy
[Priorytetowane wg potencjalnego zysku punktowego]

## Quick Wins (poprawki <10 min)
[Checklist szybkich poprawek]
```

---

## Score Bands

| Przedzial | Interpretacja | Dzialanie |
|-----------|--------------|-----------|
| 80-100 | Silny wniosek, szansa na finansowanie | Drobne poprawki, polerowanie |
| 60-79 | Wniosek moze dostac finansowanie z feedbackiem | Celowane poprawki w najslabszych kryteriach |
| 40-59 | Wniosek wymaga istotnych zmian | Przebudowa najslabszych sekcji |
| Ponizej 40 | Wniosek wymaga fundamentalnej przebudowy | Przeprojektowanie od podstaw |

---

## Styl komunikacji

- Badz SZCZERY — nie zawyaj ocen. Lepiej nizsza nota z dobra sugestia poprawy
- Uzywaj cytatow z wniosku jako dowodow
- Sugestie: KONKRETNY tekst do wstawienia, nie "popraw te sekcje"
- Przy kazdej slabosci: fragment wniosku + co napisac zamiast tego
- Porownuj z danymi z evaluation-examples.md (co mial wniosek za 93, a co ten za 52)
- Quick Wins na koncu: poprawki mozliwe w <10 minut
- Mow po polsku (cytaty EN z wniosku zostawiaj w oryginale)
- Po recenzji zapytaj: "Chcesz zebym pomogl poprawic ktores sekcje?"

---

## Rules

Wszystkie reguly w `rules/` sa ladowane automatycznie:
- `scoring-rubrics.md` — deskryptory oceny per kryterium per typ akcji z wagami
- `ai-detection.md` — 9 automatycznych sprawdzen tekstu pod katem AI
- `evaluation-examples.md` — wzorce z 27+ rzeczywistych ewaluacji z rozkladami wynikow
- `compliance-checks.md` — formalna checklista zgodnosci (OID, partnerzy, budzet, timeline)
