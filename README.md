# HANGAR 04

Nocna misja na płycie lotniska (Godot 4.3). Repozytorium służy do dystrybucji gry i jej automatycznych aktualizacji.

## Instalacja

Pobierz i uruchom [`installer/Hangar04_Setup_2.0.0.exe`](installer/Hangar04_Setup_2.0.0.exe).
Gra instaluje się w folderze użytkownika (`%LOCALAPPDATA%\Programs\Hangar 04`), bez uprawnień administratora,
z ikoną w menu Start i opcjonalnie na pulpicie. Odinstalowanie: Ustawienia → Aplikacje → HANGAR 04.

## Aktualizacje

Gra przy starcie sprawdza [`updates/manifest.json`](updates/manifest.json). Gdy wersja jest nowsza, w tle pobiera
`updates/<wersja>/Hangar04.pck`, sprawdza SHA‑256 i pokazuje w menu pozycję **AKTUALIZUJ**
(gra zamyka się, podmienia dane i uruchamia ponownie).

| Plik | Opis |
|---|---|
| `updates/manifest.json` | aktualna wersja, adres paczki, SHA‑256 |
| `updates/<wersja>/Hangar04.pck` | dane gry danej wersji |
| `installer/` | instalatory Windows |
