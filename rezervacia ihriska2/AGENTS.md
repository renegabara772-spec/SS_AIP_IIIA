# AGENTS.md – Pokyny pre prácu na projekte

Tento súbor obsahuje pravidlá a kontext pre AI agentov aj vývojárov pracujúcich v tomto repozitári.

## 1. Prehľad projektu

**SportRezerv** je statická jednostránková webová aplikácia (1. verzia) na ukážkovú rezerváciu športovísk (futbalové ihrisko, basketbalové ihrisko, tenisový kurt).

- **Zadanie a rozsah:** [ZADANIE.md](ZADANIE.md)
- **Vizuálny systém:** [DESIGN.md](DESIGN.md)
- **Technológie:** Sémantické HTML5, Tailwind CSS v4 (`@tailwindcss/cli`), čistý JavaScript (bez frameworkov, bez databázy a bez backendu).

## 2. Štruktúra priečinkov

```text
rezervacia_sportoviska/
├── AGENTS.md           # Pokyny pre agentov a štruktúra projektu
├── DESIGN.md           # Vizuálne pravidlá, farby, typografia a logo
├── ZADANIE.md          # Zadanie, positioning, príbehy a rozsah 1. verzie
├── README.md           # Stručný návod na spustenie projektu
├── package.json        # Skripty pre Tailwind CSS v4
├── docs/               # Pôvodné študijné podklady (README_SK.txt, PROMPT_PRE_AI.txt)
└── src/
    ├── index.html      # Hlavná stránka projektu
    ├── input.css       # Vstupný Tailwind CSS súbor a vlastné komponenty
    ├── output.css      # Generovaný CSS výstup (neupravovať ručne!)
    ├── assets/
    │   └── logo.svg    # Vektorové logo projektu
    └── js/
        └── app.js      # Klientská interaktivita 1. verzie (demo formulár)
```

## 3. Príkazy

- **Inštalácia závislostí:** `npm install`
- **Vývoj (sledovanie zmien CSS):** `npm run dev`
- **Finálny build CSS:** `npm run build`

## 4. Pravidlá pri úpravách

1. **Neupravuj `src/output.css` ručne.** Všetky štýly meň v `src/input.css` alebo triedami v `src/index.html` a potom spusti `npm run build`.
2. **Dodržiavaj `DESIGN.md`.** Používaj zadefinovanú Golden Ratio paletu (`#15803D`, `#0F2419`, `#F5F7F4`, `#C6F135`), písma `Barlow` a `DM Sans` a čisté rozloženie bez zbytočných efektov.
3. **Rešpektuj rozsah 1. verzie zo `ZADANIE.md`.** Nepridávaj prihlasovanie, databázu, online platby ani zložité admin rozhranie. Demo formulár pracuje iba v pamäti prehliadača.
4. **Zachovaj slovenčinu a prístupnosť.** Všetky texty v UI musia byť po slovensky, formulárové polia musia mať jasné `<label>` popisy a dekoratívne SVG ikony `aria-hidden="true"`.
5. **Po každej úprave HTML/CSS** spusti `npm run build` a over výsledok v prehliadači.
