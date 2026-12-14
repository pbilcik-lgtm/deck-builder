# Deck builder

Interaktívne HTML prezentácie z osnovy, ktorú pripraví AI (napr. Microsoft 365 Copilot).
Jeden súbor, bez inštalácie, funguje offline.

**▶ Otvoriť nástroj:** https://pbilcik-lgtm.github.io/deck-builder/

## Bezpečnosť dát
- Stránka je len prázdny nástroj so **vzorovými (fiktívnymi) dátami**.
- Osnovu, ktorú vložíš (kláves **E**), spracuje **iba tvoj prehliadač**. Nikam sa neposiela.
- Stránka má nastavené bezpečnostné pravidlo prehliadača (Content-Security-Policy `connect-src 'none'`). Prehliadač jej zakáže akékoľvek sieťové spojenie, takže dáta nemôžu odísť, ani keby to niekto skúsil.
- Hotová prezentácia (**Ctrl+S**) sa uloží ako nový súbor **na tvoj disk**. Do tohto repozitára nikdy nenahrávaj skutočné prezentácie ani osnovy – repozitár je verejný.

**▶ Sprievodca nastavením Copilot agenta (všetko na kopírovanie):** https://pbilcik-lgtm.github.io/deck-builder/agent.html

## Ako na to
1. V Copilote si vytvor agenta **Deck builder**:
   - Instructions: obsah súboru [`copilot/Copilot instrukcie.txt`](copilot/Copilot%20instrukcie.txt)
   - Knowledge: [`copilot/Typy slajdov.txt`](copilot/Typy%20slajdov.txt) a [`copilot/Vzorova osnova.txt`](copilot/Vzorova%20osnova.txt) (verzie .txt, lebo Copilot prijíma .txt; obsah je rovnaký ako v .md a .json)
2. Agent ti z podkladov vytvorí osnovu (blok kódu JSON) → **Copy**.
3. Otvor nástroj → **E** → `Ctrl+A`, `Ctrl+V` → `Ctrl+Enter`.
4. Skontroluj slajdy a čísla (texty upravíš klávesom **R**).
5. **Ctrl+S** uloží hotovú prezentáciu. **P** vytvorí PDF.

Všetky klávesové skratky a nástroje: kláves **?** v nástroji.

## Import z PowerPointu
V nástroji stlač **E → Importovať PowerPoint (.pptx)** (alebo súbor .pptx potiahni do okna) a vyber:
- **Len dizajn** – farby, písma a logo z predlohy (šablóny) prezentácie,
- **Dizajn + obsah** – navyše nadpisy, odrážky, tabuľky, grafy a poznámky ako nové slajdy,
- **Len obsah** – slajdy bez zmeny dizajnu.

Súbor sa spracuje iba v prehliadači (žiadne odosielanie). Starý formát .ppt najprv ulož ako .pptx.

## Typy slajdov
titulka · kpi · graf (stĺpce / most / tabuľka) · podiel · tabulka · posolstvo · scenar · porovnanie · casova_os · body · rozhodnutia – popis v [`copilot/Typy slajdov.md`](copilot/Typy%20slajdov.md).

## Licencie
Písma Inter a Space Grotesk – SIL Open Font License 1.1 (vložené v súbore).
