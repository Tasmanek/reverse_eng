Przeprowadź analizę biznesowo-techniczną blokowania publikacji zasobów w portalu OTD po automatycznej ocenie stopnia otwartości. Celem jest wybór rozwiązania, które skutecznie uniemożliwia publikację niedopuszczonego materiału, pozwala dostawcy zareagować przed terminem publikacji i ma uzasadniony koszt wdrożenia w istniejącym monolicie.

## Kontekst i warianty wejściowe

Proces obejmuje ręczne dodanie zasobu w Panelu Admina oraz import zasobów ze źródeł skonfigurowanych w panelu. Dla ręcznego dodawania rozważamy wstępny filtr przy zapisie formularza, oparty na rozszerzeniu i MIME wykrytym z zawartości. Ostateczna decyzja ma zapaść po automatycznym przetworzeniu zasobu i ocenie stopnia otwartości. Dostawca może mieć obowiązek publikacji raz na dobę, więc ważny jest czas od zgłoszenia do decyzji oraz czas na poprawę.

Porównaj co najmniej trzy warianty.

A. Po potwierdzonym negatywnym wyniku użyj istniejącego mechanizmu logicznego usunięcia permanentnego i poinformuj dostawcę o odrzuceniu.

B. Wprowadź nowy status zasobu lub odrębny obiekt roboczy, który pozwala poprawić plik lub źródło i ponownie uruchomić ocenę. Jeśli nowy status i odrębny obiekt mają różne zależności oraz koszt, oceń je osobno.

C. Wykorzystaj istniejący szkic i dodaj osobny stan kwalifikacji oraz ograniczoną akcję „Podmień plik i sprawdź ponownie”. Oceń, czy ten wariant rzeczywiście ogranicza zakres zmian w porównaniu z nowym statusem.

Zaproponuj dodatkowy wariant tylko wtedy, gdy daje konkretną przewagę dla OTD. Rozważ również etapowanie wdrożenia, jeżeli pierwsza wersja może samodzielnie spełnić warunek bezpieczeństwa publikacji.

## Metoda analizy

1. Ustal wersję analizowanego kodu. Prześledź rzeczywiste ścieżki ręcznego dodania, w tym formularz osadzony w zbiorze, oraz importu CKAN i XML. Dla każdej pokaż moment zapisu rekordu, zlecenia walidacji, wyliczenia i zapisu wyniku, ewentualnej konwersji oraz pierwszej publicznej dostępności. Sprawdź również ponowny import tego samego zasobu i aktualizację już opublikowanych danych.

2. Zweryfikuj, co oznacza wynik `0`, brak zapisanego wyniku i wynik `1`. Rozdziel wartość początkową, oczekiwanie, błąd techniczny i zakończoną ocenę. Ustal, czy wynik może się zmienić po utworzeniu pliku pochodnego i który moment nadaje się do wydania decyzji. Próg 0–1 potraktuj jako robocze założenie biznesowe. Jeśli dostępne wytyczne nie rozstrzygają progu, wyjątków lub zachowania po błędzie, wskaż decyzję do uzgodnienia.

3. Ustal, gdzie można zatrzymać publikację z najmniejszą liczbą zmian. Sprawdź portal i API, wyszukiwarkę, RDF, bezpośrednie pobieranie pliku, ZIP całego zbioru i zdarzenia publikacyjne. Pokaż, które mechanizmy respektują już stan szkicu lub flagi usunięcia, a które wymagają zmiany. Sprawdź, czy da się uruchomić ocenę bez wcześniejszego ustawienia zasobu jako opublikowanego.

4. Dla wariantu A zweryfikuj skutki wywołania istniejącego usuwania. Rozróżnij zasób, który nigdy nie był publiczny, od zasobu wcześniej opublikowanego. Sprawdź skutki dla obiektów powiązanych, indeksów, archiwum zbioru, widoczności w panelu, powiadomień i korekty przy następnym imporcie. Ustal, czy poprawiony materiał z tym samym identyfikatorem można bezpiecznie dopuścić i jakich dodatkowych zmian to wymaga.

5. Dla wariantów B i C prześledź zależności statusu oraz ograniczenia standardowej edycji pliku i URL-a. Rozróżnij miejsca, które trzeba zmodyfikować, od miejsc, które wystarczy objąć testami regresji. Wskaż minimalny zakres potrzebny do podmiany pliku w niepublicznym zasobie, ponownej walidacji i publikacji przy zachowanej intencji dostawcy.

6. Dla każdego wariantu przejdź przez te same przypadki. Uwzględnij opóźnienie kolejki, błąd techniczny, duplikat zadania, wynik starszej walidacji po podmianie pliku, ponowny import bez zmian, poprawę pod tym samym identyfikatorem i zmianę treści pod niezmienionym URL-em. Osobno oceń aktualizację wcześniej opublikowanego zasobu. Rozważ utrzymanie ostatniej dopuszczonej wersji i czasowe wycofanie jako odrębne decyzje biznesowe.

7. Zaproponuj komunikację dla dostawcy i utrzymania. Określ, co użytkownik widzi od razu po zapisie, kiedy ma dostać e-mail, kto otrzymuje raport importu i kiedy potrzebny jest zbiorczy alert operacyjny. Oceń czas do wykrycia problemu i możliwość poprawienia danych przed dobowym terminem publikacji. Odróżnij opóźnienie walidacji od czasu wysłania powiadomienia.

## Sposób porównania

Dla każdego wariantu pokaż w jednej macierzy:

- gwarancję braku dostępu publicznego przed dopuszczeniem
- możliwość poprawienia tego samego zgłoszenia i zachowania jego identyfikatora
- zakres zmian w modelu, panelu, walidacji, kolejce, imporcie i kanałach publikacji
- ryzyko regresji i konkretne scenariusze, które trzeba przetestować
- koszt wdrożenia oraz osobno koszt późniejszej obsługi przez dostawcę i utrzymanie
- wpływ na kolejki i liczbę ponowień, z rozróżnieniem potwierdzonych operacji i hipotez wydajnościowych
- migrację istniejących danych, możliwość pilotażu i sposób wycofania wdrożenia

Pracochłonność podaj względnie dla poszczególnych obszarów i uzasadnij konkretną zależnością kodu. Wskaż największe niewiadome oraz co trzeba zweryfikować, żeby je rozstrzygnąć. Nie podawaj roboczodni bez danych. Oceń osobno minimalną bezpieczną wersję dla nowych zgłoszeń i wariant obejmujący również aktualizacje istniejących publikacji.

Każde istotne twierdzenie o obecnym systemie poprzyj odwołaniem do pliku, funkcji i linii. Oznacz, które ustalenia wynikają z kodu, które z wytycznych, a które są propozycją lub wymagają sprawdzenia na wdrożeniu. Nie przyjmuj, że istniejący mechanizm oznacza mały koszt całego wariantu albo że monolit sam w sobie oznacza szeroką regresję.

## Oczekiwany wynik

Przygotuj samodzielny interaktywny HTML dla analityka biznesowego i zespołu technicznego. Umieść na początku rekomendację dla minimalnego bezpiecznego wdrożenia, wariant docelowy i warunki, które mogłyby zmienić wybór. Dodaj macierz porównawczą, przełączane scenariusze pokazujące zachowanie poszczególnych wariantów, proponowany przebieg procesu i decyzje do uzgodnienia. Zakończ kryteriami akceptacji Given / When / Then dla rekomendowanego wariantu oraz krótką listą testów rozstrzygających największe niewiadome.
