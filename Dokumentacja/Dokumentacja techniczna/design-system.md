# Design system — AI Music Profiler

## Kierunek wizualny

Interfejs ma kojarzyć się z muzyką i nowoczesnym odtwarzaczem audio. Ciemna, neutralna baza ogranicza rozproszenia, a Spotify green wyróżnia główne działania i aktywne elementy. Hierarchia ma skupiać uwagę kolejno na rozmowie, parametrach audio i rekomendowanym utworze.

![Plansza design systemu AI Music Profiler](./assets/design-system-board.svg)

Plansza przedstawia paletę, typografię, rytm odstępów, suwak oraz układ głównego ekranu.

## Kolory

| Token | Wartość OKLCH | Wartość HEX | Użycie |
|---|---|---|---|
| `background` | `oklch(0.178 0 0)` | `#121212` | Tło aplikacji i pasek nawigacji. |
| `foreground` | `oklch(1 0 0)` | `#FFFFFF` | Tekst główny i ikony. |
| `card` | `oklch(0.205 0 0)` | `#181818` | Panele rozmowy, parametrów i wyniku. |
| `card-foreground` | `oklch(1 0 0)` | `#FFFFFF` | Treść paneli. |
| `surface` | `oklch(0.276 0 0)` | `#282828` | Dymki AI, pole tekstowe i powierzchnie wewnętrzne. |
| `primary` | `oklch(0.704 0.187 148.5)` | `#1DB954` | Główne CTA, aktywny suwak, dymek użytkownika, ikona i status pozytywny. |
| `primary-glow` | `oklch(0.77 0.19 148.5)` | — | Stan hover głównego CTA. |
| `primary-foreground` | `oklch(0 0 0)` | `#000000` | Tekst na zielonym przycisku. |
| `muted` | `oklch(0.276 0 0)` | — | Powierzchnia o niskim priorytecie. |
| `muted-foreground` | `oklch(0.766 0 0)` | `#B3B3B3` | Opisy, wartości pomocnicze i metadane. |
| `border` | `oklch(0.3 0 0)` | — | Obramowania i separatory. |
| `input` | `oklch(0.32 0 0)` | — | Nieaktywna część toru suwaka i kontrolki. |
| `ring` | `oklch(0.704 0.187 148.5)` | — | Focus ring. |

Błędy są oznaczane czerwienią (`red-500`), a ostrzeżenia bursztynem (`amber-500`). Kolor nie powinien być jedynym nośnikiem informacji: komunikaty sukcesu i błędów mają też czytelny tekst.

## Typografia

- **Krój:** Figtree; fallback `system-ui, sans-serif`.
- **Źródło:** Google Fonts.
- **Wagi:** 400 (regular), 500 (medium), 700 (bold), 800 (extra-bold).
- **Marka w nawigacji:** 18 px, bold, ciasny tracking.
- **Nagłówki paneli:** 20 px, bold.
- **Treść i kontrolki:** 14 px.
- **Statusy i metadane:** 12 px.
- **Tytuł dopasowanego utworu:** 30 px, extra-bold.
- **Wartości suwaków:** cyfry tabularne, aby zmiana wartości nie przesuwała etykiet.

Językiem interfejsu jest angielski. Teksty produktów i komunikaty UI powinny zachować ten język, w tym „Mood Interpreter”, „Manual Parameters”, „Search Database” i „Save to Liked Songs”.

## Siatka i odstępy

Odstępy bazują na skali Tailwind o kroku 4 px. Główne wymiary ekranu:

| Element | Wartość |
|---|---:|
| Maksymalna szerokość treści | `max-w-6xl` — 1152 px |
| Padding głównego obszaru | 16 px poziomo, 24 px pionowo |
| Odstęp pionowy między sekcjami | 24 px |
| Odstęp między głównymi kolumnami | 24 px |
| Padding panelu rozmowy i parametrów | 20 px |
| Wysokość panelu rozmowy na desktopie | 520 px |
| Odstęp między suwakami | 24 px |
| Padding karty wyniku | 24 px |
| Padding pola tekstowego | 16 px poziomo, 12 px pionowo |

### Układ responsywny

- Pasek nawigacji jest sticky u góry; zawiera ikonę nuty, nazwę aplikacji i status AI.
- Główny obszar ma maksymalnie 1152 px i jest wyśrodkowany.
- Od breakpointu `md` rozmowa i ręczne parametry znajdują się obok siebie w dwóch kolumnach.
- Poniżej `md` panele układają się pionowo: najpierw rozmowa, potem parametry.
- Karta wyniku pojawia się pod panelami głównymi. Na desktopie opis i Spotify player są prezentowane w dwóch kolumnach.
- Osadzony Spotify player ma wysokość 152 px i szerokość dopasowaną do panelu.

## Promienie, obramowania i cienie

- Bazowa wartość `radius`: 8 px.
- `radius-sm`: 4 px; `radius-md`: 6 px; `radius-lg`: 8 px; `radius-xl`: 12 px.
- Panele mają zaokrąglenie 8 px i delikatne obramowanie, bez ciężkiego cienia.
- Główne CTA, pole wpisywania i status AI mają formę kapsułki.
- Dymki wiadomości i karta wyniku mają zaokrąglenie 8 px.
- Przyciski drugorzędne są transparentne, obramowane i mają jasny tekst.

