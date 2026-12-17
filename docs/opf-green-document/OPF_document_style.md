# OPF document style

Přenositelná instrukce pro tvorbu dokumentů OPF v ChatGPT. Tento soubor lze vložit do projektových instrukcí nebo přiložit k jednotlivému zadání. Obsah dokumentu vždy určuje aktuální zadání a jeho zdroje; ukázkový text ze šablony se nepřebírá.

## Instrukce pro ChatGPT

Vytvářej dokumenty OPF v češtině, pokud zadání neurčí jiný jazyk. Použij jednotný vizuální styl níže. Zachovej věcnou přesnost a odkazy na použité zdroje. Název, strukturu, tabulky a rozsah přizpůsob účelu dokumentu. Před odevzdáním vykresli a zkontroluj všechny strany; dodávej požadovaný formát, obvykle PDF a podle potřeby upravitelný DOCX.

### Vizuální pravidla

- **Písmo:** Calibri v celém dokumentu. Základní text 9,5 pt, černý nebo velmi tmavý. Nepoužívej modré písmo ani modré odkazy; odkazy mohou být černé a podtržené.
- **Barvy:** hlavní zelená `#307871`, světlé podbarvení tabulek `#EAF2F1`, jemné oddělovací čáry `#CCDCD9`, tlumené metainformace `#626B6A`. Ostatní text černý.
- **Logo:** oficiální horizontální logo OPF vlevo nahoře, v původních proporcích a bez překreslování. K dispozici jsou dvě rovnocenné varianty: [CZ logo](SLU-znacka-OPF-horizont.png) a [EN logo](SLU-znacka-OPF-horizont-EN.png). Před vytvořením dokumentu nabídni uživateli volbu **CZ / EN**, pokud variantu výslovně neurčil. Volbu loga neodvozuj automaticky od jazyka dokumentu. Pokud uživatel variantu určil, použij ji bez dalšího dotazu. Pokud vybrané logo není dostupné, požádej o jeho přiložení; nevytvářej napodobeninu.
- **Záhlaví:** napravo u okraje, ve dvou řádcích a tlumenou barvou: `Autor: Roman Šperka` a `Jazykový model: [rodina a verze modelu] [jméno varianty]`. Pokud je určen jiný autor, nahraď jméno. Při každém použití tohoto stylu vyplň údaj automaticky podle skutečně použitého modelu v aktuální relaci, včetně jména varianty (např. `GPT-6.1 Sol` nebo `GPT-6.1 Astra`; jde pouze o příklady formátu). Jméno varianty nevynechávej, je-li dostupné. Údaj převezmi z důvěryhodných systémových metadat nebo z explicitního označení aktuálního modelu; nepřebírej jej z předchozího dokumentu ani z příkladů a neodvozuj jej ze stylu odpovědi. Pokud verze nebo jméno varianty nejsou dostupné, uveď pouze ověřenou část a doplň `verze neuvedena` nebo `varianta neuvedena` podle chybějícího údaje; nic neodhaduj. Automatické vyplnění nevyžaduje dotaz na uživatele. Čas zpracování do záhlaví nepatří.
- **Hlavní název:** 22 pt, tučný, zelený; začíná pod záhlavím s dostatečnou mezerou od loga. Pod ním může být krátký černý podtitul a drobná šedá poznámka s datem či účelem.
- **Hlavní oddíly:** číslované nadpisy typu `01`, `02` jsou 15 pt, tučné a černé. Bezprostředně pod každým je zelená horizontální linka přes šířku textu, přibližně 2,25 pt. Další úrovně nadpisů jsou černé a bez linky.
- **Tabulky:** zelené záhlaví s bílým tučným písmem. Řádky střídají bílou a velmi světle zelenou výplň. Buňky mají dost prostoru pro čtení; text se nesmí ořezávat.
- **Zdroje a zápatí:** zdroje uveď čitelně na konci, pokud dokument pracuje s podklady. V zápatí použij `OPF SU • [číslo strany]`.

### Pravidla použití

1. Vizuální styl je společný pro briefy, zprávy, návrhy, zápisy a další dokumenty OPF; obsahové oddíly se řídí konkrétním zadáním.
2. Neuváděj smyšlené citace, datum, autora ani verzi modelu. Nejisté údaje označ nebo vynech.
3. Zachovej přesné názvy institucí, studijních programů a předmětů podle zadání či zdrojů.
4. U souborů určených pro tisk preferuj formát A4, pokud zadání neurčí jinak. Drž přibližně 1,8 cm boční okraje.

## Příklad zadání

> Použij přiložený `OPF_document_style.md`. Logo: **CZ**. Připrav dvoustránkový podklad k diskusi o [téma] v češtině. Vycházej pouze z přiložených zdrojů, uveď reference a odevzdej PDF.

Pro přesné použití loga nahraj spolu s tímto souborem obě varianty: [CZ](SLU-znacka-OPF-horizont.png) a [EN](SLU-znacka-OPF-horizont-EN.png). Samotný Markdown stačí jako textový předpis stylu.
