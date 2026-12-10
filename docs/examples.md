# CTRL examples

## Serve CTRL on your machine

```bash
git clone https://github.com/nirholas/CTRL.git
cd CTRL
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Check which default apps ship with CTRL

```bash
grep -A 13 'defAppsList = \[' script.js
ls appdata
```

The first command prints the twelve default app names, and the second lists their source files.
