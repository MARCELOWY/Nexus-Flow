<p align="center">
  <img src="assets/nexus-flow-banner-wide.svg" alt="Nexus Flow Banner" width="100%" />
</p>

<p align="center">
  <img src="assets/nexus-flow-wizard-small.svg" alt="Nexus Flow Logo" width="96" />
</p>

<h1 align="center">Nexus Flow</h1>

<p align="center">
  <strong>Desktopowe centrum sterowania systemem i narzędzi użytkowych dla systemu Windows</strong>
</p>

<p align="center">
  <a href="../../releases/latest">Pobierz najnowsze wydanie</a>
  ·
  <a href="#kluczowe-funkcjonalności">Funkcjonalności</a>
  ·
  <a href="#instalacja-i-aktualizacje">Instalacja</a>
  ·
  <a href="#architektura-i-bezpieczeństwo">Architektura</a>
</p>

---

**Nexus Flow** to aplikacja desktopowa typu *System Dashboard & Utility* dla systemu Windows, zbudowana na bazie Electron. Łączy podgląd parametrów systemu w czasie rzeczywistym, sterowanie dźwiękiem, optymalizację pod gry, lokalne integracje oraz szybkie skrypty konserwacyjne w jednym, spójnym interfejsie.

> Projekt ma charakter zamknięty (non-open-source). Dystrybucja binarna oraz paczki instalacyjne publikowane są w sekcji Releases.

## Pobieranie

Najnowszą paczkę instalacyjną dla systemu Windows znajdziesz na stronie wydań:

* **[Pobierz z Releases (latest)](../../releases/latest)**

Po pobraniu instalatora uruchom kreator i przejdź przez kolejne etapy konfiguracji (*Powitanie → Opcje → Postęp → Gotowe*).

## Kluczowe funkcjonalności

* **System Monitoring** — podgląd obciążenia CPU, RAM, dysku oraz czasu pracy systemu na żywo.
* **Audio Management** — sterowanie głośnością (Master i mikrofon), automatyczne wyciszanie (*auto-ducking*) oraz profile dźwiękowe (np. *Tryb Nocny*, *Tryb Gra*).
* **Game Mode** — przełączanie planu zasilania, wyciszanie powiadomień oraz zamykanie zbędnych procesów w tle na czas rozgrywki.
* **Integracje (Wrapped)** — monitorowanie sesji Spotify (przez Windows Media Session) oraz lokalny odczyt statystyk Steam (pliki `.vdf` i `.acf`).
* **Moduł Spicetify** — automatyzacja instalacji i aktualizacji motywów oraz wtyczek dla Spotify.
* **Automatyzacja i skrypty** — szybkie czyszczenie plików tymczasowych, odświeżanie DNS oraz restart Eksploratora Windows.
* **Dynamiczne motywy** — schematy kolorystyczne i efekty cząsteczek sterowane konfiguracją (`assets/theme.json`), dopasowane do pór roku lub wydarzeń.

## Instalacja i aktualizacje

Aplikacja posiada wbudowany moduł instalacyjny oraz mechanizm aktualizacji automatycznych:

* **Instalator (`installer/ui/index.html`)** — obsługuje pełny proces wdrożenia na stanowisku.
* **Updater (`installer/ui/updater.html`)** — zarządza etapami `relaunch`, `copy` oraz `finish` bez ręcznego przepisywania plików.
* **Konfiguracja użytkownika** — zapisywana w `%APPDATA%` z wykorzystaniem mechanizmu *deep merge* (`modules/config.js`), dzięki czemu aktualizacje nie nadpisują wybranych ustawień.

## Architektura i bezpieczeństwo

* **Stos:** Electron, HTML5, CSS3 (zmienne), Vanilla JavaScript, Node.js.
* **Model Zero Trust (IPC):** proces renderowania nie ma bezpośredniego dostępu do API Node.js; operacje systemowe przechodzą przez `contextBridge` i `ipcRenderer`.
* **Sterowanie stanem i UI:** przełączanie widoków przez `data-view` i `data-pane`, motywy przez `dataset.theme`, blokada interakcji podczas operacji asynchronicznych przez stan `.busy`.

## Struktura katalogów

| Ścieżka | Rola |
| :--- | :--- |
| `src/` | Główne widoki aplikacji (`index.html`, `centrum.html`, `nexusflow.html`). |
| `modules/` | Logika biznesowa i zarządzanie konfiguracją (`config.js`). |
| `installer/` | Interfejs instalatora, moduł aktualizacji oraz most komunikacyjny (`preload.js`). |
| `assets/` | Zasoby graficzne (`nexus-flow-banner-wide.svg`, `nexus-flow-wizard-small.svg`) oraz `theme.json`. |
