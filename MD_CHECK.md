# MD check: prehľad Markdown súborov OPF

**Dátum inventúry:** 22. 12. 2026  
**Rozsah:** všetky aktuálne dostupné repozitáre účtu `roman-sperka` s názvom začínajúcim na `opf-`. Pri tejto kontrole: 4 repozitáre a 10 súborov `.md`.

## Vyvolanie

Napíš v chate **„MD check“**. Znamená to: cez prepojenie GitHubu zistiť aktuálne dostupné repozitáre OPF, prejsť všetky súbory `.md` v ich predvolenej vetve vrátane podpriečinkov, stručne vysvetliť ich účel, aktualizovať tento prehľad pri zmene a **vždy zobraziť aktuálny výsledok priamo v odpovedi v chate**. Samotný odkaz nestačí. Na kontrolu webov použi **„Aktualizuj GitHub–Netlify check“**.

Markdown súbor nie je globálne zaregistrovaný príkaz ChatGPT. Mimo tohto projektu pomôže priložiť [odkaz na tento súbor](https://github.com/roman-sperka/opf-web-presentations/blob/main/MD_CHECK.md); prístup k súkromným repozitárom závisí od dostupného prepojenia GitHubu. Zoznam nižšie je snímka stavu ku dňu inventúry a sám sa neobnovuje.

## Dostupné súbory

| Súbor | Repozitár | Na čo slúži | Ako ho vyvolať |
| --- | --- | --- | --- |
| [MD_CHECK.md](https://github.com/roman-sperka/opf-web-presentations/blob/main/MD_CHECK.md) | `opf-web-presentations` | Tento index Markdown súborov v dostupných repozitároch OPF. | **„MD check“** — znova prejsť súbory a aktualizovať index. |
| [OPF document style](https://github.com/roman-sperka/opf-web-presentations/blob/main/docs/opf-green-document/OPF_document_style.md) | `opf-web-presentations` | Prenosné pravidlá vzhľadu dokumentov OPF s voľbou českého alebo anglického loga, farbami, písmom, nadpismi a tabuľkami. | **„Použi OPF document style“** — prilož odkaz na súbor. |
| [OPF dashboard style](https://github.com/roman-sperka/opf-web-presentations/blob/main/docs/opf-dashboard-style/OPF_dashboard_style.md) | `opf-web-presentations` | Prenosné pravidlá a čistá HTML šablóna webových dashboardov OPF: logo, bodkované pozadie, farby, skupinové filtre a detaily osôb. | **„Použi OPF dashboard style“**; v Codexe aj **`$opf-dashboard-style`**. Mimo prostredia s nainštalovaným štýlom prilož odkaz. |
| [GITHUB_NETLIFY_CHECK.md](https://github.com/roman-sperka/opf-web-presentations/blob/main/GITHUB_NETLIFY_CHECK.md) | `opf-web-presentations` | Prehľad dvoch publikovaných webov OPF, ich obsahu, GitHub repozitárov a nasadení na Netlify. | **„Aktualizuj GitHub–Netlify check“** — preveriť zdroje, živé weby a nasadenia bez používateľovho Chrome. |
| [README.md](https://github.com/roman-sperka/opf-web-presentations/blob/main/README.md) | `opf-web-presentations` | Hlavný priestor pre webové prezentácie OPF; zatiaľ obsahuje úvodnú testovaciu stránku a odkaz na publikovaný web. | **„Ukáž README hlavného webu OPF“** |
| [README.md](https://github.com/roman-sperka/opf-web-test/blob/main/README.md) | `opf-web-test` | Testovacie prostredie pre interaktívne aplikácie OPF a automatické publikovanie; aktuálny web má JavaScriptové počítadlo. | **„Ukáž README testovacieho webu OPF“** |
| [README.md](https://github.com/roman-sperka/opf-strategy-dashboard/blob/main/README.md) | `opf-strategy-dashboard` (súkromný) | Strategické ciele, KPI, realizácia SZ OPF 2026+ a manažérske dashboardy. | **„Ukáž README strategického dashboardu OPF“** |
| [README.md](https://github.com/roman-sperka/opf-teaching-apps/blob/main/README.md) | `opf-teaching-apps` | Výučbové simulátory, interaktívne prípadové štúdie a aplikácie pre študentov. | **„Ukáž README výučbových aplikácií OPF“** |
| [Vědecká rada OPF 2027-31 — README.md](https://github.com/roman-sperka/opf-strategy-dashboard/blob/main/projects/opf-vr-dashboard/README.md) | `opf-strategy-dashboard` (súkromný) | Dokumentácia publikovanej súkromnej aplikácie, ovládania, automatického ukladania a zdrojových súborov. | **„Ukáž projekt Vědecká rada OPF 2027-31“** |
| [CLOUD_CHAT_HANDOFF.md](https://github.com/roman-sperka/opf-strategy-dashboard/blob/main/CLOUD_CHAT_HANDOFF.md) | `opf-strategy-dashboard` (súkromný) | Úplný pracovný kontext pre nový cloudový chat: projekty, odkazy, prístupy, štýly, pravidlá a stav práce. | **„Načítaj CLOUD_CHAT_HANDOFF.md a nadviaž na správu webových projektov OPF“** |

## Zmeny od predchádzajúcej inventúry

- Oproti indexu z 18. 12. 2026: bez zmien v zozname; 4 repozitáre a 10 Markdown súborov.
- Dňa 22. 12. 2026 boli rekurzívne skontrolované úplné stromy predvolených vetiev a načítaný obsah všetkých 10 súborov.
- Predchádzajúci index neobsahuje kontrolné súčty, preto úplnú históriu obsahových zmien nemožno určiť len porovnaním indexov.
- OPF document style aktuálne obsahuje automatické uvádzanie overeného modelu a mena varianty, ak sú dostupné.
- Táto inventúra neoveruje živé dáta ani aktuálne nasadenia Sites/Netlify. CLOUD_CHAT_HANDOFF.md obsahuje stav z 18. 12. 2026; GITHUB_NETLIFY_CHECK.md stav z 28. 10. 2026.

## Znovupoužiteľné štýly

- **OPF document style**: pravidlá pre dokumenty OPF, odkaz v tabuľke.
- **OPF dashboard style**: pravidlá pre webové dashboardy a [HTML šablóna](https://github.com/roman-sperka/opf-web-presentations/blob/main/docs/opf-dashboard-style/dashboard.html). Osobný skill `opf-dashboard-style` je nainštalovaný v Codexe na tomto počítači. V inom prostredí použi odkaz na Markdown alebo nainštaluj skill; samotný súbor nezaručuje automatické vyvolanie v každom chate.

## Ako má vyzerať výsledok v chate

1. **Zhrnutie:** dátum kontroly, počet repozitárov a počet nájdených súborov `.md`.
2. **Súbory podľa repozitára:** každý súbor s klikateľným odkazom, krátkym účelom a presnou frázou na vyžiadanie obsahu alebo kontroly.
3. **Zmeny od poslednej kontroly:** nové, upravené a odstránené súbory; ak nie sú, napíš „Bez zmien“.
4. **Ako pokračovať:** pripomeň frázy „MD check“ a „Aktualizuj GitHub–Netlify check“.

Výsledok musí byť samostatne zrozumiteľný priamo na obrazovke. Po kontrole uveď aj odkaz na aktualizovaný `MD_CHECK.md`.

## Pri ďalšej kontrole

1. Zisti aktuálny zoznam dostupných repozitárov účtu `roman-sperka` s názvom začínajúcim na `opf-`.
2. V každom prejdi úplný strom predvolenej vetvy vrátane podpriečinkov a nájdi súbory `.md` bez ohľadu na veľkosť písmen.
3. Otvor nové alebo zmenené súbory a over ich účel podľa obsahu.
4. Porovnaj výsledok s predchádzajúcou inventúrou, aktualizuj tabuľku, rozsah a dátum v tomto súbore.
5. Dokumentačné aktualizácie v repozitári napojenom na Netlify ukladaj s `[skip netlify]`, aby samotný MD check nespotreboval kredity za publikovanie webu.
6. V odpovedi zobraz celý aktuálny prehľad podľa časti „Ako má vyzerať výsledok v chate“.

Ak niektorý repozitár nie je prístupný, jasne označ kontrolu ako neúplnú. Ak sa repozitár premenuje, oprav aj jeho odkazy.
