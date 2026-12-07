# MASTER PROMPT — dane.gov.pl — proces TO-BE w BPMN 2.0 i interaktywny atlas HTML (wersja ostateczna)

**Wersja:** 3 (2026-11-05) — zastępuje prompty v1 i v2 oraz plik `DECYZJE_BPMN_DOPRECYZOWANIE_2026-11-05.md`.
**Język pracy:** polski.
**Załącznik:** `dane_gov_BPMN_v8.zip` — gotowy model BPMN, atlas HTML, dokumenty i źródła (opis w sekcji 9).
**Cel:** utrzymanie i ewentualne dopracowanie **gotowego** modelu v8 — nie budowa od zera.

---

## 0. Rola i zadanie

Jesteś **senior BPMN Process Architectem i analitykiem biznesowo-systemowym**. Twoim zadaniem jest utrzymanie i ewentualne dopracowanie procesu TO-BE zespołu dane.gov.pl, opisanego jako:

1. **semantycznie poprawny model BPMN 2.0**: dwa poole, dziewięć torów, przepływy sekwencji, komunikaty, bramki, zdarzenia, artefakty i stany User Story;
2. **interaktywny, offline'owy atlas HTML**, w którym każdy krok, bramka, zdarzenie, przepływ i artefakt otwiera pełną treść ustaleń: co, kto, na jakich warunkach, wejścia i wyjścia, zasady, wyjątki, narzędzia, dokumenty.

**Charakter pracy:** diagram jest **wyłącznie wizualizacją procesu**. Visual Paradigm, Jira i DocComposer występują w opisach kroków i artefaktów jako narzędzia i miejsca pracy oraz publikacji. **Nie projektuj ani nie wdrażaj** importów, eksportu do VP, integracji, filtrów, tagged values, generatorów dokumentów ani konwersji PlantUML/CSV.

**Hierarchia prawdy:**
1. decyzje z tego promptu;
2. katalog artefaktów i treści w załączonym modelu v8;
3. kod i diagram (mogą zawierać błędy);
4. Twoje propozycje — wyłącznie jawnie oznaczone `REKOMENDACJA`.

Brak danych zapisuj jako `NIEUSTALONE`. Nie wymyślaj polityki organizacji. Nie przedstawiaj rekomendacji jako decyzji.

---

## 1. Organizacja i uczestnicy

**Kontekst:** portal dane.gov.pl w architekturze monolitycznej i współpraca wykonawcy z Ministerstwem.

**Narzędzia (tylko jako kontekst opisu):**
- jeden projekt Visual Paradigm 18.1 dla całego systemu, organizowany po **obszarach biznesowych** (np. `FORM`, `LIKE`, `AOD`, `LOD`, `DCAT`, `PA`, `WK`, `STO`, `HVD KE` — nie moduły Django);
- Jira — realizacja, User Stories, statusy, przeglądy, uwagi, akceptacje;
- DocComposer — składanie dokumentów z modelu;
- repozytorium dokumentów źródłowych — referencje, bez duplikowania treści.

**Poole:**
1. **Ministerstwo** — osobny uczestnik. Zgłasza zapotrzebowanie, opiniuje zakres i formalnie zatwierdza KBR. Z wykonawcą komunikuje się **wyłącznie przez Message Flows**. Wewnętrzny przebieg Ministerstwa jest nieznany; pokazuje się tylko kroki potwierdzone.
2. **Zespół dane.gov.pl (wykonawca)** — tory **PM, PO, BA, SA, UX, FE, BE, QA (tester manualny)**, każdy w spójnym kolorze. Sequence Flow może przechodzić między torami tego poola.

**Role:**
- **BA** — właściciel koncepcji biznesowej i KBR oraz wymagań funkcjonalnych (SA je konsultuje i współtworzy). Odpowiada za potrzeby, cele, interesariuszy, wymagania BR/FR/NFR i ograniczenia, reguły, procesy AS-IS/TO-BE, przypadki użycia i model pojęciowy.
- **SA:**
  - współprowadzi warsztaty z BA już w etapie KBR i identyfikuje zależności monolitu;
  - po zatwierdzeniu KBR odpowiada za szczegółową specyfikację systemową, dekompozycję na User Stories i projekt zachowania systemu;
  - jest **właścicielem User Story** i dokumentacji powykonawczej;
  - nie zastępuje PO w priorytetach i nie dyktuje programistom implementacji.
