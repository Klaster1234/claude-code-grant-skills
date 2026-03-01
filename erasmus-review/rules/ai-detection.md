# AI Detection — 9 automatycznych sprawdzen tekstu

Kazde sprawdzenie ma: opis, metode, prog, sposob naprawy.

---

## 1. Skan zakazanych slow (Forbidden Word Scan)

**Cel:** Wykrycie slow typowych dla tekstu generowanego przez AI, ktore ewaluatorzy rozpoznaja.

**Metoda:** Przeszukaj caly wniosek pod katem 49 zakazanych slow z grant-core. Zakladaj case-insensitive i warianty fleksyjne (np. "fostering" = "foster").

**Lista priorytetowa (RED FLAG — usun natychmiast):**
- empower/empowering, foster/fostering, leverage/leveraging
- comprehensive, holistic, robust, cutting-edge
- innovative (uzywaj TYLKO z konkretnym opisem czym innowacja polega)
- synergy, stakeholder, paradigm, transformative
- delve, moreover, furthermore, nevertheless, henceforth
- crucial, pivotal, cornerstone

**Lista ostrzezawcza (YELLOW FLAG — zamien na konkretne slowo):**
- facilitate → prowadzic, organizowac, koordynowac
- enhance → poprawic [co] o [ile]
- utilize → uzywac
- implement → wdrazac, realizowac
- address → rozwiazywac [konkretny problem]
- ensure → sprawdzac, monitorowac
- drive → prowadzic do [konkretnego efektu]

**Prog:** RED FLAG: 0 tolerancji. YELLOW FLAG: max 2 na caly wniosek.

**Naprawa:** Zastap kazdym razem konkretnym slowem opisujacym CO robimy, DLA KOGO i z JAKIM EFEKTEM. Zamiast "empower youth" → "nauczyc 30 mlodych liderow rozpoznawania technik manipulacji".

---

## 2. Powtarzalnosc strukturalna (Structural Repetition)

**Cel:** Wykrycie identycznych wzorcow strukturalnych miedzy sekcjami — sygnatura AI.

**Metoda:** Porownaj poczatki akapitow/sekcji. Sprawdz czy:
- 2+ sekcje zaczynaja sie TYM SAMYM sposobem (np. "The project aims to...")
- Opisy aktywnosci maja identyczna strukture (cel-metoda-rezultat w kazdym akapicie)
- Akapity maja bardzo podobna dlugosc (roznica <10%)
- Kazda aktywnosc ma dokladnie tyle samo bullet-pointow

**Prog:** 2+ sekcje z identycznym otwarciem = RED FLAG. 3+ akapity o identycznej dlugosci z rzedu = YELLOW FLAG.

**Naprawa:**
- Roznicuj otwarcia sekcji: zacznij od problemu, od cytatu, od liczby, od pytania, od kontrastu
- Zmieniaj dlugosc akapitow: krotki (2-3 zdania), sredni (4-5), dlugi (6-7)
- Mieszaj format: akapit narracyjny, lista, tabela, cytat z badania

---

## 3. Anomalia slownictwa (Vocabulary Sophistication Anomaly)

**Cel:** Wykrycie nienaturalnie jednolitego poziomu slownictwa — ludzie pisza nierownomiernie.

**Metoda:** Ocen czy:
- Kazde zdanie ma podobny poziom zlozonosci
- Brak kolokwializmow, skrotow, potocznych sformulowan wsrod formalnego tekstu
- Nadmiar abstrakcyjnych rzeczownikow ("erozja zaufania", "zanik kultury dialogu")
- Brak nazw wlasnych (organizacji, platform, publikacji, miast)
- Brak "ludzkich" elementow (anegdota, case study, cytat od uczestnika)

**Prog:** Brak JAKIEJKOLWIEK nazwy wlasnej w akapicie >3 zdan = RED FLAG. Wiecej niz 3 abstrakcyjne rzeczowniki z rzedu bez konkretnego przykladu = YELLOW FLAG.

