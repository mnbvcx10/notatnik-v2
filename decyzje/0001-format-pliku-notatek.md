# 0001 - Format pliku z notatkami

**Kontekst:** notatki muszą pozostać czytelne w zwykłym edytorze (konstytucja, punkt 2), a poprzednia praca nad notatnikiem nie doprecyzowała trwałego formatowania ani sposobu porządkowania wpisów. Potrzebny jest prosty format, który można sprawdzić bez uruchamiania programu.

**Decyzja:** dane będą zapisane w jednym pliku `notatki.md`. Każda notatka ma nagłówek `## RRRR-MM-DD HH:MM - tytul`, a jej treść znajduje się pod nagłówkiem. Nowe wpisy są dopisywane na początek pliku, więc najnowsza notatka jest pierwsza.

**Odrzucone:** JSON zostaje odrzucony, bo jest czytelny dla programu lepiej niż dla człowieka w edytorze. Jeden plik na notatkę zostaje odrzucony, bo po tygodniu prowadzi do wielu luźnych plików i utrudnia znalezienie całej kolekcji.

**Skutki:** format można przeglądać i poprawiać bez notatnika. Każdy zapis musi ponownie budować zawartość pliku albo przeprowadzać operację wstawienia nowej notatki na początek, co jest ważne dla kryteriów poprawności zapisu i kolejności.