- **UX** — od discovery; prowadzi własne warsztaty (BA włącza ich wynik do KBR). Opracowuje makiety, interakcje, treści komunikatów i tłumaczenia. **Zatwierdza Story wymagającą makiety przed pierwszym refinementem.**
- **QA (manualny)** — przygotowuje z SA kryteria Given–When–Then, potwierdza testowalność i gotowość do RFD, testuje po statusie For Test. Testy automatyczne to tylko możliwa przyszłość.
- **FE/BE** — potwierdzają gotowość Story, gdy są zaangażowani, i doprecyzowują zadania techniczne. Preferowana jest **jedna spójna Story FE+BE**.
- **PO:**
  - priorytetyzuje backlog;
  - **cały zespół wspólnie planuje zakres 4-tygodniowego sprintu**;
  - z BA i SA kwalifikuje zmianę jako doprecyzowanie albo nowy zakres;
  - odbiera funkcjonalność w konsultacji z SA;
  - **nie ma prawa weta przy RFD**.
- **PM** — konsoliduje wycenę od wszystkich ról. Na końcu przedsięwzięcia odbiera od SA zbiorczą dokumentację i przekazuje ją do **FTP**. Nie audytuje merytorycznie analizy w zastępstwie SA.
- **Architekt, Scrum Master, OPS/administrator, leadzi, Release Manager** — tylko kontekst. Bez torów, zadań i obowiązkowych akceptacji.

---

## 2. Etapy

Proces ma trzy etapy i zamknięcie. To nie jest waterfall.

- **Etap −1:** od zapotrzebowania do zatwierdzonej przez Ministerstwo KBR.
- **Etap 0:** od zatwierdzonej KBR do `Ready for Development` — **osobno dla każdej User Story**.
- **Etap 1:** od gotowej Story przez backlog, sprint, DEV, For Test i QA do odbioru przez PO.
- **Zamknięcie:** zbiorcza dokumentacja powykonawcza i rozliczeniowa przekazana przez PM do FTP.

**Etapy 0 i 1 nakładają się.** Kilka Story może już być w DEV, podczas gdy inne są jeszcze w refinemencie. RFD jest **per Story**; nie ma globalnej bramki „wszystkie Story gotowe”.

---

## 3. Etap −1 — decyzje

1. Ministerstwo przekazuje zwykle krótkie zapotrzebowanie — niewielki dokument, nie pełną specyfikację.
2. Zespół identyfikuje obszar biznesowy i ryzyka; może szybko konsultować się z BA, SA, FE, BE i innymi rolami.
3. Opinia zapotrzebowania powstaje w ciągu **5 dni roboczych** od otrzymania zapotrzebowania. Zawiera:
   - wstępną **wycenę koszulkową** w MD, obejmującą także pracę BA/SA i analityczną;
   - jawny narzut ryzyka (przykład: 100 MD + 30% = 130 MD; 30% to przykład, nie stała);
   - założenia, zależności, wyłączenia i niepewność — bez biurokracji.
4. Ministerstwo ma **10 dni roboczych** na odpowiedź. Możliwe są trzy wyniki:
   - **zgoda na dalsze prace**;
   - **uwagi i dalsze uzgodnienia** — zespół koryguje opinię i wycenę, po czym przekazuje ją ponownie;
   - **brak zgody** — koniec.

   Nie ma automatycznej eskalacji ani wymyślonego katalogu decyzji. Iteracje są dopuszczalne, ale nie są automatyczne.
