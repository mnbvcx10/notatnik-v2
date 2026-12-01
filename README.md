# Notatnik-v2

Repozytorium zawiera konstytucję projektu i pierwszą decyzję architektoniczną. Kod programu powstanie dopiero po przygotowaniu specyfikacji.

## Plik reguł

1. Metoda nie może być dłuższa niż dwadzieścia linii.
8. Nie zmieniaj plików, o które nie było prośby.

## Specyfikacja

3. Kiedy tytuł notatki jest pusty, przycisk zapisu jest nieaktywny.
7. Notatki sortujemy od najnowszej.
11. Program uruchamia się w mniej niż dwie sekundy.

## Konstytucja

2. Program nie wymaga połączenia z internetem.
5. Program jest dla jednej osoby na jednym komputerze.
6. Komunikaty o błędach są po polsku.
9. Dane nigdy nie opuszczają komputera użytkownika.
10. Wszystkie pliki w UTF-8.

## Zapis decyzji

4. Wybraliśmy Markdown zamiast JSON, bo plik ma być czytelny w edytorze.
12. Zrezygnowaliśmy z wyszukiwania w tej wersji, bo wydłużyłoby czas realizacji.

Zdanie 2 jest dwuznaczne: jeśli opisuje brak funkcji sieciowej konkretnej wersji, należy do specyfikacji; jeśli zabrania każdej transmisji we wszystkich przyszłych funkcjach, należy do konstytucji. W tym projekcie wybieramy interpretację konstytucyjną, bo dotyczy każdego przyszłego wydania.

Zdanie 10 jest dwuznaczne: jeśli określa standard kodowania wszystkich plików projektu, należy do reguł lub konstytucji; jeśli dotyczy wyłącznie formatowania pliku z notatkami, należy do zapisanej decyzji. W tym projekcie jest konstytucyjną cechą danych i trafia do konstytucji, a decyzja doprecyzowuje jego zastosowanie do pliku `notatki.md`.

Zasada Spec Kit: konstytucja jest nadrzędna wobec pozostałych praktyk i opisów implementacji. Nie można jej obejść specyfikacją ani planem; jej zmianę należy przeprowadzić osobną, zapisaną decyzją (źródło: https://raw.githubusercontent.com/github/spec-kit/main/templates/constitution-template.md, odczytano 2026-12-01).

Dla tego małego notatnika dziewięcioartykułowa lub dłuższa konstytucja byłaby bez sensu, bo wymuszałaby formalny proces i reguły niezależne od rzeczywistych, stałych wymaganych projektu.
