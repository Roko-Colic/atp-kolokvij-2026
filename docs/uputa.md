# Kako Pandocom pretvoriti Markdown datoteku u HTML

---

## Cilj

Uspješna pretvorba datoteke; mapa mora sadržavati `uputa.md` i `uputa.html`.

## Preduvjeti

Moraju biti instalirani Visual Studio Code, Git Bash i Pandoc.

## Koraci

1. Uđite u mapu atp-kolokvij-2026. Naredba za to je `cd atp-kolokvij-2026`.

2. Provjerite gdje se nalazite koristeći naredbu `pwd`. Očekivani ispis je `/c/Users/Student/Documents/atp-kolokvij-2026`.

3. Stvorite mapu docs. Za to pokrenite naredbu `mkdir docs`.

4. Stvorite datoteku uputa.md. Pokrenite naredbe:
```bash
cd docs
touch uputa.md
```

5. Provjerite je li instaliran Pandoc. Ispis bi trebao izgledati ovako:
```bash
$ pandoc --version
pandoc 3.8.2
Features: +server +lua
Scripting engine: Lua 5.4
User data directory: C:\Users\Student\AppData\Roaming\pandoc
Copyright (C) 2006-2025 John MacFarlane. Web:  https://pandoc.org
This is free software; see the source for copying conditions. There is no
warranty, not even for merchantability or fitness for a particular purpose.
```

6. Pokrenite naredbu `pandoc uputa.md -o -s uputa.html`.

## Očekivani rezultat

Pokretanjem naredbe ls -l prikazuje se:
```bash
$ ls
uputa.html  uputa.md
```