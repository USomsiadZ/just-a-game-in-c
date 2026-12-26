# Just a game in C

Prosta gra w C, która rysuje mapę kolorami prosto w terminalu. Własny projekt z pierwszego semestru, bez żadnych bibliotek graficznych.

<p align="center"><img src="img/gra.gif" width="480" alt="Gracz chodzi po zielonej mapie wokół domku z drewnianymi ścianami i zatrzymuje się w drzwiach"></p>

## Uruchomienie

Potrzebny jest kompilator C i terminal z kolorami 24-bitowymi (np. iTerm2, Windows Terminal, terminal w VS Code).

```bash
cd main
gcc main.c -o gra
./gra
```

| Klawisz | Ruch |
| --- | --- |
| `w` | góra |
| `s` | dół |
| `a` | lewo |
| `d` | prawo |

Po każdej literze naciśnij Enter. Można wpisać kilka naraz, np. `ddddss`. Grę zamyka `Ctrl+C`.

## Jak to działa

- **Kolor to jedna liczba.** `153116000` oznacza RGB 153, 116, 0. Funkcja `pixel_rgb` rozbija ją na składowe i maluje dwie spacje kodem ANSI, więc każde pole wygląda jak kwadrat.
- **Mapa to tablica `20 × 20`.** Gracz pamięta, na czym stoi, i odkłada to pole, gdy schodzi dalej.
- **Domek stawia funkcja `b_domek`.** Dostaje położenie i rozmiar, a sama układa ściany, podłogę i wejście.

| Plik | Za co odpowiada |
| --- | --- |
| [main.c](main/main.c) | pętla gry |
| [render.c](main/render.c) | rysowanie w terminalu |
| [control.c](main/control.c) | sterowanie i kolizje |
| [map.c](main/map.c) | trawa i domek |
| [data.h](main/data.h) | rozmiar mapy, kolory, struktury |

Dalsze pomysły, między innymi budowanie, zapis mapy i gra wieloosobowa, są w [Założenia.md](Założenia.md).
