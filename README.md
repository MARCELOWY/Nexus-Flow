<div align="center">

  <img src="assets/nexus-flow-banner-wide.svg" alt="Nexus Flow Banner" width="100%" />

  <br /><br />

  <img src="assets/nexus-flow-wizard-small.svg" alt="Nexus Flow Logo" width="84" />

  <h1>Nexus Flow</h1>
  <p><b>Desktopowe centrum sterowania systemem i narzędzi użytkowych dla systemu Windows</b></p>

  <p>
    <a href="../../releases/latest"><img src="https://img.shields.io/badge/Pobierz-Najnowsze_wydanie-000000?style=for-the-badge&logo=windows&logoColor=white" alt="Pobierz" /></a>
    <a href="#kluczowe-funkcjonalności"><img src="https://img.shields.io/badge/Platforma-Windows-1A1A1A?style=for-the-badge&logo=electron&logoColor=white" alt="Platforma" /></a>
    <a href="#architektura-i-bezpieczeństwo"><img src="https://img.shields.io/badge/Licencja-Closed_Source-333333?style=for-the-badge&logo=shield&logoColor=white" alt="Licencja" /></a>
  </p>

  <p>
    <a href="#kluczowe-funkcjonalności"><img src="https://img.shields.io/badge/Funkcjonalności-Sprawdź-111111?style=flat-square&logo=checkmarx&logoColor=FFFFFF" alt="Funkcjonalności" /></a>
    <a href="#instalacja-i-aktualizacje"><img src="https://img.shields.io/badge/Instalacja-Kreator_&_Updater-111111?style=flat-square&logo=githubactions&logoColor=FFFFFF" alt="Instalacja" /></a>
    <a href="#architektura-i-bezpieczeństwo"><img src="https://img.shields.io/badge/Architektura-Zero_Trust_IPC-111111?style=flat-square&logo=security&logoColor=FFFFFF" alt="Architektura" /></a>
  </p>

</div>

---

## O projekcie

**Nexus Flow** to aplikacja desktopowa typu *System Dashboard & Utility* dla systemu Windows, zbudowana na bazie **Electron**. Łączy podgląd parametrów systemu w czasie rzeczywistym, sterowanie dźwiękiem, optymalizację pod gry, lokalne integracje oraz szybkie skrypty konserwacyjne w jednym, spójnym interfejsie.

> Projekt ma charakter zamknięty (non-open-source). Dystrybucja binarna oraz paczki instalacyjne publikowane są w sekcji [Releases](../../releases/latest).

## Kluczowe funkcjonalności

| Moduł | Opis |
| :--- | :--- |
| **System Monitoring** | Podgląd obciążenia CPU, RAM, dysku oraz czasu pracy systemu na żywo. |
| **Audio Management** | Sterowanie głośnością (Master i mikrofon), automatyczne wyciszanie (*auto-ducking*) oraz profile dźwiękowe (np. *Tryb Nocny*, *Tryb Gra*). |
| **Game Mode** | Przełączanie planu zasilania, wyciszanie powiadomień oraz zamykanie zbędnych procesów w tle na czas rozgrywki. |
| **Integracje (Wrapped)** | Monitorowanie sesji Spotify (przez Windows Media Session) oraz lokalny odczyt statystyk Steam (pliki `.vdf` i `.acf`). |
| **Moduł Spicetify** | Automatyzacja instalacji i aktualizacji motywów oraz wtyczek dla Spotify. |
| **Automatyzacja i skrypty** | Szybkie czyszczenie plików tymczasowych, odświeżanie DNS oraz restart Eksploratora Windows. |
| **Dynamiczne motywy** | Schematy kolorystyczne i efekty cząsteczek sterowane konfiguracją (`assets/theme.json`), dopasowane do pór roku lub wydarzeń. |

## Stack technologiczny