**Naprawa:**
- Dodaj 1 nazwe wlasna per akapit >3 zdan (nazwa organizacji, platformy, publikacji, miasta)
- Po kazdym abstrakcyjnym stwierdzeniu dodaj konkretny przyklad
- Wpleć 1-2 potoczne sformulowania na caly wniosek ("mowiac wprost", "w praktyce oznacza to")

---

## 4. Zgodnosc z limitami znakow (Character Limit Compliance)

**Cel:** Sprawdzenie optymalnego wykorzystania limitu znakow per sekcja.

**Metoda:** Policz znaki (ze spacjami) w kazdej sekcji. Porownaj z limitem formularza.

**Progi:**
- **Optymalnie:** 92-99% limitu = ZIELONE
- **Za malo:** <85% = YELLOW FLAG (marnujesz przestrzen na argumenty)
- **Za duzo:** >100% = RED FLAG (formularz obetnie tekst!)
- **Idealne:** sekcje Impact na 97-99% (tu punkty za szczegoly)
- **Sekcje summary (500 zn.):** 90-100% — kazde slowo na wage zlota

**Limity KA210:**
- D.1-D.6: po 3000 znakow
- O.1-O.3: po 1000 znakow (pola) + 1x 3000 znakow
- C.1-C.4: po 3000 znakow
- A.x (aktywnosci): 2000/4000 znakow per pole
- I.1-I.3: po 3000 znakow
- S.1-S.3: po 500 znakow

**Naprawa:** Jesli <85% — dodaj dane, przyklady, nazwy. Jesli >100% — usun powtorzenia, skroc przymiotniki, zamien zdania na bullet-pointy.

---

## 5. Spojnosc wewnetrzna (Internal Consistency)

**Cel:** Wykrycie niespojnosci miedzy sekcjami — czesty problem wnioskow pisanych fragmentarycznie.

**Metoda:** Sprawdz nastepujace elementy CROSS-SEKCYJNIE:
- Liczby uczestnikow identyczne w D.2, A.x, I.1, S.x
- Nazwy partnerow identyczne we wszystkich sekcjach (nazwa, kraj)
- Akronim projektu konsekwentny
- Daty/timeline zgodne miedzy harmonogramem a opisami aktywnosci
- Budzet per aktywnosc = lump sum lacznie
- Kraje partnerskie spojne w summary, opisach, rekrutacji
- Cele z D.1 odwzorowane w I.1 (ewaluacja mierzy te same cele)

**Prog:** Jakakolwiek niespojnosc liczbowa = RED FLAG. Niespojnosc nazewnicza = YELLOW FLAG.

**Naprawa:** Stworz "tablice spojnosci" — jedna tabele z kluczowymi liczbami/nazwami i weryfikuj kazda sekcje pod jej katem.

---

## 6. Roznorodnosc otwarc sekcji (Section Opening Variety)

**Cel:** Unikniecie monotonnych otwarc sekcji — ludzie nie zaczynaja kazdego akapitu tak samo.

**Metoda:** Przeczytaj PIERWSZY wyraz kazdego akapitu/sekcji. Sprawdz:
- Ile otwarc zaczyna sie od "The" / "This" / "Our"
- Ile otwarc zaczyna sie od tego samego wzorca (np. "The project will...")
- Ile otwarc uzywa zdania z podmiotem "We"

**Prog:** 3+ sekcje zaczynajace sie tym samym slowem = RED FLAG. 50%+ otwarc z "The/This/Our" = YELLOW FLAG.

**Naprawa:** Warianty otwarc:
- Liczba: "63% mlodziezy 18-25..."
- Pytanie: "Jak mlodzi ludzie radza sobie z dezinformacja?"
- Cytat: "Brak narzedzi do dialogu — to problem nr 1 (uczestnik GFPS, 2024)"
- Kontrast: "Podczas gdy poziom EU... w Polsce sytuacja jest inna"
- Problem: "Polaryzacja polityczna w Europie osiagnela rekordowy poziom"
- Nazwa wlasna: "Eurobarometer 2024 pokazuje, ze..."