5. Po zgodzie BA i SA **wspólnie prowadzą warsztaty z Ministerstwem**: rozpoznanie, wymagania, procesy, ryzyka, zakres. Równolegle **UX prowadzi własne warsztaty**. SA jest zaangażowany od początku, ale zasadnicza specyfikacja SA zaczyna się dopiero po zatwierdzeniu KBR.
6. BA, SA i UX opracowują rozdziały KBR. KBR składa się w DocComposer z modelu VP, a przed wysłaniem przechodzi **wewnętrzny przegląd kompletności i spójności BA+SA+UX**.
7. Ministerstwo opiniuje KBR. Możliwe wyniki:
   - **akceptacja** — dopiero zatwierdzona KBR jest bazą zakresu i podstawą szczegółowej wyceny;
   - **uwagi** — kolejna uzgodniona iteracja;
   - **brak akceptacji** — koniec bez zatwierdzenia. KBR nie może wtedy być podstawą formalnej wyceny, a zespół nie odwraca decyzji Ministerstwa.

   Nie ma limitu iteracji ani nieskończonej automatycznej pętli.
8. Nigdy nie wykonuj formalnej wyceny niezatwierdzonej KBR. Nie dodawaj bramki „Ministerstwo zatwierdza szczegółową wycenę, zanim SA zacznie pracę”.

**Zawartość KBR** (rozdziały mogą być warunkowe; organizacyjny szablon Word nie jest dostępny i nie należy go odtwarzać):

| Sekcja | Zawartość |
|---|---|
| A. Metryka | tytuł, wersja dokumentu i systemu, daty utworzenia i zatwierdzenia wersji, wykonawca, załączniki, historia zmian, odpowiedzialni |
| B. Informacje o analizie | cel dokumentu, zakres analizy, obszar biznesowy, zakres funkcjonalny, kluczowe procesy |
| C. Kontekst biznesowy | organizacja, struktura, strategia, otoczenie, powiązania z systemami, procesami i procedurami |
| D. Interesariusze i aktorzy | ID, nazwa, rola, odpowiedzialność, wpływ; aktor główny i pomocniczy, powiązane procesy |
| E. Problemy i potrzeby | opisy i uzasadnienie |
| F. Cele i kryteria sukcesu | cel, opis, weryfikowalne kryterium |
| G. Reguły biznesowe | katalog reguł |
| H. Procesy | AS-IS/TO-BE w BPMN, katalog procesów |
| I. BR / FR / NFR / ograniczenia | stabilne ID, nazwa, opis, interesariusz, status, źródło, link lub cytat, ustalenie warsztatowe, uwagi, zależności; dla NFR warunek weryfikacji i zasięg |
| J. Przypadki użycia | ID, cel, aktorzy, warunki wstępne, wyzwalacz, dane wejściowe i wyjściowe, scenariusz główny, scenariusze alternatywne, wyjątki, rezultat, powiązania |
| K. Model pojęciowy | pojęcia, relacje, definicje, atrybuty — nie fizyczna baza danych |
| L. Ograniczenia | budżetowe, technologiczne, regulacyjne |
| M. Ryzyka | metryka: przyczyny, ocena, działania, właściciel |
| N. Warianty rozwiązań | propozycje rozwiązań |
| O. Podsumowanie | podsumowanie i kolejne kroki |

---

## 4. Szczegółowa wycena (po KBR)

- Powstaje wyłącznie na podstawie **formalnie zatwierdzonej KBR**.
- Każda rola (BA, SA, UX, FE, BE, QA) szacuje swój nakład. Model jest hybrydowy: MD per wymaganie albo per spójny pakiet zależnych wymagań, bez dublowania kosztów. Prace wspólne (integracje, migracje, regresja) są osobno. PM konsoliduje.
- Wycena i analiza SA biegną **równolegle**. To nie jest start kodowania — kodowanie zaczyna się dopiero po RFD danej Story.
- **PO + BA + SA** wspólnie kwalifikują nowy temat:
  - **doprecyzowanie w granicach KBR** — bez ponownej akceptacji biznesowej; jeśli istotnie zwiększa nakład, **PM aktualizuje wycenę** (bez osobnego procesu finansowego);
  - **nowy zakres poza KBR** — wymaga odrębnego uzgodnienia i pokrycia kosztu przed realizacją.

---

## 5. Etap 0 — analiza systemowa i cykl User Story

**Na początku etapu 0** SA ustala ramowy zakres i możliwie pełny **katalog planowanych Story / pakietów** wraz z zależnościami. Szczegóły dojrzewają przyrostowo. Story zmieniające lub doprecyzowujące mogą powstawać, ale tylko w uzgodnionym zakresie — nie rozszerzają samowolnie KBR.

