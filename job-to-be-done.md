# AI Music Profiler — Job To Be Done

**Etap:** hipoteza; nie przeprowadzono serii wywiadów JTBD.  
**Dostępny sygnał:** jeden opis przypadku — osoba szukała szybkiego utworu na krótki trening, a znaleziona playlista nie pasowała w całości. To za mało, by stwierdzić, że jest to powtarzalny problem.

## Summary

- **Hipoteza problemu:** w konkretnej sytuacji użytkownik chce szybko znaleźć jeden nowy utwór, którego energia i brzmienie pasują do chwili, bez przeglądania całej playlisty.
- **Target ICP:** niepotwierdzony; kandydatem do wywiadów są osoby, które w ostatnim tygodniu samodzielnie szukały muzyki do krótkiego treningu.
- **Top insight:** na razie znamy tylko przykład niedopasowanej playlisty. Nie wiemy, czy problemem był czas, energia utworów, powtarzalność, czy po prostu niechęć do playlist.

## Job Snapshot — pojedynczy przykład do weryfikacji

| Element | Wstępny zapis | Pewność |
|---|---|---:|
| Context — kiedy | Przed krótkim treningiem | Niska |
| Motivation — dlaczego | Potrzeba szybkiego wyboru pasującego utworu | Niska |
| Desired outcome — sukces | Jeden utwór, który użytkownik zaakceptuje i odtworzy | Niska; kryterium trzeba doprecyzować |
| Current solution | Wyszukanie playlisty i pomijanie niepasujących utworów | Niska; pojedynczy opis |
| Barriers | Playlista nie pasuje w całości; dokładny powód nieznany | Niska |
| Trigger | Zbliżający się trening | Niska |
| Wartość w liczbach | Nie zmierzono czasu, liczby pominięć ani kosztu | Brak danych |
| Confidence | 2/10 — anegdota, bez obserwacji i telemetry | 2 |

## Jobs i outcomes — hipotezy

1. **Functional:** znaleźć utwór do konkretnej aktywności, zanim aktywność się rozpocznie.
2. **Emotional:** poczuć, że muzyka pasuje do aktualnego stanu, zamiast walczyć z playlistą.
3. **Discovery:** odkryć nowy utwór bez znajomości tytułu lub gatunku.

Do pomiaru użyj outcomes zamiast pytania „czy podoba Ci się pomysł?”:

- czas od rozpoczęcia szukania do odtworzenia pierwszego zaakceptowanego utworu;
- liczba pominiętych propozycji;
- ocena dopasowania 1–5 i przyczyna oceny;
- odsetek osób proszących o kolejny utwór;
- dobrowolny powrót po 7 dniach.

## Core JTBD — wersja testowa

> Kiedy rozpoczynam krótki trening i nie chcę przeglądać całej playlisty, chcę szybko znaleźć jeden nowy utwór o odpowiedniej energii, żebym mógł/mogła zacząć ćwiczyć bez dalszego szukania.

To robocze zdanie do rozmów, nie potwierdzony job.

## Skrypt wywiadu

1. Opowiedz o ostatnim razie, kiedy szukałaś/eś muzyki do treningu. Kiedy to było?
2. Co dokładnie zrobiłaś/eś od pierwszego otwarcia aplikacji do rozpoczęcia odtwarzania?
3. Jak wybierałaś/eś playlistę lub utwór? Jakie słowa wpisałaś/eś?
4. Ile utworów pominęłaś/eś i ile minut zajęło szukanie?
5. Co konkretnie sprawiło, że utwór nie pasował: tempo, energia, nastrój, wykonawca czy coś innego?
6. Co zrobiłaś/eś, gdy pierwsza playlista nie pasowała? Czy zmieniłaś/eś metodę?
7. Czy zdarza się to co tydzień, rzadziej, czy był to wyjątkowy przypadek?
8. Czy możesz odtworzyć ostatnie wyszukiwanie lub pokazać playlistę, której użyłaś/eś?
9. Czy zapłaciłaś/eś kiedyś za rozwiązanie tego problemu albo za narzędzie muzyczne? Za co konkretnie?

## Minimum walidacji

- Zebrać 5–10 snapshotów z rzeczywistych, niedawnych przypadków.
- Wykonać co najmniej 2 rozmowy z osobami spoza najbliższego zespołu projektowego.
- Nie pokazywać prototypu przed opisem obecnego zachowania.
- Nie uznawać deklarowanego zainteresowania za dowód gotowości do płacenia.

## [RISKS]

- Pamięć użytkownika może zniekształcić czas i liczbę pominięć.
- Użytkownik może chcieć playlisty albo konkretnego utworu, a nie narzędzia rekomendacyjnego.
- Trening może być jednorazowym przykładem, nie segmentem o wysokiej częstotliwości.
- Brak legalnego katalogu może uniemożliwić realizację jobu w produkcie.

## Następny krok

Po 5–10 rozmowach wybierz jeden job i zaktualizuj kryteria MVP w [mvp-scoping.md](./mvp-scoping.md). Kiedy ostatnio sama szukałaś muzyki do konkretnej sytuacji i co wtedy zrobiłaś krok po kroku?