---

## 7. Proporcja strony biernej (Passive Voice Ratio)

**Cel:** Nadmiar strony biernej = sygnatura AI i slabego pisarstwa grantowego.

**Metoda:** Identyfikuj konstrukcje bierne:
- EN: "is/are/was/were/been/being + past participle" (np. "will be organized", "was designed")
- PL: "zostanie zrealizowany", "bedzie prowadzony", "sa realizowane"
- Policz: (zdania bierne / wszystkie zdania) x 100%

**Prog:** >30% zdan biernych = RED FLAG. 20-30% = YELLOW FLAG. <20% = OK.

**Naprawa:** Zamien bierne na czynne z podmiotem:
- "Activities will be organized" → "GFPS zorganizuje 3 warsztaty w Krakowie"
- "Results will be disseminated" → "Koordynator opublikuje toolkit na EPALE do M12"
- "Participants will be trained" → "30 mlodych liderow przejdzie szkolenie z fact-checkingu"

---

## 8. Rozklad dlugosci zdan (Sentence Length Distribution)

**Cel:** Naturalny tekst ma roznorodne dlugosci zdan. AI generuje jednolite zdania.

**Metoda:** Policz slowa w kazdym zdaniu. Podziel na kategorie:
- Krotkie: 1-10 slow
- Srednie: 11-20 slow
- Dlugie: 21-30 slow
- Bardzo dlugie: 31+ slow

**Prog:** Mniej niz 3 z 4 kategorii obecnych = RED FLAG. Dominacja jednej kategorii (>60%) = YELLOW FLAG.

**Naprawa:**
- Wstaw krotkie zdania po dlugich (efekt kontrastu): "Skutek? Polaryzacja rosnie."
- Rozbij bardzo dlugie zdania na 2 srednie
- Uzyj 1-2 jednozdaniowych akapitow w calym wniosku (emfaza)
- Celowo wstaw 1-2 zdania zlozonosc (30+ slow) z wieloma podrzednymi — to ludzki styl

---

## 9. Wynik specyficznosci (Specificity Score)

**Cel:** Konkretne liczby, nazwy, daty = wiarygodnosc. Ich brak = generycznosc typowa dla AI.

**Metoda:** W kazdym akapicie >3 zdan policz:
- Liczby (63%, 30 osob, 2024, 12 miesiecy)
- Nazwy wlasne (GFPS, Eurobarometer, Krakow, SALTO-YOUTH)
- Daty (M6, marzec 2027, do konca 2026)
- Jednostki (EUR, osoby, godziny, strony)

**Prog:** <1 element specyficzny per akapit >3 zdan = RED FLAG. 1-2 = YELLOW FLAG. 3+ = OK.

**Naprawa:**
- Kazdy akapit >3 zdan musi miec min. 1 liczbe + 1 nazwe wlasna
- Sekcje Impact: min. 2 liczby per akapit (wskazniki!)
- Sekcje Relevance: min. 1 zrodlo danych z nazwa per akapit
- Sekcje Activities: daty, N uczestnikow, nazwa metody NFE

---

## Procedura skanowania

Kolejnosc sprawdzen:
1. **Check 1** (zakazane slowa) — najszybszy, natychmiastowe poprawki
2. **Check 4** (limity znakow) — formalna zgodnos c
3. **Check 5** (spojnosc) — krytyczne bledy logiczne
4. **Check 9** (specyficznosc) — najczestszy problem
5. **Check 7** (strona bierna) — latwia naprawa
6. **Check 2** (powtarzalnosc) — wymaga refaktoryzacji
7. **Check 6** (otwarcia sekcji) — szybka poprawka
8. **Check 8** (dlugosci zdan) — stylistyka
9. **Check 3** (slownictwo) — najsubtelniejszy

**Raportowanie:** Dla kazdego sprawdzenia podaj: PASS/YELLOW/RED, konkretne przyklady z wniosku, sugestie naprawy z przykladowym tekstem.
