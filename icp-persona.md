# AI Music Profiler — ICP i persona

**Etap:** hipoteza do walidacji, nie potwierdzony profil klienta.

## Wstępny ICP

**Kto:** osoba regularnie słuchająca muzyki, która chce odkryć nowy utwór pasujący do bieżącego nastroju lub sytuacji, ale nie zawsze potrafi wskazać tytuł czy gatunek. Użytkowniczka opisuje grupę szeroko („ktokolwiek”), dlatego ICP trzeba zawęzić przed dalszą budową.

**Potrzeba:** opisać, co czuje lub czego potrzebuje; opcjonalnie podać artystę; dostać jedną propozycję i móc doprecyzować brzmienie suwakami.

**Obecne obejście:** ręczne szukanie playlist, które mogą nie pasować w całości; czasem powrót do znanej „comfort playlist”. Konkretna sytuacja testowa dotyczyła szybkiego utworu na krótki trening.

**Płatnik:** na dziś brak — produkt ma być darmowy. Nie ma potwierdzonego modelu finansowania.

## Persona robocza: „Szukam muzyki na teraz”

To **hipoteza**, a nie reprezentatywny opis użytkownika.

- Korzysta z cyfrowej usługi muzycznej.
- Nie pamięta tytułów albo trudno jej opisać poszukiwane brzmienie gatunkiem.
- Wpisuje nastrój/sytuację; opcjonalnie dodaje artystę.
- Chce otrzymać jeden utwór, ocenić go i poprosić o następny/podobny.
- Może chcieć zapisać trafiony utwór na Spotify, ale nie musi mieć Spotify, żeby użyć samej wyszukiwarki.

### Kandydacki segment do pierwszego testu

Osoby, które w ostatnim tygodniu szukały muzyki do **krótkiego treningu** i musiały pomijać utwory na znalezionej playliście. To najkonkretniejszy przypadek z rozmowy, ale pojedyncza obserwacja nie potwierdza jeszcze segmentu.

## Problem matrix

Oceny są wstępne, a wartości czasu/kosztu nie zostały zmierzone.

| Problem | Trigger | Obecne rozwiązanie | Wartość do sprawdzenia | Impact | Confidence | Ease testu |
|---|---|---|---|---:|---:|---:|
| Utwory na playliście nie pasują do aktualnego nastroju | Potrzeba muzyki „na teraz” | Wyszukiwanie playlisty i pomijanie utworów | Czas do pierwszego trafnego utworu | 5 | 2 | 7 |
| Trudno odkryć nowy tytuł bez zmiany preferowanego brzmienia | Chęć nowości | Podążanie za tym samym artystą lub znana playlista | Czy użytkownik chce podobny dźwięk, a nie tylko artystę | 4 | 1 | 6 |
| Brak tytułu/artysty utrudnia wyszukanie konkretnego utworu | Użytkownik pamięta emocję, nie nazwę | Opis słowny lub losowe wyszukiwanie | Czy aplikacja faktycznie skraca poszukiwanie | 4 | 1 | 6 |

Wyniki należy zmienić po rozmowach o rzeczywistych zachowaniach. Nie zakładaj gotowości do płacenia.

## Pytania do wywiadów — nie pytaj, czy pomysł się podoba

1. Opowiedz o ostatnim razie, kiedy szukałaś/eś muzyki do konkretnej sytuacji.
2. Co robiłaś/eś krok po kroku i gdzie szukałaś/eś?
3. Ile utworów pominęłaś/eś, zanim znalazłaś/eś właściwy?
4. Co konkretnie oznaczało „nie pasował do mojego humoru”?
5. Czy chciałaś/eś nowego utworu o podobnym brzmieniu, muzyki do nastroju, czy czegoś do aktywności? Co było ważniejsze?
6. Czy wróciłaś/eś do znalezionego utworu lub zapisałaś/eś go?
7. Jak często taka sytuacja się powtarza?

## Priorytet badania

Przeprowadź 5–10 krótkich wywiadów z osobami z jednego kontekstu. Najpierw zbierz opowieść o ostatnim epizodzie, dopiero potem pokaż prototyp. Porównaj trzy hipotezy: dobór do nastroju, odkrywanie nowego utworu o znanym brzmieniu i szybki wybór na trening.

## [RISKS]

- „Ktokolwiek” nie jest segmentem, do którego można skutecznie dotrzeć ani dla którego można zaprojektować jeden przepływ.
- Nie wiadomo, czy brak pamięci tytułów jest głównym problemem, czy tylko elementem szerszego odkrywania muzyki.
- Jedna sytuacja treningowa nie uprawnia do uogólnienia na wszystkich użytkowników.
- Aplikacja jest po angielsku, planowany rynek globalny, a polskie piosenki nie są uwzględnione; brak potwierdzenia, że testerzy odpowiadają temu rynkowi.
- Użytkowniczka nie ma obecnie dostępu do dotychczasowych testerów; kanał rekrutacji nowych osób jest nieustalony.

## Następny krok

Wybierz po wywiadach jeden segment i jedno zadanie, a potem oceń, czy obecna wersja MVP rzeczywiście je rozwiązuje.
