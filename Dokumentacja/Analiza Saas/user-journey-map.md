# AI Music Profiler — User Journey Map

**Etap:** projektowana ścieżka testowa; brak danych telemetrycznych.  
**ICP roboczy:** osoba szukająca jednego utworu do wąskiego kontekstu, np. krótkiego treningu. To segment do zweryfikowania, nie zatwierdzona persona.

## Success metric przed mapowaniem

**Proponowana miara sukcesu:** użytkownik otrzymuje legalnie dostępny utwór, ocenia go jako pasujący i może rozpocząć odtwarzanie bez dalszego szukania.

**Cel eksperymentu, nie benchmark:** pierwsza propozycja w mniej niż 2 minuty; wynik należy porównać z aktualnym sposobem użytkownika. Nie ma jeszcze pomiarów, które potwierdzają ten próg.

## Mapa 7-punktowa

| Etap | Cel użytkownika | Wymagany ekran/akcja | Możliwy friction point | Co mierzyć |
|---|---|---|---|---|
| 1. Landing | Zrozumieć, czy narzędzie jest do jego sytuacji | Jedno zdanie wartości, np. „Znajdź utwór na teraz”; przykład kontekstu | Zbyt szerokie hasło o AI; obietnica niejasna | Czy użytkownik rozpoznaje swój przypadek |
| 2. Start | Przejść do testu bez zakładania konta | Przycisk „Find a track”; bez logowania w walidacji | Wymuszony login lub wybór planu przed wartością | Starty / wejścia |
| 3. Opis potrzeby | Opisać sytuację i opcjonalnie wskazać artystę | Krótki prompt i jeden wyjaśniony filtr kontekstu | Nie wiadomo, co wpisać; za dużo pól lub suwaków | Porzucenia formularza, czas wprowadzania |
| 4. Korekta brzmienia | Doprecyzować energię, jeśli to pomaga | Kilka suwaków opcjonalnych; wartości domyślne | Techniczne pojęcia audio nieczytelne; suwaki nieprzewidywalne | Zmiana suwaków i wpływ na wybór |
| 5. Pierwszy wynik / Aha | Ocenić i odtworzyć jeden utwór | Tytuł i legalny link/odsłuch dozwolony dla źródła | Brak utworu, błędne dopasowanie, niedozwolony preview | Time-to-result, ocena 1–5, otwarcie źródła |
| 6. Następna akcja | Poprosić o inny lub podobny utwór | „Pasuje / nie pasuje”, „szukaj kolejnego” | Brak kontroli nad kolejnym wynikiem; wynik nie różni się | Prośba o kolejny, powód odrzucenia |
| 7. Powrót | Ponownie użyć produktu w kolejnej sytuacji | Brak przymusowego konta; opcjonalny link do powrotu | Problem występuje rzadko; brak powodu powrotu | Dobrowolny powrót po 7 dniach |

## Aha moment

Proponowana definicja: **użytkownik rozpoczyna odtwarzanie rekomendacji i sam ocenia, że pasuje ona do opisanej sytuacji**. Samo kliknięcie przycisku „Find” lub pozytywna opinia o interfejsie nie jest Aha Moment.

## Minimalny tracking testu

- `session_started`
- `prompt_submitted`
- `recommendation_shown`
- `track_opened`
- `track_rated` wraz z oceną i krótką przyczyną
- `next_track_requested`
- `returned_within_7d`

Mierz tylko dane potrzebne do eksperymentu. Nie zapisuj historii nastroju ani identyfikujących danych użytkownika bez uzasadnienia i jasnej informacji.

## Największe punkty tarcia do sprawdzenia

1. Czy użytkownik potrafi opisać poszukiwany utwór bez tytułu/artysty?
2. Czy suwaki pomagają osiągnąć trafniejszy wynik, czy wymagają wiedzy muzycznej?
3. Czy pierwszy wynik pojawia się szybciej niż w obecnym sposobie?
4. Czy rezultat jest legalnie dostępny i można go odtworzyć?

## [RISKS]

- Czas do wartości, retencja i konwersje nie zostały zmierzone; cele są wyłącznie progami eksperymentu.
- Proponowany przepływ nie rozwiąże problemu, jeśli użytkownik woli gotową playlistę.
- Trudne terminy audio mogą zwiększyć tarcie zamiast poprawiać rekomendację.
- Bez praw do katalogu nie można wiarygodnie testować końcowego doświadczenia.
- Ponieważ produkt ma być darmowy, etap płatnej konwersji nie powinien być udawanym sukcesem MVP.

## Następny krok

Przetestuj tę ścieżkę obserwacyjnie z 5 osobami, bez podpowiadania, gdzie kliknąć. Który moment w przepływie według Ciebie najczęściej zatrzyma użytkownika?
