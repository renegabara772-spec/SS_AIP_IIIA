# DESIGN.md – SportRezerv (Golden Ratio Sports System)

Vizuálny systém pre **SportRezerv** navrhnutý pre športový areál na princípe **Zlatého rezu ($\varphi = 1{,}618$)** – vo farebných proporciách, typografickej škále aj rozložení mriežky.

## 1. Charakter značky

- **Tón:** Atletický, priamočiary, presný.
- **Inšpirácia:** Športové areály, čiary ihriska, večerný trávnik pod reflektormi a prehľadnosť platforiem ako *Playtomic* či *CatchCorner*.

## 2. Farebná paleta podľa Golden Ratio (`61.8% / 23.6% / 14.6%`)

| Podiel | Rola | Token / Trieda | Hex | Použitie |
| :--- | :--- | :--- | :--- | :--- |
| **61,8 %** | Dominantné svetlé plochy | `--color-chalk` / `--color-mist` | `#FFFFFF` / `#F5F7F4` | Pozadia sekcií, karty ihrísk, formulár |
| **23,6 %** | Tmavý štadiónový základ | `--color-turf-dark` | `#0F2419` | Tmavá Hero karta, päta, nadpisy (`#0F2419`), tlmený text (`#4B5E53`) |
| **14,6 %** | Športový akcent | `--color-brand` / `--color-volt` | `#15803D` / `#C6F135` | CTA tlačidlá (`#15803D`, hover `#166534`), živé štítky a akcent na tmavom pozadí (`#C6F135`) |
| — | Čiary a okraje | `--color-line` | `#DCE3DC` | Ohraničenia kariet, tabuľky a oddeľovače |

## 3. Typografia a modulárna škála ($\sqrt{\varphi} \approx 1{,}272$)

- **Nadpisy a čísla:** `Barlow` (`600`, `700`, `800`) – geometrické, športové proporcie a ostré číslice (`tabular-nums`).
- **Bežný text a formuláre:** `DM Sans` (`400`, `500`, `600`) s fallbackom `system-ui, sans-serif`.
- **Škála veľkostí:**
  - Základ tela: `16px` (`1rem`)
  - Podnadpisy kariet (`H3`): `20px` (`1.25rem`, $\approx 16 \times 1{,}272$)
  - Nadpisy sekcií (`H2`): `33px` (`2.0625rem`, $\approx 16 \times 1{,}618 \times 1{,}272$)
  - Hlavný nadpis (`H1`): `53px` (`3.3125rem` na desktope, $\approx 33 \times 1{,}618$)

## 4. Rozloženie a komponenty

- **Golden Ratio pomer (`1.618fr : 1fr`):** Použitý v prevádzkovom úvode aj v hlavnom rezervačnom pracovisku (`~61,8 %` časová matica ihrísk : `~38,2 %` pripnutý súhrn a formulár).
- **Časová matica (Ihrisko × Čas):** Fixný ľavý stĺpec hodín (`tabular-nums`), technická `1px` mriežka (`#DCE3DC`) a jednoznačné stavy buniek: voľné s cenou, vybrané (`#0F2419` + `#C6F135`), obsadené/údržba (tlmené šrafovanie) a vlastná rezervácia.
- **Panel nástrojov nad rozvrhom:** 7-dňový prepínač dátumov, filter športov a prepínače rýchlej dostupnosti (`Len voľné`, `Večer 17:00+`).
- **Parametre plôch:** Čisté `1px` technické karty s parametrami povrchu, kapacity, osvetlenia a sadzby.
- **Formulár a súhrn:** Lepkavý checkout panel s prepočtom ceny podľa dĺžky (`60 / 90 / 120 min`) a vstupnými poľami `.form-input` s focus ringom vo farbe `#15803D`.

## 5. Logo a SVG pravidlá

- Inline `<svg viewBox="0 0 32 32" width="32" height="32">` v [src/index.html](src/index.html) s `fill="none"`, `stroke="currentColor"`, `stroke-width="2.5"`, `aria-hidden="true"` a bez pozadia.
- V hlavičke je ikona zelená (`text-emerald-700`), v tmavej päte (`#0F2419`) sa automaticky prispôsobí na voltovú (`text-[#C6F135]`) cez `currentColor`.
- Samostatné súbory: [src/assets/logo.svg](src/assets/logo.svg) (`currentColor`) a [src/assets/favicon.svg](src/assets/favicon.svg) (`#15803D`).
