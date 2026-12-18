# GeoSign – paczki dróg

Gotowe pliki z drogami centrów miast dla aplikacji GeoSign (trasy GPS w kształcie napisów i znaków).
Aplikacja pobiera je samodzielnie: **Dane → Paczki miast → Pobierz**. Po pobraniu generowanie tras
w danym mieście działa bez internetu i bez czekania na serwery OpenStreetMap.

| Plik | Miasto | Zasięg |
|---|---|---|
| drogi-bydgoszcz.json | Bydgoszcz (centrum) | ~1,8 km od centrum |
| drogi-bydgoszcz-fordon.json | Bydgoszcz (Fordon) | ~3,6 km od centrum dzielnicy |
| drogi-gdansk.json | Gdańsk | ~1,2 km |
| drogi-krakow.json | Kraków | ~1,2 km |
| drogi-lodz.json | Łódź | ~1,3 km |
| drogi-poznan.json | Poznań | ~1,3 km |
| drogi-warszawa-centrum.json | Warszawa (Śródmieście) | ~1,5 km |
| drogi-wroclaw.json | Wrocław | ~1,2 km |

Każdy plik to zwykła odpowiedź Overpass API (`out body` + węzły), którą można też wczytać ręcznie
w aplikacji przez „Dane → Wczytaj drogi z pliku”. Nowe paczki tworzy skrypt `generuj-paczke.py`
w repozytorium aplikacji.

Dane dróg: © współtwórcy OpenStreetMap, na licencji [ODbL](https://www.openstreetmap.org/copyright).
