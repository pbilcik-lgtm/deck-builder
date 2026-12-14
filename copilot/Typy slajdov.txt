# Deck builder – typy slajdov a štruktúra osnovy

Osnova je jeden JSON objekt: `{ "meta": {…}, "slajdy": [ … ] }`.
Čísla vždy ako čísla s desatinnou bodkou (`2.15`), texty v úvodzovkách. `**text**` = tučné.

## meta

| pole | význam | príklad |
|---|---|---|
| nazov | názov prezentácie (aj názov uloženého súboru) | "Korporátne úvery – Q4 2026" |
| datum | dátum | "14. 12. 2026" |
| klasifikacia | v päte každého slajdu | "Interné" |
| autor | autor / útvar | "Korporátne produkty" |
| tema | "tmava" alebo "svetla" (projektor) | "tmava" |
| obdobia | popisky pre trendy v KPI kartách | ["Q1","Q2","Q3","Q4"] |
| konfety | efekt pri schválení | false |

## Dizajn a import z PowerPointu

Farby, písma a logo **nie sú súčasťou osnovy**. Nastavujú sa v Deck builderi: **E → Importovať PowerPoint (.pptx)** → Len dizajn / Dizajn + obsah / Len obsah. Pri novej osnove z Copilota dizajn ostáva zachovaný.
Osnova z importu má `meta.import` (názov súboru) – Copilot ju môže vylepšiť (nadpisy na závery, vhodnejšie typy slajdov), čísla nemení.

## Spoločné polia každého slajdu

`typ` (povinné), `eyebrow` (krátka nálepka), `nadpis` (záver slajdu), `zdroj` (zobrazí sa v päte), `poznamky` (pre prezentujúceho, čítajú sa aj v režime prezentujúceho a autopilota).

---

## 1. titulka
Polia: `kicker`, `nadpis` (povinné), `zvyraznenie` (2. riadok farebne), `podnadpis`, `meta` (zoznam krátkych textov).
```json
{ "typ": "titulka", "kicker": "Korporátne bankovníctvo · výbor", "nadpis": "Korporátne úvery", "zvyraznenie": "Q4 2026", "podnadpis": "Review portfólia a stratégia 2027", "meta": ["14. 12. 2026", "Korporátne produkty"] }
```

## 2. kpi – kľúčové čísla (1–6 kariet, ideálne 4)
Karta: `popis`, `hodnota` (číslo), `des` (počet desatinných miest, voliteľné), `jednotka`, `zmena` (text so znamienkom), `hodnotenie` ("dobre" zelená / "zle" červená / "neutral" modrá), `trend` (zoznam čísel; posledné = hodnota), `obdobia` (voliteľné popisky trendu). Slajd: `zaver`.
```json
{ "typ": "kpi", "nadpis": "Portfólio rastie, kvalita drží", "karty": [ { "popis": "Objem portfólia", "hodnota": 2640, "jednotka": "mil. EUR", "zmena": "+3,3 % QoQ", "hodnotenie": "dobre", "trend": [2410, 2480, 2555, 2640] } ], "zaver": "**Záver:** …", "zdroj": "MIS_Q4.xlsx, hárok Súhrn" }
```

## 3. graf – stĺpce / most / tabuľka (2–10 položiek)
Polia: `jednotka`, `polozky` [{`nazov`, `hodnota`}], `pohlady` (["stlpce","most","tabulka"] – prvý je predvolený; „most“ len pre stavovú veličinu v čase), `zvyraznit` (index stĺpca, predvolene posledný; "ziadne"), `hero` {`popis`, `hodnota`, `text`} a `fakty` [{`hodnota` (text, napr. "+85"), `text`}] – voliteľný bočný panel.
```json
{ "typ": "graf", "nadpis": "Objem +9,5 % od začiatku roka", "jednotka": "mil. EUR", "polozky": [ { "nazov": "Q1 2026", "hodnota": 2410 }, { "nazov": "Q4 2026", "hodnota": 2640 } ], "pohlady": ["stlpce", "most", "tabulka"] }
```

## 4. podiel – donut s detailom (2–6 položiek)
Polia: `jednotka`, `polozky` [{`nazov`, `hodnota` (kladné), `metriky` [{`popis`, `hodnota`, `jednotka`, `des`}] – max. 4}], `vybrat` (index predvolenej položky). Podiel v % sa počíta automaticky.
```json
{ "typ": "podiel", "nadpis": "Mid-corp tvorí 43 % portfólia", "jednotka": "mil. EUR", "polozky": [ { "nazov": "SME", "hodnota": 720, "metriky": [ { "popis": "Marža", "hodnota": 2.65, "jednotka": "%" } ] } ] }
```

