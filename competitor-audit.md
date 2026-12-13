# AI Music Profiler — audyt konkurencji

**Data:** 11 grudnia 2026  
**Zakres:** publiczne opisy usług i dokumentacja; bez testów kont ani pomiarów jakości rekomendacji.

## Podsumowanie

- **Problem:** szybkie znalezienie jednego utworu do aktualnego nastroju/sytuacji albo odkrycie nowego tytułu o znanym brzmieniu.
- **ICP:** na razie niepotwierdzony użytkownik muzyki cyfrowej; możliwy pierwszy przypadek to krótki trening.
- **Wniosek:** konkurencją są Spotify i narzędzia generujące playlisty z promptu. Suwaki i „AI” same w sobie nie stanowią przewagi. Produkt musi wykazać lepsze dopasowanie w konkretnym zadaniu.

## Konkurenci i substytuty

### 1. Spotify — funkcje natywne i Prompted Playlists

- Użytkownik może pozostać w tej samej usłudze, w której ma katalog i konto.
- Dokumentacja Spotify Web API opisuje endpoint Recommendations i Audio Features, ale oba są oznaczone jako `Deprecated`.
- W repozytoryjnym materiale źródłowym opisano Prompted Playlists jako funkcję Spotify Premium w obsługiwanych krajach; dostępność i szczegóły zależą od rynku.
- **Przewaga:** brak dodatkowej aplikacji i natywne miejsce odtwarzania.
- **Luka do sprawdzenia:** czy użytkownik rzeczywiście ma problem z trafnością konkretnego utworu, którego funkcje natywne nie rozwiązują.

### 2. PlaylistAI

- [Strona produktu](https://www.playlistai.app/) opisuje tworzenie playlist z tekstu i innych wejść oraz obsługę Spotify/Apple Music.
- Repozytoryjny przegląd wskazuje bezpłatne pobranie oraz PlaylistAI Pro za 29,99 USD rocznie z okresem próbnym; ceny i dostępność mogą zależeć od kraju i sklepu.
- **Przewaga:** podobna obietnica „opisz muzykę i uzyskaj playlistę”, gotowy produkt i dystrybucja przez sklepy.
- **Luka do sprawdzenia:** AI Music Profiler koncentruje się na jednym utworze, jawnej korekcie cech i nastroju; nie ma dowodu, że to trafniejsze lub ważniejsze dla użytkownika.

### 3. Ręczne playlisty i wyszukiwanie w usługach muzycznych

- Użytkownik może wyszukiwać wykonawcę, gatunek, aktywność albo wybrać istniejącą playlistę i pomijać niepasujące utwory.
- **Przewaga:** nie wymaga dodatkowego konta ani nauki nowych suwaków.
- **Luka do sprawdzenia:** czas i frustracja przy tej metodzie nie zostały zmierzone.

## Macierz porównawcza

Oceny jakościowe, bez niezależnego testu.

| Rozwiązanie | Czas do pierwszej propozycji | Prompt/opis | Ręczne sterowanie cechami | Odtwarzanie | Główne ryzyko dla AI Music Profiler |
|---|---|---|---|---|---|
| Spotify | Potencjalnie krótki dla obecnego użytkownika | Funkcje zależne od rynku/planu | API rekomendacji/cech oznaczone jako deprecated | Natywne | Silna dystrybucja i katalog; zależność od zasad platformy |
| PlaylistAI | Produkt deklaruje szybkie tworzenie list | Tak | Niezweryfikowane w tym audycie | Przez obsługiwane serwisy | Bezpośrednia konkurencja dla promptowych playlist |
| Wyszukiwanie ręczne/playlisty | Zależy od znajomości hasła i jakości listy | Częściowo | Użytkownik sam wybiera | Natywne w usłudze | Może być „wystarczająco dobre” i bezpłatne |
| AI Music Profiler | Cel do przetestowania: poniżej 2 minut | Nastrój/kontekst i opcjonalnie artysta | Suwaki cech audio | Demo Spotify; użycie produkcyjne do weryfikacji | Brak potwierdzonej przewagi i zgodnego źródła danych/audio |

## Możliwa różnica — do przetestowania, nie do deklarowania

1. Użytkownik opisuje odczucie zamiast nazwy gatunku lub tytułu.
2. Zobaczy i może edytować cechy, które sterują wyszukiwaniem.
3. Dostaje jeden utwór, potem sam wybiera: podobny utwór, kolejna propozycja albo zapis.

Porównaj te elementy na tym samym zadaniu z funkcjami Spotify/PlaylistAI. Nie zakładaj, że konkurenci są mniej trafni.

## Ryzyko platformy i danych

- Dokumentacja oznacza [Recommendations API](https://developer.spotify.com/documentation/web-api/reference/get-recommendations) oraz [Audio Features API](https://developer.spotify.com/documentation/web-api/reference/get-audio-features) jako `Deprecated`.
- Strona [Spotify Developer Policy](https://developer.spotify.com/policy) opisuje ograniczenia analizy Spotify Content, trenowania AI na treściach Spotify oraz używania preview clips w personalizacji. Strona wskazuje datę wejścia w życie 7 stycznia 2027 r.; sprawdź warunki obowiązujące w dniu wdrożenia i uzyskaj potwierdzenie dla konkretnego przepływu.
- Zbiór [Spotify 1.2M+ Songs na Kaggle](https://www.kaggle.com/datasets/rodolfofigueroa/spotify-12m-songs) ma licencję oznaczoną jako „Unknown”. Nie traktuj go jako dozwolonego katalogu produkcyjnego.

## Dokładne pytania do audytu

1. Z jakich konkretnie funkcji Spotify korzysta tester teraz: wyszukiwanie, playlisty, radio, czy inna?
2. Czy użytkownik chce **jeden utwór**, czy playlistę? Co jest dla niego szybsze i dlaczego?
3. Co konkretnie poprawia suwaki względem wpisania promptu w Spotify/PlaylistAI?
4. Które kraje i serwisy muzyczne chcesz obsługiwać jako pierwsze?
5. Czy Spotify potwierdziło, że planowany prompt → rekomendacja → preview/zapis playlisty jest dozwolony?

## [RISKS]

- Konkurenci mają katalog, istniejących użytkowników i miejsce odtwarzania.
- Brak własnych porównań jakości; ewentualna luka mood-based pozostaje hipotezą.
- Zależność od Spotify może wykluczyć kluczowy przepływ; endpointy są oznaczone jako deprecated.
- Dataset Kaggle nie ma potwierdzonej licencji.
- Brak monetyzacji oznacza, że nawet darmowa aplikacja musi mieć ograniczone koszty.

## Następny krok

Porównaj prototyp z obecnym sposobem użytkownika na jednym zadaniu i zmierz trafność oraz czas. Nie buduj dalszej integracji Spotify przed potwierdzeniem zgodności.