## Kontrolki i interakcje

### Suwaki

Pięć suwaków steruje wartościami:

| Parametr | Minimum | Maksimum | Krok | Format |
|---|---:|---:|---:|---|
| Danceability | 0 | 1 | 0.01 | Dwie cyfry po przecinku |
| Energy | 0 | 1 | 0.01 | Dwie cyfry po przecinku |
| Mood / Valence | 0 | 1 | 0.01 | Dwie cyfry po przecinku |
| Tempo | 50 | 200 | 1 | BPM |
| Loudness | -60 | 0 | 1 | dB |

Tor ma 4 px wysokości i zaokrąglone końce. Zielone wypełnienie pokazuje część do bieżącej wartości; pozostała część używa koloru `input`. Biały uchwyt ma 14 px i delikatnie powiększa się po najechaniu.

### Przyciski

- **Search Database:** główna akcja; pełna szerokość panelu parametrów, zielone tło, czarny bold tekst.
- **Send:** zielony, kapsułkowy przycisk obok pola rozmowy.
- **Search More:** akcja drugorzędna z obramowaniem.
- **Save to Liked Songs:** akcja Spotify z obramowaniem i zieloną ikoną.
- Podczas pracy akcje pokazują stan ładowania i są blokowane, gdy nie można ich bezpiecznie powtórzyć.
- Hover głównych przycisków rozjaśnia zieleń i delikatnie skaluje element.

### Komunikaty stanu

- Status dostępności lokalnego AI znajduje się w prawym górnym rogu.
- Odpowiedzi AI i użytkownika mają różne wyrównanie i powierzchnie: AI po lewej na `surface`, użytkownik po prawej na `primary`.
- Stan oczekiwania na odpowiedź AI jest sygnalizowany animowanymi kropkami.
- Błędy czatu, wyszukiwania i Spotify są wyświetlane przy odpowiedniej sekcji.
- Potwierdzenie zapisu Spotify jest oznaczone zielonym komunikatem.
- Ostrzeżenia dotyczące rekomendacji są bursztynowe.

## Brief dla agenta implementującego UI

```text
Zaimplementuj UI AI Music Profiler zgodnie z poniższym systemem:

WYGLĄD
- Ciemny interfejs muzyczny, bez dekoracyjnych gradientów i zbędnego szumu.
- Figtree (fallback system-ui), wagi 400/500/700/800.
- Background #121212, card #181818, surface #282828, foreground #FFFFFF,
  muted foreground #B3B3B3, primary Spotify green #1DB954.
- Używaj semantycznych tokenów kolorów; primary glow ma służyć hoverowi.
- Bazowy radius 8 px, radius scale: 4/6/8/12 px.
- Odstępy w rytmie 4 px; główne gapy 24 px; padding paneli 20 px.

UKŁAD
- Sticky navigation: nuta w zielonym kółku, nazwa AI Music Profiler,
  status lokalnego AI po prawej.
- Główna treść max-width 1152 px, wyśrodkowana.
- Desktop od breakpointu md: chat Mood Interpreter obok Manual Parameters.
- Mobile: te same panele pionowo, chat pierwszy.
- Wynik Your match pod panelami; opis i player Spotify w dwóch kolumnach
  na desktopie, player pod opisem na małym ekranie.

KOMPONENTY
- Mood Interpreter: historia rozmowy, AI po lewej na surface,
  użytkownik po prawej na primary, pole wiadomości w kapsułce.
- Manual Parameters: pięć suwaków Danceability, Energy, Mood / Valence,
  Tempo i Loudness; wyświetlaj aktualne wartości i jednostki.
- Suwak: tor 4 px, biały thumb 14 px, zielone wypełnienie.
- Search Database: pełnoszeroki primary CTA.
- Wynik: nazwa utworu, artysta, wyjaśnienie cech audio, kontekst
  katalogowy, Search More, Save to Liked Songs i Spotify embed.
- Zachowaj angielskie etykiety UI.

Nie dodawaj nowej palety ani drugiej rodziny fontów. Zapewnij obsługę
klawiaturą, widoczny focus, etykiety sliderów oraz tekstowe komunikaty
ładowania, błędu i powodzenia. Nie zmieniaj układu chat-obok-parametrów
na desktopie.
```

## Zasady spójności

- Rozszerzaj semantyczne tokeny zamiast wpisywać nowe kolory bezpośrednio w elementach.
- Nie używaj zieleni primary do oznaczania błędów.
- Zachowuj proporcje, kolejność i nazwy pięciu parametrów audio.
- Nie zmieniaj podstawowego układu desktopowego: chat obok ręcznych parametrów.
- Trzymaj tekstowe statusy i nazwy akcji w języku angielskim.
- Uzasadnienia rekomendacji opieraj na cechach audio, nie na niezweryfikowanych lyrics, gatunku ani popularności.