## 5. tabulka – zoraďovateľná tabuľka (max. 10 riadkov)
`stlpce`: text alebo {`nazov`, `jednotka`, `des`, `bar` (dátový pruh), `znamienko` (+/−), `farbit` (zelená/červená podľa znamienka)}. `riadky`: zoznam riadkov, každý s rovnakým počtom hodnôt ako stĺpcov. `suhrn`: riadok Spolu. `zvyraznit`: indexy riadkov. `poznamka`.
```json
{ "typ": "tabulka", "nadpis": "Rast ťahajú služby", "stlpce": [ { "nazov": "Odvetvie" }, { "nazov": "Objem", "jednotka": "mil. EUR", "bar": true }, { "nazov": "QoQ", "jednotka": "%", "des": 1, "znamienko": true, "farbit": true } ], "riadky": [ ["Služby", 440, 7.3], ["Energetika", 380, -1.3] ], "suhrn": ["Spolu", 820, 3.0] }
```

## 6. posolstvo – jedno veľké číslo alebo veta
Polia: `velke` (text, napr. "+9,5 %"), `text`, `podtext`.
```json
{ "typ": "posolstvo", "eyebrow": "Kľúčové posolstvo", "velke": "+9,5 %", "text": "rast objemu portfólia od začiatku roka", "podtext": "pri NPL pod limitom 2,5 %" }
```

## 7. scenar – what-if: výsledok = objem × sadzba / 100
`vystup` {`nazov`, `jednotka`}; `objem` {`nazov`, `zaklad`, `jednotka`, `min`, `max`, `krok`} – zmeny v %; `sadzba` {`nazov`, `zaklad` (v %), `min`, `max`, `krok`} – zmeny v bps; `scenare` [{`nazov`, `objem` (zmena %), `sadzba` (zmena bps)}]; `poznamka`.
```json
{ "typ": "scenar", "nadpis": "Každých 10 bps = ±2,6 mil. EUR", "vystup": { "nazov": "Ročný NII", "jednotka": "mil. EUR" }, "objem": { "nazov": "Objem", "zaklad": 2640, "jednotka": "mil. EUR", "min": -10, "max": 15, "krok": 1 }, "sadzba": { "nazov": "Marža", "zaklad": 2.15, "jednotka": "%", "min": -50, "max": 50, "krok": 5 }, "scenare": [ { "nazov": "Base", "objem": 0, "sadzba": 0 } ] }
```

## 8. porovnanie – možnosti s váženým hodnotením (2–4 možnosti)
`moznosti` [{`nazov`, `podnazov`, `body` (zoznam), `skore` (1–5 v poradí kritérií), `odporucane` (true – voliteľné; inak sa odporučí najvyššie skóre)}]; `kriteria` [{`nazov`, `vaha`}] – váhy spolu 100.
```json
{ "typ": "porovnanie", "nadpis": "Vyvážený mix vychádza najlepšie", "moznosti": [ { "nazov": "A · Rast", "body": ["vyšší NII"], "skore": [5, 2] }, { "nazov": "B · Marža", "body": ["nižšie riziko"], "skore": [3, 4] } ], "kriteria": [ { "nazov": "Prínos k NII", "vaha": 60 }, { "nazov": "Riziko", "vaha": 40 } ] }
```

## 9. casova_os – plán (max. 6 krokov)
`kroky` [{`datum`, `nazov`, `text`, `stav`: "hotovo" | "prebieha" | "plan"}].
```json
{ "typ": "casova_os", "nadpis": "Výsledky do 6 mesiacov", "kroky": [ { "datum": "12/2026", "nazov": "Schválenie", "text": "Dnešný výbor", "stav": "prebieha" } ] }
```

## 10. body – 3 až 6 kariet
`body` [{`nazov`, `text`}].
```json
{ "typ": "body", "nadpis": "Tri veci, ktoré potrebujeme", "body": [ { "nazov": "Mandát", "text": "…" } ] }
```

## 11. rozhodnutia – schvaľovanie priamo na slajde
`polozky` [{`nazov`, `popis`, `kto`, `kedy`}].
```json
{ "typ": "rozhodnutia", "nadpis": "Na schválenie dnes", "polozky": [ { "nazov": "Cenová politika SME", "popis": "Marža min. 2,60 %", "kto": "Produkt", "kedy": "31. 1. 2027" } ] }
```

---

## Ukážkové zadania pre agenta

- „Vytvor osnovu pre úverový výbor k výsledkom korporátnych úverov za Q4. Čísla zo súboru MIS_Q4_2026.xlsx, hárok Súhrn. Max. 10 slajdov.“
- „Z e-mailu od Jany (Work IQ) a prílohy Riziká.docx sprav 6 slajdov o rizikách projektu, na konci rozhodnutia.“
- „Tu je moja osnova [vložená]. Pridaj za slajd 3 tabuľku odvetví zo súboru Odvetvia.xlsx a skráť nadpisy.“
- „Deck builder hlási: Slajd 4 (tabulka), riadok 2: má 5 hodnôt, stĺpcov je 6. Oprav osnovu.“
