# Pancetillion Practice

Wersja quizu [Pancetillion](https://github.com/adamkokot1-cpu/Pancetillion) z **trybem treningu**: oprócz dziennej rundy (5 pytań, 25 s na każde) można grać losowe rundy po 5 pytań ile razy się chce. Treningi nie zapisują się jako dzienny wynik.

Tiery: No bacon 0 · Raw bacon 10 · Medium bacon 30 · Cooked bacon 50–65 · Burnt bacon 85 · Panceta 100.

Dane pochodzą z [PLL+](https://pll-plus.levelslist.workers.dev/list), stan na 11.12.2026.

## Struktura

- `index.html` – gotowa gra, serwowana przez Vercel.
- `src/data.py`, `src/build.py` – dane z PLL+ i układanie pytań.
- `src/template.html` – wygląd i logika (ta wersja ma przycisk Practice).
- `src/make.py` – buduje `index.html`.

## Aktualizacja

Zmień `src/data.py` lub `src/build.py`, uruchom `python3 src/make.py`, zrób commit i push.
