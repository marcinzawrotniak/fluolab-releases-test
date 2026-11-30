# FluoLab – pliki do pobrania (wersja testowa)

Program do analizy obrazów mikroskopii fluorescencyjnej: przeglądanie kanałów, segmentacja obiektów (także AI –
Cellpose), pomiary, kolokalizacja, śledzenie, bramkowanie obiektów, raporty ze statystyką i pełny dziennik operacji.

To repozytorium zawiera **tylko gotowe programy** do pobrania – bez kodu źródłowego.
**Pobieranie:** [Releases → najnowsza wersja](../../releases/latest) → sekcja **Assets**.

| System | Plik |
|---|---|
| Windows (najprościej) | `FluoLab-windows-instalator.exe` |
| Windows, wersja przenośna (bez instalacji) | `FluoLab-windows.zip` |
| Mac z procesorem Apple (M1 i nowsze) | `FluoLab-macOS-AppleSilicon.dmg` |

**Windows – biblioteki AI dobierane do komputera:** jeden program dla wszystkich komputerów. Przy pierwszym
uruchomieniu FluoLab sprawdza kartę graficzną i pobiera wersję bibliotek AI, która będzie na nim działać
najszybciej – z obsługą kart NVIDIA (od GTX 9xx do RTX 50) albo na procesor.

**Zasady naukowe:** pomiary zawsze na surowych danych · plik oryginalny nigdy nie jest nadpisywany ·
każda operacja trafia do dziennika (z parametrami, sumą SHA-256 plików i wersjami bibliotek).

---

## Jak zainstalować FluoLab

Nie trzeba instalować Pythona ani niczego innego – w paczce jest wszystko.
Pliki do pobrania: strona projektu na GitHubie → **Releases** (po prawej) → najnowsza wersja → **Assets**.

---

### Mac

**Wymagania:** Mac z procesorem Apple (M1, M2, M3, M4 …), macOS 14 Sonoma lub nowszy.
Jak sprawdzić:  (jabłko w lewym górnym rogu) → **Ten Mac** → przy „Układ” / „Chip” ma być napisane „Apple …”.
Na starszych Macach z procesorem Intel FluoLab nie działa.

#### Instalacja (5 minut)

1. Pobierz plik **`FluoLab-macOS-AppleSilicon.dmg`** (ok. 400 MB). Trafi do folderu **Pobrane**.
2. Kliknij go dwa razy. Otworzy się okno z ikoną FluoLab i folderem **Aplikacje**.
3. **Przeciągnij ikonę FluoLab na folder Aplikacje.** Poczekaj, aż kopiowanie się skończy.
4. Zamknij to okno. W Finderze, po lewej, obok „FluoLab” kliknij strzałkę ⏏ (wysuń).
   Plik `.dmg` z folderu Pobrane można teraz usunąć.

#### Pierwsze uruchomienie (tylko raz)

FluoLab nie jest podpisany przez Apple, dlatego macOS za pierwszym razem go zablokuje.
To normalne dla programów naukowych spoza App Store.

1. Otwórz **Finder → Aplikacje** i kliknij dwa razy **FluoLab**.
2. Pojawi się komunikat, że Apple nie może sprawdzić programu. Kliknij **Gotowe**
   (**nie** „Przenieś do Kosza”).
3. Otwórz  → **Ustawienia systemowe** → **Prywatność i ochrona**.
4. Przewiń **na sam dół**. Będzie tam zdanie o programie „FluoLab” i przycisk **Otwórz mimo to** – kliknij go.
5. Wpisz hasło do Maca (to samo, którym się logujesz) i jeszcze raz kliknij **Otwórz mimo to**.

Od teraz FluoLab otwiera się normalnie – z folderu Aplikacje, Launchpada albo Docka
(prawy przycisk na ikonie w Docku → Opcje → Zatrzymaj w Docku).

#### Gdyby to nie zadziałało – jedno polecenie w Terminalu

Jeśli nie ma przycisku „Otwórz mimo to” albo macOS pisze, że program jest „uszkodzony”:

1. Naciśnij **⌘ + spacja**, wpisz **Terminal** i naciśnij Enter.
2. Skopiuj poniższą linijkę, wklej ją do okna Terminala (⌘ + V) i naciśnij **Enter**:

   ```bash
   xattr -dr com.apple.quarantine /Applications/FluoLab.app
   ```

   Nic się nie wyświetli – to dobrze. To polecenie zdejmuje tylko znacznik „pobrane z internetu”
   z FluoLab; niczego nie instaluje ani nie zmienia w systemie.
3. Zamknij Terminal i uruchom FluoLab z folderu Aplikacje.

#### Aktualizacja i odinstalowanie

- **Nowa wersja:** pobierz nowy `.dmg` i przeciągnij FluoLab do Aplikacji → **Zastąp**.
  Ustawienia i modele zostają. Pierwsze uruchomienie może znów wymagać kroku „Otwórz mimo to”.
- **Odinstalowanie:** przeciągnij FluoLab z Aplikacji do Kosza. Ustawienia i pobrane modele AI
  są w folderze `~/Library/Application Support/FluoLab` (Finder → Idź → Idź do folderu…) – można go usunąć.

---

### Windows

**Najprościej – instalator:** pobierz **`FluoLab-windows-instalator.exe`**, kliknij dwa razy i przejdź przez
kreator („Dalej”). Nie są potrzebne uprawnienia administratora. FluoLab pojawi się w menu Start; odinstalowanie:
Ustawienia → Aplikacje. Jeśli pojawi się „System Windows ochronił ten komputer”: **Więcej informacji** →
**Uruchom mimo to**.

**Biblioteki AI (dobierane do komputera):** przy pierwszym uruchomieniu FluoLab sprawdza kartę graficzną
i proponuje pobranie bibliotek PyTorch, które będą na nim działać najszybciej – z obsługą karty NVIDIA
(od GTX 9xx do RTX 50) albo wersję na procesor (ok. 120 MB). Wersja dla kart NVIDIA ma ok. 2–2,5 GB.
Wystarczy kliknąć **Pobierz i zainstaluj**, a potem **Uruchom program ponownie**. Później: **Pomoc → Biblioteki AI
i karta graficzna** – tam jest też diagnoza („czy AI liczy na karcie, a jeśli nie – dlaczego”) i instalacja
z plików pobranych ręcznie (komputer bez internetu). Jeśli program podpowie aktualizację sterownika NVIDIA:
nvidia.com/drivers.

**Wersja przenośna (bez instalacji):**

1. Pobierz **`FluoLab-windows.zip`**.
2. Prawy przycisk na pobranym pliku → **Wyodrębnij wszystkie…** → np. do folderu Dokumenty.
3. W rozpakowanym folderze `FluoLab` kliknij dwa razy **FluoLab.exe**.
4. Jeśli pojawi się niebieskie okno „System Windows ochronił ten komputer”:
   kliknij **Więcej informacji** → **Uruchom mimo to**. Tylko za pierwszym razem.
5. Wygodnie: prawy przycisk na FluoLab.exe → **Wyślij do → Pulpit (utwórz skrót)**.

---

### Dobrze wiedzieć

- Segmentacja AI (Cellpose) przy pierwszym użyciu pobiera model z internetu (ok. 1 GB) – potrzebne jest połączenie.
- Na Macu z procesorem Apple obliczenia AI idą na karcie graficznej (MPS) automatycznie.
- Folderów z danymi lepiej nie trzymać tylko „w chmurze” (OneDrive / iCloud bez pobrania na dysk) –
  program musi czytać całe pliki.
