# AI Music Profiler — zakres MVP

**Cel:** sprawdzić, czy użytkownik szybciej znajduje nowy utwór pasujący do nastroju/sytuacji, jeśli może opisać potrzebę i skorygować cechy muzyczne.

## Założenia z rozmowy

- Aplikacja internetowa, interfejs po angielsku, rynek deklarowany jako globalny.
- Użytkownik opisuje, co czuje lub czego potrzebuje; może opcjonalnie podać artystę.
- Pokazywane suwaki mogą obejmować danceability, tempo, energy, mood i loudness.
- Pierwszy wynik to jeden utwór; dalej można ponowić wyszukiwanie, szukać podobnych lub otworzyć/zapisać utwór w Spotify.
- Produkt ma być bezpłatny. Budżet projektu: 0 zł; czas i cel 3-miesięczny nieustalone.
- Prototyp w Pythonie używa fragmentów Spotify; baza 1,2 mln utworów pochodzi ze zbioru Kaggle o nieznanej licencji.

## Bramka przed budową

**Nie wdrażaj jeszcze Spotify API, preview ani zapisu do konta.** Dokumentacja oznacza endpointy Recommendations i Audio Features jako `Deprecated`. Zasady Spotify opisują ograniczenia personalizacji preview i użycia Spotify Content w AI. Dodatkowo licencja obecnego datasetu jest nieznana. Najpierw potwierdź zgodność lub wybierz inne źródło z licencją dopuszczającą rekomendacje, prezentację i zamierzony sposób odtwarzania.

## Pytanie walidacyjne MVP

Czy osoby z jednego konkretnego kontekstu (np. krótkiego treningu) uznają pierwszy rekomendowany utwór za pasujący i dobrowolnie poproszą o kolejny lub wrócą?

## Zakres testu — najpierw bez kosztownej integracji

### Must-have

1. Jeden wybrany kontekst użytkownika — nie „każdy nastrój i każda aktywność”.
2. Krótki opis tekstowy; artysta tylko jako opcjonalny filtr.
3. Proponowane cechy audio z prostym wyjaśnieniem i ograniczoną liczbą suwaków.
4. Jeden wynik z katalogu, którego warunki użycia zostały potwierdzone.
5. Proste działanie „pasuje / nie pasuje” oraz „szukaj kolejnego”.
6. Link do legalnego źródła odtwarzania; brak fragmentów Spotify do personalizacji bez potwierdzenia.
7. Anonimowy pomiar czasu do wyniku, oceny trafności i prośby o kolejne propozycje.

### Nie budować teraz

- Logowania i OAuth do Spotify.
- Zapisywania do „Liked Songs” lub playlist.
- Pełnego odtwarzania albo katalogu z niezweryfikowanymi prawami.
- Treningu własnego modelu na nieznanym zbiorze emocji lub danych Spotify.
- Historii nastrojów, profili użytkownika, aplikacji mobilnej i funkcji społecznościowych.
- Reklam, subskrypcji ani rozbudowanego systemu analitycznego.

## Metryki i proponowany próg

Mierz w małym teście, np. z 10–20 osobami:

- czas do pierwszej rekomendacji;
- ocenę dopasowania 1–5;
- odsetek osób, które proszą o kolejny utwór;
- dobrowolny powrót po 7 dniach;
- powód odrzucenia wyniku.

Przykładowy próg do dalszego testu: 8 z 12 osób ocenia pierwszy utwór na 4–5/5, a co najmniej 4 wracają lub proszą o test po tygodniu. To propozycja decyzyjna dla eksperymentu, nie benchmark. Ustal próg przed testem. Obecnie nie ma pomiarów pozwalających powiedzieć, że MVP osiąga te wyniki.

## Pytania do doprecyzowania zakresu

1. Który jeden scenariusz ma wejść do pierwszego testu: nastrój, podobne brzmienie czy krótki trening?
2. Czy suwaki mają być widoczne od razu, czy pojawić się dopiero po pierwszym nietrafionym wyniku?
3. Jak aplikacja ma zachować się, jeśli podany artysta nie istnieje w katalogu?
4. Czy pierwszy wynik ma mieć odsłuch w aplikacji, czy wystarczy dozwolony link zewnętrzny?
5. Jakie jedno zachowanie po teście będzie oznaczało, że użytkownicy faktycznie chcą wracać?
6. Czy to ma być projekt portfolio, czy darmowa aplikacja utrzymywana długoterminowo?

## [RISKS]

- Brak jednego potwierdzonego przypadku użycia może rozmyć MVP.
- Nieznane prawa do datasetu i preview mogą uniemożliwić prezentację utworów.
- Długi formularz lub techniczne suwaki mogą zwiększyć tarcie zamiast poprawiać wynik.
- Użytkownik może ocenić prototyp pozytywnie, ale nie wrócić; dlatego mierz zachowanie.
- Przy 0 zł budżetu trzeba uniknąć płatnych API i infrastruktury, dopóki nie ma potwierdzenia wartości.

## Następny krok

Wybierz scenariusz i legalne źródło utworów. Następnie przeprowadź mały test bez rejestracji, płatności i zapisywania historii użytkownika.
