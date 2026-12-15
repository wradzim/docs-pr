# Proponowana architektura techniczna — AI Music Profiler

## 1. Cel

AI Music Profiler ma pomagać w odkrywaniu muzyki dopasowanej do nastroju. Użytkownik opisze swoje samopoczucie lub sytuację, a aplikacja przełoży ten opis na preferencje muzyczne i zaproponuje utwór z katalogu. Parametry audio będzie można również ustawić ręcznie. Wybrany utwór będzie można odsłuchać i zapisać na koncie Spotify.

Architektura koncentruje się na lokalnym przetwarzaniu opisu nastroju i lokalnym katalogu muzycznym. Spotify pozostaje zewnętrzną usługą wykorzystywaną do logowania, zapisu utworów i odtwarzania.

## 2. C4 — Level 2: Container

Diagram przedstawia planowane kontenery oraz zależności między nimi.

```mermaid
flowchart LR
    user["Użytkownik"]

    subgraph app["AI Music Profiler"]
        web["Aplikacja webowa<br/>React · TypeScript<br/>TanStack · Tailwind CSS"]
        service["Serwer aplikacji<br/>API · logika rekomendacji"]
        catalog[("Katalog muzyczny<br/>SQLite")]
        knowledge[("Baza wiedzy muzycznej<br/>profile · frazy · przykłady")]
        importer["Importer katalogu<br/>dane CSV → SQLite"]
    end

    ai["Lokalna usługa AI<br/>Ollama · Qwen"]
    spotifyAuth["Spotify Accounts<br/>OAuth 2.0 + PKCE"]
    spotifyApi["Spotify Web API<br/>biblioteka użytkownika"]
    player["Spotify Embed Player"]
    fonts["Google Fonts<br/>Figtree"]
    source["Zbiór danych muzycznych"]

    user -->|"opis nastroju · ustawienia · wybór utworu"| web
    web -->|"żądania aplikacji"| service
    service -->|"interpretacja i wybór utworu"| ai
    service -->|"wyszukiwanie i ranking"| catalog
    service -->|"profile i kontekst"| knowledge
    source --> importer
    importer -->|"przygotowane dane katalogowe"| catalog

    web -->|"logowanie użytkownika"| spotifyAuth
    spotifyAuth -->|"powrót do aplikacji"| web
    web -->|"zapis wybranego utworu"| spotifyApi
    web -->|"odtwarzanie utworu"| player
    web -->|"font interfejsu"| fonts
```

### Kontenery

| Kontener | Odpowiedzialność |
|---|---|
| **Aplikacja webowa** | Przedstawi rozmowę z Mood Interpreterem, ręczne parametry, wyniki wyszukiwania i akcje Spotify. Interfejs będzie responsywny: na desktopie rozmowa znajdzie się obok parametrów, a na wąskim ekranie panele ułożą się pionowo. |
| **Serwer aplikacji** | Przyjmie żądania z interfejsu, zweryfikuje dane, skoordynuje interpretację przez AI i wyszukiwanie w katalogu, a następnie zwróci wynik. W lokalnym wariancie będzie działać razem z serwerem developerskim. |
| **Katalog muzyczny** | Przechowa identyfikatory utworów i artystów oraz cechy audio potrzebne do wyszukiwania i rankingu. |
| **Baza wiedzy muzycznej** | Dostarczy profile nastrojów i przygotowane przykłady do treningu modelu; profile, indeksy fraz i aliasów będą również wspierać interpretację podczas działania aplikacji. |
| **Importer katalogu** | Przygotuje dane źródłowe do postaci lokalnego katalogu: odczyta rekordy, sprawdzi ich poprawność i utworzy indeksy potrzebne do wyszukiwania. |
| **Lokalna usługa AI** | Ollama uruchomi dostrojony model do interpretacji opisu nastroju i wyboru z ograniczonej listy utworów. Sam trening odbędzie się w oddzielnym etapie. |
| **Usługi Spotify** | Spotify Accounts uwierzytelni użytkownika; Spotify Web API obsłuży zapis do biblioteki; Embed Player zapewni odtwarzanie. |
| **Usługa fontów** | Google Fonts dostarczy Figtree używany przez interfejs. |

### Stos technologiczny

- **Interfejs:** React, TypeScript, TanStack Start/Router i Tailwind CSS.
- **Serwer lokalny:** Vite z warstwą API dla funkcji lokalnych.
- **Katalog:** SQLite, obsługiwany w środowisku Bun.
- **AI:** model bazowy Qwen 2.5 0.5B; po fine-tuningu uruchamiany lokalnie przez Ollama.
- **Trening:** osobny etap przygotowania danych i fine-tuningu; narzędzie treningowe zostanie dobrane do formatu modelu i sprzętu.
- **Dane wejściowe:** katalog utworów oparty na cechach audio i identyfikatorach Spotify.
- **Logowanie i muzyka:** Spotify Authorization Code z PKCE, Spotify Web API i Embed Player.

## 3. Główne przepływy

### Interpretacja nastroju i dobór parametrów

1. Użytkownik wpisze opis nastroju lub kontekstu słuchania.
2. Serwer połączy opis z pasującymi profilami muzycznymi i podobnymi przykładami z lokalnej bazy wiedzy.
3. Lokalny model zwróci krótką odpowiedź, rozpoznaną intencję i parametry audio.
4. Serwer zweryfikuje odpowiedź i uwzględni negacje oraz zakresy przypisane do profili.
5. Interfejs pokaże odpowiedź i ustawi suwaki parametrów; użytkownik będzie mógł je zmienić.

