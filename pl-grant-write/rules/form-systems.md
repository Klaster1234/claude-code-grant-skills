# Form Systems — Polish Grant Submission Platforms

## Witkac (NOWEFIO, FIO, PROO, ROHiS, NOWE Kompetencje)

### Platform: witkac.pl
- Login: konto organizacji (KRS-based), mozliwe wiele kont na organizacje
- Forma: formularz online z automatycznym zapisem co 5 minut
- Zapis roboczy: tak, mozna wracac i edytowac do momentu zlozenia

### Struktura sekcji NOWEFIO
1. Dane organizacji (autouzupelniane z KRS)
2. Opis problemu i uzasadnienie (limit: 3000 znakow ze spacjami)
3. Cele i rezultaty (limit: 2000 znakow)
4. Dzialania projektowe (limit: 4000 znakow per dzialanie)
5. Harmonogram (tabela miesiac-po-miesiac)
6. Budzet szczegolowy (kategorie: osobowe, rzeczowe, uslugi, inne)
7. Zasoby kadrowe i partnerzy (limit: 2000 znakow)
8. Monitoring i ewaluacja (limit: 1500 znakow)

### Typowe bledy Witkac
- Przekroczenie limitow znakow — system obcina tekst bez ostrzezenia
- Brak zapisania przed timeout sesji (30 min)
- Niespojnosc miedzy budzet a opisem dzialan
- Wklejanie tekstu z Worda — formatowanie HTML psuje formularz
- Brak podpisow elektronicznych przy zalaczniku — tylko PDF z podpisem

### Zalaczniki wymagane
- Statut organizacji (PDF)
- Sprawozdanie finansowe za ostatni rok
- Oswiadczenie o niezaleganiu ZUS/US
- KRS lub rownowazny wpis

---

## LSI 2021 (FESL — Fundusze Europejskie dla Slaskiego)

### Platform: lsi2021.slaskie.pl
- Login: profil zaufany lub podpis kwalifikowany
- Forma: WOD (Wniosek o Dofinansowanie) — wielosekcyjny formularz
- Zapis: automatyczny per sekcja, wersjonowanie

### Struktura WOD (Dzialanie 7.2 Aktywna integracja)
- **A. Informacje ogolne**: A1 Dane wnioskodawcy, A2 Dane partnera
- **B. Opis projektu**: B.2 Cel projektu, B.5 Wskazniki, B.7 Kryteria
- **C. Grupy docelowe**: C.1 Opis GD, C.2 Rekrutacja, C.3 Bariery
- **D. Potencjal**: D.1 Doswiadczenie, D.1.5.A Biuro projektu, D.3 Ryzyka, D.4 Partnerstwo, D.5 Zasady horyzontalne
- **E. Zakres rzeczowy**: E.1.1 Zadania, E.2 Trwalosc
- **F. Budzet**: F.1 Szczegolowy, F.2 Koszty posrednie (max 25%), F.3 Zrodla finansowania

### Zalaczniki WOD
- Budzet szczegolowy (arkusz Excel wg wzoru IZ)
- Harmonogram realizacji projektu
- Oswiadczenia wnioskodawcy i partnera
- Analiza rownosciowa (jesli dotyczy)
- Dokumenty potwierdzajace potencjal (referencje, CV kadry)

### Kryteria oceny FESL 7.2
- Formalne: podmiot uprawniony, zgodnosc z regulaminem, poprawnosc WOD
- Merytoryczne 0/1: cel SMART, adekwatnosc wskaznikow, zgodnosc z SZOP
- Merytoryczne punktowe: jakosc diagnozy (0-15), adekwatnosc GD (0-10), potencjal (0-15), budzet (0-10)
- Horyzontalne: rownosc szans, Konwencja ONZ, zrownowazony rozwoj, pomoc de minimis
- Dostepu: min 5% ZAZ na otwarty rynek, standardy CIS/KIS, ISR dla kazdego uczestnika

### Typowe bledy LSI
- Brak spojnosci miedzy wskaznikami (B.5) a zadaniami (E.1.1)
- Nieodpowiedni typ wskaznika do typu projektu (SZOP)
- Przekroczenie limitu kosztow posrednich (25%)
- Brak odniesienia do Standardow reintegracji w opisie dzialan
- Niezgodnosc budzetu Excel z budzet sekcja F w WOD

---

## SOWA EFS+ (FERS — Fundusze Europejskie dla Rozwoju Spolecznego)

### Platform: sowa2021.efs.gov.pl
- Login: profil zaufany, integracja z CST2021
- Forma: modulowy formularz, sekcje odpowiadaja modulom CST

### Struktura SOWA
- Modul I: Informacje ogolne o projekcie
- Modul II: Wnioskodawca i partnerzy
- Modul III: Opis projektu (diagnoza, cel, GD)
- Modul IV: Zadania merytoryczne (z harmonogramem i wskaznikami per zadanie)
- Modul V: Budzet (kategorie kosztow powiazane z zadaniami)
- Modul VI: Potencjal i doswiadczenie
- Modul VII: Zasady horyzontalne i dodatkowe kryteria

### Integracja CST2021
- Dane uczestnikow raportowane bezposrednio do CST
- PESEL-based verification — kazdy uczestnik musi miec zweryfikowany PESEL
- Wnioski o platnosc skladane przez SL2021/SL2025

### Typowe bledy SOWA
- Niespojnosc miedzy modulami III i IV (opis vs zadania)
- Brak powiazania wskaznikow per zadanie w module IV
- Nieprawidlowe przypisanie kosztow do kategorii w module V
- Brak CST-kompatybilnych danych w opisie monitoringu

---

## System raportowania: SL2021 / SL2025

### Zastosowanie
- Wnioski o platnosc (zaliczkowe, posrednie, koncowy)
- Raporty z postepow (kwartalnie)
- Dane uczestnikow (formularz PEFS-like w CST)
- Zmiany w projekcie (aneksy do umowy)

### Kluczowe terminy raportowania
- Wniosek o platnosc: do 10 dnia po zakonczeniu okresu rozliczeniowego
- Raport kwartalny: do 15 dnia po zakonczeniu kwartalu
- Dane uczestnikow: aktualizacja w ciagu 5 dni roboczych od zmiany statusu

---

## Generator wnioskow NIW-CRSO

### Platform: generator.niw.gov.pl
- Programy: NOWEFIO, PROO, ROHiS, Korpus Solidarnosci
- Format: online form z eksportem do PDF
- Podpis: profil zaufany lub podpis kwalifikowany
- Specyfika: limity znakow rozne per program i per edycja (sprawdzac regulamin!)
