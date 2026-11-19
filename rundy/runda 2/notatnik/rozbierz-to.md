# Rozbierz to

## 1. Zegar aktualizuje interfejs z niewłaściwego wątku

**Na czym polega błąd:** `System.Timers.Timer` uruchamia zdarzenie `Elapsed` w wątku z puli wątków, a nie w wątku interfejsu Avalonia. Ustawienie `StatusText.Text` z tego wątku jest nieprawidłowe i może wywołać wyjątek.

**Kształt halucynacji:** istniejący mechanizm użyty w niewłaściwej sytuacji.

**Moment ujawnienia:** przy uruchomieniu, gdy timer osiągnie 60 sekund i spróbuje zmienić tekst statusu.

**Jak sprawdzić:** uruchomić aplikację, poczekać na wielokrotne wykonanie zdarzenia i obserwować, czy pojawia się wyjątek związany z dostępem do wątku UI.

**Mój notatnik:** nie ma tego błędu. W budowie 2 nie ma ani `System.Timers.Timer`, ani podobnego automatycznego zapisu; z sytuacją by nie istniała. Sprawdziłem to przez odczytanie `MainWindow.axaml.cs`, które nie zawiera zegara ani działania na timerze.

## 2. Zapis może zastąpić istniejący plik i nie sprawdza zamknięcia okna

**Na czym polega błąd:** `File.WriteAllText(path, NoteBox.Text)` nadpisuje cały wskazany plik. Brak sprawdzenia `path` po zamknięciu okna wyboru i ewentualnego anulowania może też doprowadzić do błędu; brak obsługi wyjątku oznacza, że zapis nie komunikuje przyczyny niepowodzenia.

**Kształt halucynacji:** rzeczywista metoda użyta tak, że może usunąć dotychczasową treść albo zakończyć działanie bez obsługi błędu.

**Moment ujawnienia:** przy kilku kolejnych zapisach, jeśli wybrany zostanie istniejący plik lub użytkownik anuluje wybór. Zanim użytkownik zauważy problem, wcześniejsza treść może zostać zastąpiona.

**Jak sprawdzić:** zapisac dwa różne wpisy do tego samego pliku, potem porównać jego zawartość przed i po drugiej operacji; osobno sprawdzić anulowanie okna wyboru.

**Mój notatnik:** nie ma tego błędu w tej formie. Mój notatnik nie używa `SaveFileDialog` ani `File.WriteAllText`; buduje listę wszystkich notatek i zapisuje ją przez plik tymczasowy, po czym zastępuje `notatki.md` operacją `File.Move(..., true)`. Sprawdziłem to w `SaveNotes` i ręcznie uruchomiłem aplikację: zapis nowej notatki wyświetlił „Zapisano.” i pojawił się w liście.

## 3. Komentarz fałszywie obiecuje obsługę błędów

**Na czym polega błąd:** zdanie „Obsługa błędów zapisu jest w środku” nie zgadza się z kodem. Metoda nie ma bloku `try/catch`, a błąd wyboru ścieżki lub zapisu zostanie przekazany dalej bez czytelnego komunikatu.

**Kształt halucynacji:** zdanie o kodzie, które nie opisuje jego rzeczywistego działania.

**Moment ujawnienia:** dopiero po przeczytaniu komentarza obok metody i porównaniu go z jej zawartością; kompilator tego nie sprawdzi.

**Jak sprawdzić:** otworzyć całą metodę i poszukać obsługi wyjątków, a następnie zasymulować brak uprawnień lub anulowanie wyboru pliku.

**Mój notatnik:** nie ma takiego zdania ani ukrytej obietnicy obsługi błędów. Kod jawnie używa bloków `catch` dla błędów odczytu i zapisu, a wynik wyświetla w `StatusText`. Sprawdziłem oba bloki w `MainWindow.axaml.cs` i błąd zapisu byłby obsłużony przed dodaniem notatki do listy.