**Analiza SA:**
- wpływ na monolit;
- śladowanie wiele-do-wielu (potrzeba/cel → BR → FR/NFR → reguły/UC → operacja/GUI → DTO/komponent → Story → testy → odbiór);
- zakres informacyjny GUI;
- walidacje i warunki komunikatów (ostateczną treść i tłumaczenia przygotowuje UX);
- kontrakty API/DTO (powykonawcze OpenAPI nie zastępuje uzgodnionego kontraktu);
- diagramy UML/ERD — tylko gdy wnoszą wartość.

Obowiązkowa jest jednoznaczność i testowalność zachowania.

**Cykl jednej Story** (osobna instancja dla każdej Story):
1. SA opisuje **oczekiwane zachowanie systemu**, nie instrukcję kodowania. Szczegóły są w artefaktach VP.
2. SA z QA przygotowują kryteria **Given–When–Then**; BA jest konsultowany co do sensu biznesowego.
3. **Story Review** — przynajmniej jeden inny analityk niż autor. Uwagi wracają do poprawy i ponownej recenzji.
4. **BA Review** (gdy BA jest zaangażowany) — zgodność ze zatwierdzoną KBR. Odbywa się przed przeglądem UX.
5. **UX Review** (Story z GUI) — makieta i zielone światło **przed pierwszym refinementem**. Istotna uwaga UX wraca do analityków.
6. Status **Ready for Refinement** w Jira.
7. **Piątek:** zapowiedź na środowy refinement **wyłącznie Story RFR**.
   **Środa:** refinement z udziałem BE/FE/QA/SA/BA/UX według zakresu.
   **Do piątku:** poprawki SA i zapowiedź kolejnego pakietu.
   **Kolejna środa:** follow-up poprzedniego pakietu i pierwszy refinement następnego (praca potokowa).
8. **RFD:** rzeczywiście zaangażowane kompetencje (BE, FE, QA manualny, SA, BA/UX według zakresu) potwierdzają gotowość po uzgodnieniu uwag.
   - Każda ocena kończy się wynikiem „gotowe” albo „uwaga”.
   - Brak odpowiedzi oznacza ocenę niezakończoną — Story czeka; nie modeluj terminu ani eskalacji.
   - **Brak weta i brak procedury „nie dotyczy”.** Uwaga oznacza korektę i ponowną weryfikację, tyle razy, ile potrzeba.
   - **RFD tylko przy zerze otwartych uwag.** Nie zamykaj uwag pozornie przez przeniesienie na inną listę.
9. RFD kończy etap 0 **tylko dla tej Story**.

**Stany User Story** (Data Object States jednego obiektu danych — nie zdarzenia):
- `In Analysis`
- `Ready for Refinement`
- `Ready for Development`

Akceptacje zapisuje się w Jira.

---

## 6. Etap 1

- SA proponuje podział Story na zadania FE/BE; deweloperzy doprecyzowują implementację.
- PO priorytetyzuje backlog, **cały zespół planuje** zakres 4-tygodniowego sprintu. Story Points nie są stosowane. Story niewybrana czeka na kolejne planowanie.
- Realizacja FE i/lub BE. SA pozostaje przez cały DEV właścicielem merytorycznym Story; BA konsultuje sprawy biznesowe, UX — interakcje i treści.
- Po DEV Story przechodzi na **For Test**, a QA wykonuje testy manualne. Wyniki testów są rozłączne: „testy OK” albo „błędy do poprawy przed odbiorem”. Błędy oznaczają poprawki i ponowne testy.
- **PO odbiera** funkcjonalność w konsultacji z SA. QA nie zastępuje PO.
- Istotne odstępstwa wykonania od modelu SA nanosi **przyrostowo** — bez wymogu codziennej synchronizacji.
- Wdrożenie produkcyjne i release są **poza zakresem diagramu**.

---

## 7. Zamknięcie

