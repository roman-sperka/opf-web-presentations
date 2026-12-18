# OPF dashboard style

Přenositelný vzor pro nové webové dashboardy OPF. Vyvolání: **„Použij OPF dashboard style“**. V Codexu lze vybrat také **$opf-dashboard-style**. V chatu, který styl nezná, přilož odkaz na tento Markdown a soubor `dashboard.html` ze složky šablony. Samotné uložení Markdownu na GitHubu nevytváří globální příkaz ChatGPT.

## Vzhled

- Jazyk rozhraní: čeština, pokud zadání neurčuje jinak.
- Písmo: Arial, Calibri, sans-serif. Běžný text 16 px, popisky a stavové souhrny nejméně 14 px. Respektuj zvětšení textu a mobilní šířku.
- Základ: bílá, hlavní zelená `#307871`, tmavý text `#1F2726`, tlumený text `#5D6B68`, hranice `#CCD9D5`.
- Pozadí: viditelný pravidelný tečkovaný vzor po celé délce stránky, při rolování fixovaný. Dvě vrstvy: `radial-gradient(circle,#30787140 1.25px,transparent 1.6px)` v rastru 28 px a `radial-gradient(circle,#30787120 .8px,transparent 1.2px)` v rastru 14 px s posunem 7 px. Bez velké orlice, fotografie a barevného přechodu.
- Horní bílá lišta: oficiální horizontální logo OPF vlevo v původních proporcích, název projektu vpravo, tenká zelená dolní linka. Výchozí logo je stejná EN varianta jako v předloze Business Competition; při výslovné volbě jiné varianty použij dodané originální logo. Nepřekresluj logo.
- Název: zelený, tučný, velká písmena, velikost přizpůsob šířce. Zbytečné štítky nad názvem a obecné podnadpisy nepřidávej.
- Panely: bílá výplň kolem 92 % krytí, jemná zelenošedá hranice, zaoblení cca 20 px, měkký nenápadný stín. Pozadí nesmí snižovat čitelnost dat.
- Souhrnné karty: velké zelené hodnoty, stručné tmavé popisky a jemný zelený pás na pravém okraji.
- Tlačítka: zelená s bílým textem; sekundární bílá se zelenou hranicí. Vstupy bílé, tmavý text, viditelné ohraničení a stav zaměření.

## Seznamy a filtry

- Přirozené skupiny zobraz samostatně, každá má vlastní nadpis, počet všech položek a řadu stavových tlačítek.
- Barevné počty jsou tlačítka filtru. **Všichni** ruší filtr dané skupiny. Skupiny se filtrují nezávisle; počty u tlačítek odpovídají celé skupině, ne právě vyfiltrovaným řádkům.
- Stav barvou i textem: Neosloven — neutrální `#EDF1EF`; Kontaktován — žlutá `#FFF0C7`; Příslib — světle zelená `#D9EEE3`; V nové VR (nebo věcný ekvivalent cílového stavu) — zelená `#307871` s bílým písmem; Nebude členem (nebo odpovídající vyřazení) — červená `#F9DDDF` s textem `#762D37`.
- Názvy stavů přizpůsob konkrétnímu dashboardu. Každý stav zobraz i s nulovým počtem. Aktivní tlačítko zvýrazni obrysem a `aria-pressed`. Nepřidávej duplicitní spodní legendu, pokud význam vysvětlují tlačítka.
- U osob zobraz **příjmení a potom jméno**, řaď českou abecedou. Složená příjmení uchovej jako celek.
- Detail osoby rozbaluj přímo u jména; afiliace a funkce vycházejí ze zdrojů. Pokud chybí funkce, lze podle titulu doc. uvést Docent a prof. Profesor. Ostatní funkce nedoplňuj odhadem.
- Úzké obrazovky: souhrny a filtry zalamuj, široké tabulky posouvej vodorovně, žádný obsah neořezávej.

## Data, přístup a publikování

- Šablona určuje vzhled, nikoli oprávnění ani zdroj pravdivých dat. Nezkopíruj skutečné členy rady, přísliby či poznámky do nového projektu.
- Pokud zadání vyžaduje více počítačů, použij společné serverové úložiště, viditelný stav ukládání a kontrolu souběžných změn. Samotný localStorage ani soukromý GitHub repozitár neplní požadavek na soukromou synchronizovanou aplikaci.
- U soukromých aplikací vynucuj přístup na serveru/hostingové platformě; tajné klíče a živá data nedávej do šablony ani repozitáře.
- Publikuj podle aktuálního pokynu uživatele. U OPF jsou preferovány schválené ostré verze. Dokumentační změny v repozitáři napojeném na Netlify ukládej s `[skip netlify]`, pokud se nemá měnit web.
- Při úpravě existujícího dashboardu zachovej uložené údaje. Změnu stavů nebo schématu proveď kompatibilně.

## Použití

> Použij OPF dashboard style a připrav soukromý dashboard pro [účel]. Skupiny: [skupiny]. Stavy: [stavy]. Zdroj dat: [zdroj].

Vizuální výchozí soubor: [dashboard.html](dashboard.html). Je to statická ukázka vzhledu s demonstračním řádkem; nepředstírá přihlášení ani ukládání.

Vzor schváleného vzhledu: Vědecká rada OPF 2027-31. Původní písmo a logo: prezentace Business Competition OPF. Pozadí navazuje na OPF šablonu 2024, podle následného zadání bez velké orlice.
