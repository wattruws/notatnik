# Notatnik

Prosty notatnik desktopowy w Avalonia. Wymaga .NET 10 SDK; projekt jest w
`rundy/runda 4/notatnik/notatnik.csproj`.

## Zapis notatek

Notatki trafiają do pliku `notatki.md` obok pliku projektu. Każdy wpis ma
nagłówek z datą, godziną i tytułem, a treść może zawierać wiele linii:

```text
## 2026-09-08 14:32 — Zakupy
mleko
chleb

## 2026-09-07 09:15 — Pomysł na projekt
minutnik z historią sesji
```

Plik jest zapisywany jako UTF-8. Wpisy są sortowane od najnowszego; przy
błędzie zapisu aplikacja wyświetla powód pod przyciskiem, a lista pozostaje
bez zmian.

## Notatki z ćwiczenia

`rundy/runda-4.md` zawiera plik wytworzony przez uruchomioną aplikację po
zapisaniu dwóch przykładowych notatek. Sprawdzono też pięć kolejnych zapisów:
wszystkie wpisy pozostały w pliku, najnowszy był pierwszy, a polskie znaki
zostały zachowane. Próba zapisu do pliku tylko do odczytu pokazała komunikat
pod przyciskiem, nie zmieniła listy ani pliku tymczasowego; po zdjęciu
atrybutu zapis znów działał.

W repozytorium nie ma kopii wyników rund 1–3, rundy 5 ani powtórnego
uruchomienia. Nie dopisano ich z pamięci ani nie zastąpiono wymyślonymi
wynikami, więc porównania tych plików nie da się odtworzyć. Niedeterministyczność
modelu mogła odpowiadać za część różnic między rundami 1–4, ale bez zachowanych
wyników nie da się oddzielić jej wpływu od zmian w prośbie.

## Wskazówka dotycząca promptów

GitHub zaleca dzielenie dużych zadań na mniejsze, jednoznaczne kroki
([Prompt engineering for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-engineering),
odczytano 29 października 2026). W przypadku notatnika warto osobno opisać
format pliku, kolejność wpisów i obsługę błędu; ułatwia to sprawdzenie każdej
z tych właściwości zamiast oceny całej aplikacji naraz.

GitHub zaleca też używanie instrukcji repozytorium, by przekazywać Copilotowi
stały kontekst projektu ([Adding repository custom instructions for GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions),
odczytano 5 listopada 2026). Dla notatnika oznacza to, że w kolejnych rundach
stałe wymagania formatu i testowania można trzymać w instrukcjach repozytorium,
zamiast przepisywać je do każdej prośby.
