# Mesh💣Com

Wydania aplikacji **Mesh💣Com** (Android, dawniej „MeshCom kocel💣”) i firmware **MeshCom RM** (oparty na MeshCom 4.40a) dla testerów.

👉 **Pliki do pobrania: zakładka [Releases](../../releases)** — pliki są w sekcji **Assets** każdego wydania.
[Wydania aplikacji](../../releases?q=app-&expanded=true) · [Wydania firmware](../../releases?q=v4.40a&expanded=true)

- **Aplikacja:** `MeshCom-RM-Mod.apk` — zainstaluj na Androidzie (zezwól na instalację z tego źródła).
- **Firmware:** pliki z nazwą płytki:
  - `…_pelna-instalacja.bin` — pierwsza instalacja kablem (ESP32 / ESP32-S3),
  - `…_aktualizacja.bin` — aktualizacja OTA, najwygodniej z aplikacji (Start → „Aktualizacja firmware”),
  - `….uf2` / `…_aktualizacja-DFU.zip` — płytki nRF52 (RAK4631, T-Echo, T114, Faketec v4).
- **Instrukcja:** plik `…INSTRUKCJA…` w wydaniu firmware.

Opis zmian jest przy każdym wydaniu. Uwagi i błędy: [Issues](../../issues) albo Discord MeshCom Polska.

## Jak to powstaje

- Kod aplikacji i firmware piszę z pomocą AI (Claude). Nie ukrywam tego.
- O tym, co wchodzi do wydania, decyduję sam. Pomysły biorą się ze zgłoszeń testerów i z tego, czego mi brakuje w eterze.
- Każda wersja przed wydaniem jest wgrana i sprawdzona na prawdziwych radiach (Heltec V3, T-Beam) i na telefonie.
- Aplikacja ma ok. 500 testów automatycznych, a firmware przed wydaniem buduje się na wszystkie 34 płytki.
- Ramki w eterze są takie jak w oficjalnym MeshCom. Dodatki działają między radiem a telefonem.
- Jeśli czegoś nie sprawdziłem na sprzęcie (np. płytki, której nie mam), piszę to w opisie wydania.
- To mod hobbystyczny, nie oficjalny MeshCom. Używasz na własną odpowiedzialność.

## O autorze
kocel💣 — radiomesh.pl
