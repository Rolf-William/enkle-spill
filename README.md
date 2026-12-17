# Enkle spill

En samling av enkle, frittstående nettleserspill bygget med ren HTML, CSS og JavaScript — uten byggesteg eller eksterne avhengigheter.

## Spill i samlingen

- **[Minesveiper](./minesveiper/index.html)** — Klassisk Minesveiper-klone med:
  - Vanskelighetsgrader: **Nybegynner** (`9×9`, 10 miner), **Middels** (`16×16`, 40 miner), **Ekspert** (`30×16`, 99 miner) og **Egendefinert**
  - Trygt første klikk (første trekk treffer aldri en mine)
  - Hurtigåpning (chording) ved å klikke på tall med riktig antall flagg rundt
  - Flagg- og spørsmålstegnmodus, samt berøringsstøtte (grav/flagg-bryter og langtrykk)
  - Valg mellom **Klassisk** og **Moderne** brettstil (med lys/mørk modus)
  - Valgfrie syntetiserte lydeffekter, hint-funksjon og personlige rekorder lagret lokalt i nettleseren

## Kom i gang

Åpne bare `index.html` (eller `minesveiper/index.html`) direkte i nettleseren, eller kjør en enkel lokal server:

```bash
python3 -m http.server 8000
```

Du kan også publisere hele samlingen gratis med **GitHub Pages** under **Settings → Pages** ved å velge `main`-branchen (rotmappe `/`).

## Mappestruktur

```text
enkle-spill/
├── index.html           # Oversiktsside for spillene
├── minesveiper/
│   └── index.html       # Frittstående Minesveiper-spill
└── README.md
```
