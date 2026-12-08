# 001 — Notatnik v2: zapis i przegląd notatek

## Cel
Jedna osoba zapisuje krótkie notatki i wraca do nich później. Program ma być prostszy i szybszy niż ręczne otwieranie pliku edytorem i nie może wykonywać żadnej operacji niedostępnej w zwykłym edytorze tekstu.

## Dla kogo
Dla osoby, która zapisuje kilka notatek dziennie po polsku na jednym komputerze i chce szybko wrócić do ich treści.

## Co robi
1. Program umożliwia wpisanie tytułu i treści notatki.
2. Program zapisuje notatkę i pokazuje ją na liście.
3. Lista pokazuje zapisane notatki od najnowszej do najstarszej.
4. Po ponownym uruchomieniu program odczytuje notatki zapisane na dysku.
5. Wybranie notatki na liście pokazuje jej treść.

## Czego nie robi
- Nie wyszukuje ani nie filtruje notatek.
- Nie edytuje, nie usuwa ani nie synchronizuje zapisanych notatek.
- Nie ma ustawień, wyboru motywu ani kont użytkowników.
- Nie wymaga internetu ani serwera.

## Kryteria akceptacji
K1. Kiedy zapiszę notatkę o tytule „Zakupy” i treści „mleko”, to notatka zostaje dopisana do pliku użytkownika jako nowy wpis zgodny z formatem Markdown, z datą i godziną, a wpis „mleko” znajduje się bezpośrednio pod nagłówkiem. Sprawdzenie: otworzyć plik notatek w edytorze i porównać nagłówek oraz treść.

K2. Kiedy zapiszę pięć notatek, to plik zawiera pięć nagłówków wpisów i pierwszy nagłówek od góry opisuje najbardziej późno zapisaną notatkę. Sprawdzenie: policzyć nagłówki zaczynające się od `##` i porównać kolejność z czasem zapisu.

K3. Kiedy zapiszę notatkę o tytule „Żółć”, to tytuł zapisuje się bez zmian i wygląda identycznie w pliku oraz na liście. Sprawdzenie: otworzyć plik i porównać wyświetlany tytuł.

K4. Kiedy zamknę program, uruchomię go ponownie i zliczę wpisy w pliku oraz pozycje na liście, to obie liczby są takie same. Sprawdzenie: policzyć nagłówki `##` w pliku i pozycje na liście.

K5. Kiedy tytuł notatki jest pusty, to przycisk zapisu jest nieaktywny i istniejący plik notatek nie ulega zmianie. Sprawdzenie: kliknąć pole tytułu, usunąć z niego treść, sprawdzić stan przycisku i porównać datę modyfikacji pliku.

K6. Kiedy plik z notatkami nie istnieje, to program uruchamia się z pustą listą i nie tworzy pliku przed pierwszym zapisem. Sprawdzenie: usunąć plik notatek, uruchomić program i obserwować listę oraz stan pliku przed i po pierwszym zapisie.

K7. Kiedy uruchomię polecenie budowania projektu, to budowanie kończy się bez błędów. Sprawdzenie: uruchomić `dotnet build` i sprawdzić wynik polecenia.

## Do ustalenia
- [DO USTALENIA] Co powinno się stać, gdy plik notatek jest jednocześnie otwarty i zablokowany do zapisu przez inną aplikację?
- [DO USTALENIA] Jak dokładnie ma wyglądać nagłówek daty i godziny wpisu w pliku, jeśli nie ustala tego osobna decyzja projektowa?
