# AI Music Profiler — analiza „Kill the idea”

**Etap:** wstępna walidacja  
**Data:** 11 grudnia 2026  
**Werdykt:** **PIVOT — sprawdzić wąski przypadek użycia i zmienić zależność od danych/Spotify przed dalszą budową.**

## Pomysł i obecne dowody

AI Music Profiler ma dobierać utwór do tego, co użytkownik czuje lub czego potrzebuje. Użytkownik może opcjonalnie wskazać artystę, edytować suwaki cech muzycznych (np. energy, tempo, danceability, loudness) i dostać jeden utwór, a później szukać podobnych. W dalszym planie jest otwarcie lub zapis utworu na Spotify.

Autorka opisała prototyp w Pythonie, test suwaków ze studentami oraz jedną sytuację: mężczyzna szukał muzyki na krótki trening; playlista Spotify nie pasowała mu w całości, a prototyp pozwolił szybciej znaleźć utwór. Brakuje liczby testerów i mierzalnych wyników: czasu, trafności, zapisów oraz powrotów. To jakościowy sygnał, nie potwierdzenie rynku.

## Pięć zabójczych filtrów

| Filtr | Ocena | Uzasadnienie i test |
|---|---|---|
| **Distribution Hell** | Wysokie ryzyko | Nie ma wskazanego kanału ani dostępu do poprzednich testerów. Bez budżetu trzeba sprawdzić, czy da się dotrzeć do jednej konkretnej grupy organicznie. |
| **Feature, Not a Product** | Wysokie ryzyko | Spotify i PlaylistAI już oferują odkrywanie/rekomendacje; sam prompt i suwaki mogą być łatwe do skopiowania. Testować przewagę na jednym zadaniu, nie samą atrakcyjność pomysłu. |
| **The Support Trap** | Średnie ryzyko | Niejasne opisy nastroju, nietrafione wyniki i brak artysty w katalogu mogą prowadzić do wielu wyjątków. Ograniczyć wejścia i scenariusz w pierwszej wersji. |
| **Nice-to-Have Vitamin** | Wysokie ryzyko | Nie wiadomo, jak często potrzeba występuje ani czy użytkownicy wracają. Jedna osoba znalazła playlistę i mogła z niej korzystać mimo niedopasowanych utworów. |
| **Zero-Moat** | Wysokie ryzyko | Mapowanie tekstu na cechy i filtrowanie katalogu można skopiować. Nie wskazano licencjonowanego, unikalnego katalogu ani kanału dystrybucji. |

## Krytyczne ryzyko: źródła muzyki

- Użytkowniczka wskazała, że demo wykorzystuje fragmenty Spotify, a katalog prototypu opiera się na zbiorze [Spotify 1.2M+ Songs na Kaggle](https://www.kaggle.com/datasets/rodolfofigueroa/spotify-12m-songs). Strona zbioru oznacza licencję jako **Unknown** — nie zakładaj prawa do wykorzystania go w publicznym ani komercyjnym produkcie.
- Dokumentacja Spotify oznacza endpointy [Recommendations](https://developer.spotify.com/documentation/web-api/reference/get-recommendations) i [Audio Features](https://developer.spotify.com/documentation/web-api/reference/get-audio-features) jako `Deprecated`.
- [Spotify Developer Policy](https://developer.spotify.com/policy) wskazuje ograniczenia analizy Spotify Content, używania treści do trenowania AI oraz użycia preview clips do personalizacji. Strona podaje datę wejścia w życie 7 stycznia 2027 r., po dacie tej analizy. Przed kolejnym wdrożeniem sprawdź obowiązujące warunki i uzyskaj zgodę, jeśli jest wymagana.

**Wniosek:** nie rozwijaj integracji ani nie trenuj modelu na tych danych, dopóki prawa i zgodność nie zostaną potwierdzone. Rozważ katalog z jednoznaczną licencją i zgodnym sposobem odtwarzania.

## Scenariusz porażki

Po kilku miesiącach powstaje lepszy interfejs suwaków, ale użytkownicy korzystają z niego jednorazowo. Brak legalnego i stabilnego źródła ogranicza rekomendacje, a natywne playlisty pozostają wygodniejszym wyborem. Autorka nie ma kanału pozyskania testerów, budżetu ani danych o powrotach; darmowy produkt nie uzasadnia kosztów utrzymania.

## Werdykt i bezpieczniejszy pivot

**PIVOT, nie ABANDON:** zachować hipotezę „znajdź jeden nowy utwór pasujący do chwili”, ale:

1. Przetestować jeden kontekst — kandydatem jest krótki trening, bo tylko dla niego opisano konkretny epizod.
2. Oprzeć test wyłącznie na katalogu i audio o potwierdzonych prawach; jeśli brak takiego źródła, użyć makiety bez odtwarzania.
3. Ręcznie sprawdzić trafność rekomendacji przed budową modelu.
4. Zmierzyć dobrowolny powrót, zanim dodasz logowanie, Spotify OAuth, playlisty lub monetyzację.

## Dokładne pytania do tej analizy

1. Ilu studentów testowało prototyp i ilu samodzielnie przeszło cały przepływ?
2. Czy możesz podać przykład sytuacji, w której wynik prototypu był wyraźnie trafniejszy od playlisty?
3. Czy krótkie treningi to częsta potrzeba tych testerów, czy tylko jeden przypadek?
4. Czy znasz licencję zbioru Kaggle i źródła treningowego modelu emocji? Czy dopuszczają użycie w aplikacji?
5. Czy masz potwierdzenie Spotify, że wolno używać preview w rekomendacjach i trenować/wykorzystywać cechy w planowany sposób?

## [RISKS]

- Brak potwierdzonej częstotliwości problemu, powrotów i przewagi nad istniejącymi usługami.
- Nieznana licencja danych oraz ograniczenia Spotify mogą zablokować kluczową funkcję.
- Szeroka grupa „każdy, kto lubi muzykę” utrudnia pozyskanie i ocenę użytkowników.
- Produkt ma być bezpłatny, przy budżecie 0 zł; koszty katalogu, hostingu i AI nie są oszacowane.

## Następny krok

Najpierw rozstrzygnij prawa do danych i zbierz 5–10 przykładów ostatniego rzeczywistego szukania muzyki. Potem aktualizuj [mvp-scoping.md](./mvp-scoping.md).
