# Dziennik weryfikacji

## 2026-11-19 — budowa 2

- Sprawdzone: co zostało przyjęte bez sprawdzenia w budowie 2.
- Wynik: w poprzednich rundach nie prowadzono dziennika ani zapisanych wyników uruchamiania i zapisu; zgodnie z załączonymi materiałami nie wiadomo, czy wcześniejsze wersje budowy 2 przeszły te sprawdzenia.
- Nie wiadomo: jakie dokładne ręczne testy wykonywano przed dzisiejszą weryfikacją i czy poprzednia wersja budowy 2 miała błąd przy błędzie zapisu.

## 2026-11-19 — dzisiejsza weryfikacja notatnika

- Sprawdzone: `dotnet build` dla `rundy/runda 2/notatnik/notatnik.csproj`.
- Wynik: budowa zakończyła się sukcesem, 0 błędów i 0 ostrzeżeń.
- Sprawdzone: uruchomienie aplikacji w systemie Windows i zapisanie notatki przez przycisk „Zapisz notatkę”.
- Wynik: aplikacja uruchomiła się, zapis nowej notatki wyświetlił „Zapisano.” i nowy wpis pojawił się na liście; tekst zawierał polski znak „ż”.
- Sprawdzone: zgodność zapisanej notatki z opisem działania notatnika.
- Wynik: wpis ma tytuł w jednej linii, treść w jednym wpisie i jest widoczny jako najnowszy na liście.
- Nie wiadomo: jak aplikacja zachowa się, gdy plik `notatki.md` zostanie jednocześnie otwarty i zablokowany przez inny program.

## Nazwa do sprawdzenia w dokumentacji

- Nazwa: `UTF8Encoding` — klasa użyta w `Utf8WithoutBom = new(false, true)`.
- Dokumentacja: [UTF8Encoding Class (System.Text) — Microsoft Learn](https://learn.microsoft.com/dotnet/api/system.text.utf8encoding?view=net-10.0)
- Data odczytu: 2026-11-19.
- Co robi: reprezentuje kodowanie UTF-8; argument `false` oznacza brak BOM, a `true` w tym konstruktorze żąda zgłaszania nieprawidłowego tekstu zamiast jego cichego zastępowania.
