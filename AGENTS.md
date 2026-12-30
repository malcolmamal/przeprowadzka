# Przeprowadzka

Wspólny projekt dwóch osób. Planujemy w nim przeprowadzkę ze starego mieszkania do nowego. Pracujemy na zmianę, każde ze swojego komputera i ze swoim agentem.

## Język

Pliki, commity i odpowiedzi piszemy po polsku.

## Git

Po każdej zmianie w plikach zrób commit i push, bez pytania o zgodę. Druga osoba widzi tylko to, co jest na GitHubie.

1. Przed rozpoczęciem pracy uruchom `git pull --rebase`.
2. Wprowadź zmianę.
3. Dodaj do commita tylko pliki, które dotyczą tej zmiany. Opisz ją jednym krótkim zdaniem.
4. Uruchom `git push`. Pracujemy bezpośrednio na gałęzi `main`.

Jeśli push zostanie odrzucony, uruchom `git pull --rebase` i spróbuj ponownie. Przy konflikcie zachowaj zmiany obu osób. Gdy się wykluczają, zapytaj, która wersja jest właściwa. Nie używaj `git push --force`.

## Dane prywatne

Repozytorium jest publiczne, więc każdy może przeczytać pliki i całą historię commitów. Dopóki tak jest, nie zapisuj w nim:

- adresów mieszkań i dokładnej daty przeprowadzki
- numerów telefonów, PESEL, dokumentów i kont bankowych
- umów, skanów, haseł i kodów do drzwi

Jeśli zadanie wymaga takich danych, najpierw powiedz o tym i zapytaj, co zrobić. Usunięcie pliku w kolejnym commicie nie usuwa go z historii.