<div align="center">
  <p>
    <img src="https://img.shields.io/badge/Electron-Desktop-000000?style=flat-square&logo=electron&logoColor=FFFFFF" alt="Electron" />
    <img src="https://img.shields.io/badge/HTML5-Markup-1A1A1A?style=flat-square&logo=html5&logoColor=FFFFFF" alt="HTML5" />
    <img src="https://img.shields.io/badge/CSS3-Variables-1A1A1A?style=flat-square&logo=css3&logoColor=FFFFFF" alt="CSS3" />
    <img src="https://img.shields.io/badge/JavaScript-Vanilla-1A1A1A?style=flat-square&logo=javascript&logoColor=FFFFFF" alt="JavaScript" />
    <img src="https://img.shields.io/badge/Node.js-Runtime-000000?style=flat-square&logo=nodedotjs&logoColor=FFFFFF" alt="Node.js" />
  </p>
</div>

## Struktura katalogów

| Ścieżka | Rola |
| :--- | :--- |
| `src/` | Główne widoki aplikacji (`index.html`, `centrum.html`, `nexusflow.html`). |
| `modules/` | Logika biznesowa i zarządzanie konfiguracją (`config.js`). |
| `installer/` | Interfejs instalatora, moduł aktualizacji oraz most komunikacyjny (`preload.js`). |
| `assets/` | Zasoby graficzne (`nexus-flow-banner-wide.svg`, `nexus-flow-wizard-small.svg`) oraz `theme.json`. |

## Szczegóły techniczne

<details id="instalacja-i-aktualizacje">
  <summary><b>Instalacja i aktualizacje</b></summary>
  <br />
  Aplikacja posiada wbudowany moduł instalacyjny oraz mechanizm aktualizacji automatycznych. Po pobraniu instalatora kreator prowadzi przez etapy: <i>Powitanie → Opcje → Postęp → Gotowe</i>.
  <ul>
    <li><b>Instalator (<code>installer/ui/index.html</code>)</b> — obsługuje pełny proces wdrożenia na stanowisku.</li>
    <li><b>Updater (<code>installer/ui/updater.html</code>)</b> — zarządza etapami <code>relaunch</code>, <code>copy</code> oraz <code>finish</code> bez ręcznego przepisywania plików.</li>
    <li><b>Konfiguracja użytkownika</b> — zapisywana w <code>%APPDATA%</code> z wykorzystaniem mechanizmu <i>deep merge</i> (<code>modules/config.js</code>), dzięki czemu aktualizacje nie nadpisują wybranych ustawień.</li>
  </ul>
</details>

<details id="architektura-i-bezpieczeństwo">
  <summary><b>Architektura i bezpieczeństwo</b></summary>
  <br />
  <ul>
    <li><b>Stos:</b> Electron, HTML5, CSS3 (zmienne), Vanilla JavaScript, Node.js.</li>
    <li><b>Model Zero Trust (IPC):</b> proces renderowania nie ma bezpośredniego dostępu do API Node.js; operacje systemowe przechodzą przez <code>contextBridge</code> i <code>ipcRenderer</code>.</li>
    <li><b>Sterowanie stanem i UI:</b> przełączanie widoków przez <code>data-view</code> i <code>data-pane</code>, motywy przez <code>dataset.theme</code>, blokada interakcji podczas operacji asynchronicznych przez stan <code>.busy</code>.</li>
  </ul>
</details>

## Pobieranie

Najnowszą paczkę instalacyjną dla systemu Windows znajdziesz na stronie wydań projektu.

<div align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Releases-Pobierz_najnowszą_wersję-000000?style=for-the-badge&logo=github&logoColor=white" alt="Pobierz z Releases" /></a>
</div>

---

<div align="center">
  <sub>© 2027 <b>Nexus Flow</b>. Wszystkie prawa zastrzeżone.</sub><br />
  <sub>Projekt zamknięty (non-open-source) — dystrybucja wyłącznie przez oficjalne wydania.</sub>
</div>
