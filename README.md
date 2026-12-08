# Notatnik v2

## Kryteria w formie Kiedy ... to ...

1. **Polskie znaki.** Kiedy zapiszę notatkę z polskim znakiem „Żółć”, to zarówno plik, jak i lista pokazują ten znak bez zamiany na krzaczki. Sprawdzenie: zapisać notatkę, otworzyć plik i porównać tytuł na liście.
2. **Aktualna lista.** Kiedy zapiszę nową notatkę, to lista od razu pokazuje ją jako pierwszą bez ponownego uruchamiania programu. Sprawdzenie: zapisać notatkę i spojrzeć na pierwszą pozycję listy.
3. **Bezpieczny zapis.** Kiedy zapisuję notatkę poprawnie zakończoną operacją programu, to wcześniejsze wpisy pozostają w pliku i nowy wpis nie zastępuje żadnego istniejącego. Sprawdzenie: zapisać kilka notatek i sprawdzić, że wszystkie nagłówki nadal istnieją. **Decyzja do ustalenia:** jakie zachowanie jest oczekiwane przy błędzie zapisu lub zablokowanym pliku.
4. **Pusta notatka.** Kiedy tytuł notatki jest pusty, to zapis nie zmienia pliku. Sprawdzenie: porównać datę modyfikacji i zawartość pliku przed i po próbie zapisu.
5. **Ponowne uruchomienie.** Kiedy zamknę i ponownie uruchomię program, to lista pokazuje wszystkie i tylko te notatki, które znajdują się w pliku. Sprawdzenie: policzyć nagłówki `##` w pliku i pozycje na liście.

## Prompt rozsortowany do czterech plików

- **Konstytucja:** Określ stałe zasady projektu, które będą obowiązywać każdą funkcję: format danych, brak sieci i usług zewnętrznych, brak dodatkowych bibliotek oraz wymaganie polskich znaków.
- **Specyfikacja:** Zapisz cel notatnika, użytkownika, oczekiwane działania, czego program nie będzie robił, kryteria akceptacji oraz wszystkie nierozstrzygnięte pytania bez nazw klas i plików kodu.
- **Plan:** Po zapisie specyfikacji i konstytucji rozpisz konkretne pliki kodu i kolejność ich utworzenia, sprawdzenie zgodności z konstytucją oraz rzeczy świadomie pozostawione poza zakresem.
- **Zadania:** Rozbij plan na małe kroki odpowiadające pojedynczym commitom i przy każdym zapisz jedno konkretnie sprawdzalne zdanie „Gotowe, gdy”.

W podanym początku na liście promptów brakowało osobnego pliku `konstytucja.md`. Brak tego rozdzielenia skłaniał agentów do mieszania stałych zasad projektu z zachowaniami jednej funkcji i przenoszenia decyzji do `DECISIONS.md`; w repozytoriach trzech agentów oznaczało to, że takie same zasady były powtarzane, rozszerzane lub gubione między promptami zamiast być jednym źródłem prawdy.

## Niejasność do decyzji

Jeśli zapis ma działać przy zablokowanym lub jednocześnie otwartym pliku, projekt powinien najpierw otrzymać decyzję w specyfikacji: np. nie zmieniać pliku i poinformować użytkownika albo ponawiać próbę zapisu. Bez tej decyzji nie da się napisać jednoznacznego kryterium akceptacji ani planu obsługi błędu.
