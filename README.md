# Notatnik-v2

Repozytorium zawiera konstytucję projektu, pierwszą decyzję architektoniczną i specyfikację funkcji notatnika. Kod programu powstanie dopiero po przygotowaniu planu i zadań.

## Kryteria w formie Kiedy ... to ...

1. **Polskie znaki.** Kiedy zapiszę notatkę z polskim znakiem „Żółć”, to zarówno plik, jak i lista pokazują ten znak bez zamiany na krzaczki. Sprawdzenie: zapisać notatkę, otworzyć plik i porównać tytuł na liście.
2. **Aktualna lista.** Kiedy zapiszę nową notatkę, to lista od razu pokazuje ją jako pierwszą bez ponownego uruchamiania programu. Sprawdzenie: zapisać notatkę i spojrzeć na pierwszą pozycję listy.
3. **Bezpieczny zapis.** Kiedy zapisuję kilka notatek, to wcześniej zapisane wpisy pozostają w pliku i nowy wpis nie zastępuje żadnego istniejącego. Sprawdzenie: zapisać kilka notatek i sprawdzić, że wszystkie nagłówki nadal istnieją.
4. **Pusta notatka.** Kiedy tytuł notatki jest pusty, to zapis jest nieaktywny i nie zmienia pliku. Sprawdzenie: usunąć treść pola tytułu, sprawdzić przycisk i porównać datę modyfikacji pliku przed i po próbie zapisu.
5. **Ponowne uruchomienie.** Kiedy zamknę i ponownie uruchomię program, to lista pokazuje wszystkie i tylko te notatki, które znajdują się w pliku. Sprawdzenie: policzyć nagłówki `##` w pliku i pozycje na liście.

## Zapisane reguły i decyzje

- Stałe zasady są opisane w `konstytucja.md` i obowiązują każdą funkcję.
- Format pliku oraz kolejność wpisów są rozstrzygnięte w `decyzje/0001-format-pliku-notatek.md`.
- Szczegółowe wymagania funkcji znajdują się w `specs/001-notatnik/spec.md`.

## Prompt rozsortowany do czterech plików

- **Konstytucja:** Określ stałe zasady projektu, które będą obowiązywać każdą funkcję: format danych, brak sieci i usług zewnętrznych, brak dodatkowych bibliotek oraz wymaganie polskich znaków.
- **Specyfikacja:** Zapisz cel notatnika, użytkownika, oczekiwane działania, czego program nie będzie robił, kryteria akceptacji oraz wszystkie nierozstrzygnięte pytania bez nazw klas i plików kodu.
- **Plan:** Po zapisie specyfikacji i konstytucji rozpisz konkretne pliki kodu i kolejność ich utworzenia, sprawdzenie zgodności z konstytucją oraz rzeczy świadomie pozostawione poza zakresem.
- **Zadania:** Rozbij plan na małe kroki odpowiadające pojedynczym commitom i przy każdym zapisz jedno konkretnie sprawdzalne zdanie „Gotowe, gdy”.

W podanym początku na liście promptów brakowało osobnego pliku `konstytucja.md`. Brak tego rozdzielenia skłaniał agentów do mieszania stałych zasad projektu z zachowaniami jednej funkcji i przenoszenia decyzji do `DECISIONS.md`; w repozytorium trzech agentów oznaczało to powtarzanie, rozszerzanie lub gubienie tych samych zasad zamiast utrzymywania jednego źródła prawdy.

## Niejasności do decyzji

Co powinno się stać, gdy plik notatek jest jednocześnie otwarty i zablokowany do zapisu przez inną aplikację, pozostaje [do ustalenia] w specyfikacji. Jeśli zapis ma działać przy zablokowanym pliku, wymagany jest osobny sposób obsługi błędu: np. pozostawić plik bez zmian i poinformować użytkownika albo ponawiać próbę zapisu.
