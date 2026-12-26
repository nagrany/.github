<p align="center"><img src="img/banner.svg" alt="Nagrany" width="680"></p>

<h3 align="center">Nagranie z wideorejestratora → gotowe zawiadomienie na Policję.<br>Dashcam footage → ready-to-send Police violation report.</h3>

### 🇵🇱 Nagrany (`nagrany.org.pl`)

**Nagrany** automatyzuje przygotowanie i wysyłkę zgłoszeń wykroczeń drogowych (np. w ramach akcji *Stop Agresji Drogowej*) z kamer samochodowych przód/tył (m.in. 70mai `*_F.mp4` / `*_R.mp4`).

1. **Wgraj klip** z telefonu lub Dysku Google (przód i opcjonalnie tył).
2. **Analiza AI i montaż** — Gemini 2.5 Flash wykrywa wykroczenie, dobiera ujęcie (`FRONT`, `REAR`, `BOTH_SEQUENTIAL`, `BOTH_PIP`) oraz odczytuje markę, model, kolor i numer rejestracyjny (Plate Recognizer + fallback Gemini Vision), a FFmpeg montuje klip dowodowy poniżej `13.5 MB`.
3. **Geokodowanie i UFG** — system odczytuje GPS z metadanych MP4 lub paska OSD, dobiera właściwą KWP/KSP i ułatwia weryfikację polisy OC sprawcy w bazie UFG.
4. **Wysyłka i prywatność** — po akceptacji świadka serwer wysyła formalne zawiadomienie z załącznikiem wideo bezpośrednio na skrzynkę właściwej komendy. Po upływie retencji (`24h` od wysyłki) nagrania i dane osobowe są automatycznie usuwane z serwera.

**[🌐 Strona projektu](https://nagrany.org.pl/)** · **[📄 Kontrakt API](https://github.com/nagrany/nagrany/blob/main/API_CONTRACT.md)** · **[💻 Kod źródłowy](https://github.com/nagrany/nagrany)**

---

### 🇬🇧 Nagrany

**Nagrany** is an open-source mobile + backend system for Polish drivers to report traffic violations captured on front/rear dashcams directly to the appropriate Polish Police headquarters (16 KWP + KSP Warsaw).

- **Android app** (`Kotlin` + `Jetpack Compose` + `Material 3`, `ExoPlayer`, `Room`, `WorkManager`, `Hilt`)
- **Backend** (`Go` + `SQLite` + `FFmpeg` + `Gemini 2.5 Flash` + `Plate Recognizer` + `Nominatim` + `SMTP`)
- **Privacy by design** — witness details stay on-device in Android DataStore until submission, and server-side evidence videos & personal data are purged automatically 24 hours after dispatch.

**[🌐 Project website (in Polish)](https://nagrany.org.pl/)** · **[📄 API Contract](https://github.com/nagrany/nagrany/blob/main/API_CONTRACT.md)** · **[💻 Source code](https://github.com/nagrany/nagrany)**

---

## Repozytoria · Repositories

| Repozytorium | Opis |
| --- | --- |
| [**nagrany**](https://github.com/nagrany/nagrany) | Monorepo: backend w Go (`backend/`), strona i aplikacja webowa (`web/`), aplikacja Android w Kotlin/Compose (`android/`) oraz kontrakt API (`API_CONTRACT.md`) |
| [**nagrany.github.io**](https://github.com/nagrany/nagrany.github.io) | Poprzednia strona projektu, już niepublikowana. Aktualna: <https://nagrany.org.pl> |
| [**.github**](https://github.com/nagrany/.github) | Profil i zasoby brandingowe organizacji |

---

Kontakt · Contact: <kontakt@nagrany.org.pl>