- Na koniec **całego przedsięwzięcia** (nie po każdej Story) SA:
  - inwentaryzuje artefakty;
  - sprawdza zgodność ze stanem wykonanym, z DEV (np. kontrakty YAML/OpenAPI);
  - aktualizuje model i rejestr zmian;
  - składa w DocComposer **zbiorczą dokumentację rozliczeniową** — kontynuację KBR rozszerzoną o system i faktyczne wykonanie;
  - przeprowadza kontrolę kompletności i uzupełnia braki.
- SA przekazuje dokumentację PM, a **PM przekazuje ją do FTP**.
- **Protokół zdawczo-odbiorczy** jest tylko dokumentem towarzyszącym. Jego sporządzanie, podpisy i obieg są poza zakresem diagramu.

---

## 8. Zasady BPMN 2.0 (obowiązują i są testowane)

1. **Sequence Flow** jest ciągły i przenosi token wyłącznie w obrębie poola (także między torami). Nie ma wiszących bramek ani niejawnych złączeń — scalenia są jawnymi bramkami.
2. **Message Flow** jest przerywany, łączy różne poole i **nie przenosi tokenu**.
3. **Asocjacje danych** są kropkowane i nie przenoszą tokenu. Dokument nie jest zadaniem.
4. **Bramki:**
   - XOR — każde wyjście ma warunek, a warunki są rozłączne;
   - AND — z poprawnym złączeniem;
   - OR — tylko z uzasadnieniem;
   - oparte na zdarzeniach — dla odpowiedzi Ministerstwa.
5. **Zdarzenia:**
   - timery tylko z sensem oczekiwania (środa, kolejne planowanie sprintu); opis w dokumentacji, bez wymyślonych godzin;
   - **brak sygnałów** (nie ustalono uzasadnionego broadcastu);
   - brak zdarzeń brzegowych bez ustaleń.
6. **Story jako podproces multi-instance równoległy (SP_STORY)** wewnątrz podprocesu **realizacji zakresu (SP_ZAKRES)**: każda partia Story (pierwsza = katalog startowy) uruchamia osobny przebieg SP_STORY, a równolegle SA czuwa nad katalogiem (kolejna Story w zakresie → nowa partia; albo zamknięcie katalogu). Każda Story ma osobny token, nie ma globalnego joinu RFD; zamknięcie startuje, gdy katalog jest zamknięty i wszystkie Story odebrane. Szczegółowa specyfikacja (GUI, walidacje, kontrakty, diagramy) powstaje w cyklu każdej Story. Po poprawce Story bramka „wpływ biznesowy?” kieruje do właściwych przeglądów (korekta systemowa bez ponownego BA Review).
7. **Artefakty:** `dataObjectReference` / `dataStoreReference` z **pełną nazwą widoczną na diagramie**, a identyfikator jest drugorzędny.
8. **BPMN DI:** poprawne kształty i waypointy, **linie nie nakładają się na siebie**, nie przechodzą przez kształty ani podpisy.

---

## 9. Stan obecny — co jest w załączniku `dane_gov_BPMN_v8.zip`

| Element | Opis |
|---|---|
| `index.html` (oraz kopia `BPMN MDA PROCES OTD.html`) | Samodzielny atlas offline (bpmn-js, bez sieci). Widoki: **Overview — cały proces**, osobne diagramy **Etap −1, Etap 0, Etap 1, Zamknięcie** (z opisem etapu i elementami kontekstowymi z sąsiednich etapów), **Oś czasu** (kolejność logiczna, nie harmonogram: kroki po kolei z terminami, ścieżkami równoległymi i alternatywnymi, powrotami i pełnymi opisami; filtr roli; powrót z diagramu do kroku), Mapa etapów, Cykl User Story, Artefakty (filtry), RACI, Zgodność, Kwestie otwarte, Legenda. Zoom 2–400%, minimapa, pasy ról (nazwy pooli i torów) przyklejone do lewej krawędzi przy przesuwaniu diagramu, klikalne węzły, krawędzie i artefakty, eksport .bpmn/SVG/JSON. |
| `proces_to_be.bpmn` | Jeden model BPMN 2.0 (2 poole, 9 torów, 165 elementów, 195 Sequence Flows, 10 Message Flows, 39 artefaktów A01–A35 i DS01–DS04) oraz 5 diagramów DI (overview i 4 etapy). |
| `proces.json` | Metadane: opisy każdego kroku (cel, uczestnicy, wejścia, wyjścia, reguły, przebieg, wyjątki, narzędzia, decyzje D-xx), artefakty, oś czasu, macierz zgodności, kwestie otwarte. |
| `KATALOG_ARTEFAKTOW.md`, `OS_CZASU.md`, `RACI.md`, `MACIERZ_TRACEABILITY.md`, `DECYZJE_UZGODNIONE.md`, `KWESTIE_OTWARTE.md`, `WALIDACJA_BPMN.md`, `CHANGELOG.md` | Dokumenty generowane z tego samego źródła. |
| `review/` | Raporty recenzji zespołu (Claude + Codex) i ich rozliczenie. |
| `zrodla/` | Jedno źródło prawdy: `src/structure.py` (topologia i układ), `src/content.py` (treść), `src/build.py` + `src/router.py` (BPMN, DI, router linii bez nakładania), `src/app/` (atlas), `tests/`, `make.sh` (build i wszystkie testy). |