### Wyszukiwanie i rekomendacja

1. Serwer porówna parametry docelowe z cechami utworów w katalogu.
2. Wyniki zostaną uszeregowane według dopasowania audio i opcjonalnych filtrów artysty.
3. Model Track Curator wybierze utwór z ograniczonej listy kandydatów, a nie spoza katalogu.
4. Aplikacja pokaże utwór, odtwarzacz i wyjaśnienie dopasowania oparte na dostępnych danych.
5. Funkcja „Search More” pozwoli pominąć wcześniej pokazane utwory i poprosić o kolejne dopasowanie.

Katalog będzie służył do dopasowywania cech audio. Bez dodatkowego, zweryfikowanego źródła aplikacja nie będzie przedstawiać lyrics, popularności, gatunku ani biografii artystów jako faktów.

### Połączenie ze Spotify

1. Wybranie „Save to Liked Songs” rozpocznie logowanie Spotify, jeśli użytkownik nie ma aktywnej sesji.
2. Przeglądarka przeprowadzi Authorization Code Flow z PKCE i zweryfikuje odpowiedź przez parametr `state`.
3. Po zgodzie użytkownika aplikacja uzyska token i zapisze wybrany utwór przez Spotify Web API.
4. Interfejs poinformuje o powodzeniu albo pokaże błąd.

Integracja będzie wymagała Client ID oraz zgodnego Redirect URI w Spotify Developer Dashboard. Przepływ PKCE nie wymaga client secret po stronie przeglądarki. Dostęp będzie ograniczony do zapisu utworu w bibliotece użytkownika.

## 4. Trening modelu i baza wiedzy

System będzie korzystać z jednego modelu opartego na Qwen 2.5 0.5B. Model zostanie dostrojony na przygotowanych danych muzycznych, a następnie udostępniony lokalnie przez Ollama. Trening i późniejsze uruchamianie modelu będą odrębnymi etapami:

1. Profile muzyczne przygotowane na potrzeby projektu oraz przykłady wejścia i oczekiwanej odpowiedzi posłużą do zbudowania spójnego zbioru treningowego.
2. Zbiór zostanie podzielony na dane treningowe i wstrzymany zbiór testowy. Zbiór testowy nie będzie używany do aktualizacji wag.
3. Fine-tuning modelu bazowego zostanie przeprowadzony narzędziem obsługującym wybrany model Qwen. Ollama będzie odpowiadać za lokalne uruchamianie gotowego modelu, a nie za sam proces trenowania.
4. Wynik zostanie oceniony na przykładach testowych, szczególnie pod kątem rozpoznawania nastroju, negacji, intencji oraz poprawności parametrów audio.
5. Wytrenowany model będzie używany przez aplikację po przygotowaniu formatu zgodnego z lokalnym środowiskiem Ollama.

Profile i indeksy pozostaną dostępne również podczas działania aplikacji jako lokalna baza wiedzy. Dopasowane profile będą mogły dostarczać kontekstu dla zapytania i ograniczać wartości parametrów; retrieval przykładów w czasie działania będzie uzupełnieniem modelu, a nie zamiennikiem treningu.

Wytrenowany model będzie obsługiwać role:

- **Mood Interpreter** przełoży opis użytkownika na intencję i parametry;
- **Track Curator** wybierze najlepszego kandydata z wyników katalogu;
- **Music Context** przedstawi kontekst na podstawie danych katalogowych, bez osobnego modelu generatywnego.

Mood Interpreter i Track Curator będą korzystać z tego samego dostrojonego modelu. Music Context będzie budowany deterministycznie na podstawie katalogu.

## 5. Dane katalogu

Katalog muzyczny będzie przechowywać Spotify ID utworu, nazwę, artystę, opcjonalne dane albumu i roku oraz cechy audio: danceability, energy, valence, tempo i loudness. Dla dokładnego filtrowania artystów przewidziane jest mapowanie Spotify artist ID do utworów.

Plik źródłowy będzie importowany do lokalnej bazy SQLite. Katalog i baza wiedzy będą danymi środowiska, a nie elementami umieszczanymi w repozytorium kodu.

## 6. Granice wdrożenia

Wariant lokalny zakłada, że aplikacja, SQLite i Ollama są dostępne w środowisku użytkownika. Funkcje serwera lokalnego wymagają uruchomienia backendu oraz dostępu do plików katalogu i bazy wiedzy.

Udostępnienie aplikacji jako usługi dla innych użytkowników wymagałoby osobnego zaprojektowania hostowanego backendu, bazy danych, dostępu do modelu oraz bezpiecznego zarządzania konfiguracją Spotify. Samo opublikowanie interfejsu webowego nie zapewni tych funkcji.

## 7. Prywatność i bezpieczeństwo

- Opis nastroju będzie przetwarzany przez lokalną usługę AI.
- Przeglądarka będzie łączyć się bezpośrednio ze Spotify w procesie autoryzacji i zapisu utworu.
- Token dostępu i dane potrzebne do zakończenia PKCE będą przechowywane tymczasowo w sesji przeglądarki.
- Dane wejściowe, zakresy parametrów i odpowiedzi modelu będą walidowane przed użyciem.
- Wybór Track Curatora będzie ograniczony do utworów zwróconych przez katalog.
- Komunikaty o błędach Ollama, bazy i Spotify będą widoczne dla użytkownika.
