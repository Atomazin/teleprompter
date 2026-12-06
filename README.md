# Teleprompter

Spletni teleprompter v eni datoteki (`index.html`), brez namestitve in brez strežnika. Vmesnik je v slovenščini in ukrajinščini.

## Uporaba

Odpri `index.html` v brskalniku. Lahko ga objaviš tudi prek GitHub Pages (Settings → Pages → Deploy from branch → `main` / root).

## Funkcije

- enakomerno pomikanje besedila z rdečo bralno črto; že prebrano je zatemnjeno
- nastavljiva hitrost, velikost pisave, širina besedila, položaj bralne črte in razmik vrstic
- zrcaljenje vodoravno in navpično za steklo teleprompterja
- odštevanje 3‑2‑1 pred začetkom, celozaslonski način
- urejevalnik s štetjem besed in oceno časa branja; opombe v `[oglatih oklepajih]` so rdeče
- jezik vmesnika: slovenščina / українська
- besedilo in nastavitve se shranijo v brskalniku (localStorage)

## Bližnjice

| Tipka | Dejanje |
|---|---|
| Preslednica | predvajaj / pavza |
| ↑ ↓ | hitreje / počasneje |
| ← → | skok nazaj / naprej |
| + − | velikost pisave |
| Home | na začetek |
| E · M · F | uredi · zrcali · celozaslonsko |