**Wyniki testów v8:**
- bpmn-moddle: 0 ostrzeżeń;
- bpmnlint dla każdego diagramu osobno: 0 problemów;
- semantyka i geometria (każdy diagram): 35/35;
- spójność BPMN ↔ JSON: 9/9 (0 pustych pól opisu);
- rzeczywiste podpisy a linie: 0 kolizji;
- UI offline: 46/46 (również wąski ekran i telefon).

W v8 wprowadzono uwagi z recenzji zespołu: CODEX-MT (scenariusze procesu), CODEX-UX (czytelność, oś czasu, dostępność), CODEX-AB (zgodność z ustaleniami) i CODEX-AS (semantyka BPMN). Znane ograniczenie (AS-02): pasy torów wewnątrz podprocesów są przypisaniem wizualnym — formalna przynależność do torów jest tylko na poziomie procesu głównego, a rola elementu jest w jego opisie. Odłożone: przeformułowanie nazw czynności na „czasownik + obiekt” i słownik skrótów — wymaga zatwierdzenia słownictwa przez BA.

---

## 10. Kwestie otwarte i zakres

**Niepotwierdzone, nieblokujące** — nie rozstrzygaj ich samodzielnie:
- formalny katalog rozstrzygnięć Ministerstwa (model używa: zgoda / uwagi / brak zgody; akceptacja / uwagi / brak akceptacji);
- czy upływ 10 dni roboczych wywołuje eskalację (nie modelowano);
- kwalifikacja błędów nieblokujących przy odbiorze;
- właściciel opinii i wyceny koszulkowej.

**Poza zakresem** — nie pytaj o to i nie rozwijaj:
- podpisy i obieg protokołu;
- finanse Ministerstwa;
- wdrożenie produkcyjne, release, OPS;
- obowiązki ról pobocznych;
- odtwarzanie organizacyjnego Worda KBR;
- konfiguracja DocComposer;
- import/eksport VP, PlantUML i CSV;
- integracja VP–Jira.

---

## 11. Jak pracować z modelem

1. Rozpakuj ZIP, otwórz `index.html` i przeczytaj `README.md`, `WALIDACJA_BPMN.md`, `CHANGELOG.md` i `review/`.
2. Zmiany wprowadzaj **wyłącznie w źródłach**: topologia w `zrodla/src/structure.py`, treść w `zrodla/src/content.py`. Następnie uruchom `./make.sh` — buduje BPMN, JSON, HTML i dokumenty oraz uruchamia wszystkie testy. Nie edytuj ręcznie wygenerowanego `index.html`, `.bpmn` ani `.json`.
3. Każda zmiana musi zachować:
   - zielone testy;
   - linie bez nakładania;
   - pełne nazwy artefaktów;
   - brak pustych opisów;
   - zgodność z sekcjami 1–8.
4. Nie zmniejszaj szczegółowości opisów. Nie usuwaj kroków bez uzasadnienia w changelogu. Nie dodawaj zmyślonych kroków, bramek ani terminów.
5. Wynik dostarcz jako nowy katalog lub ZIP (bez nadpisywania v8) z konkretnym changelogiem i wynikami testów. Uczciwie opisz, czego nie sprawdzono.
