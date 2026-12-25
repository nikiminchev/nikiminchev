# Nikolay Minchev — hub

Otvorený výskum a otvorené špecifikácie, vyvíjané s asistenciou AI. Hlavná metóda: **otvorená špecifikácia, konkurenčné implementácie, východ vždy otvorený** (princíp ARM) — špecifikácia určuje dráhu; sama nikdy nepreteká.

Jazyky: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md)

## Máte potrebu? Začnite tu.

| Ak potrebujete… | Choďte na | V jednej vete |
|---|---|---|
| Operačný systém s AI (etické základy, verzovaný reťazec, typované brány) | [AI-OS](https://github.com/nikiminchev/AI-OS) | AI-natívny OS: stabilné etické základy, vyvíjajúce sa odvodené princípy, hašovaný reťazec artefaktov s fail-closed bránami (v0.3.0, prototyp na 5 zariadeniach). |
| Používateľské rozhranie tohto OS | [chat-first-ui](https://github.com/nikiminchev/chat-first-ui) | Chat-first, not UI-first: jedna obrazovka, jedna úloha; ak to AI dokáže dodať v rozhovore, žiadne iné rozhranie nie je potrebné. |
| Univerzálna, prístupná interakcia (akékoľvek zariadenie, akákoľvek schopnosť) | [UII](https://github.com/nikiminchev/universal-interaction-interoperability) | Nezávislosť od OS, grafického prostredia, zariadení, zmyslových schopností, miesta a protokolov. |
| Otvorený európsky štandard pre AI akcelerátor | [iso-quality-energy-eval](https://github.com/nikiminchev/iso-quality-energy-eval) | Otvorená špecifikácia akcelerátora v štýle ARM v0.1, zasetá európskym trhom hier; rezerva je pohyb dát, nie aritmetika. |
| Vzdelávanie merané hrami, nie skúškami | [ai-education-games](https://github.com/nikiminchev/ai-education-games) | Hra je eval vzdelávania (správa v0.3 na Zenode, zaslaná EK). |
| Predpovede mestských zdrojov na otvorených dátach | [local-ai-forecasting](https://github.com/nikiminchev/local-ai-forecasting) | Mesto ako otvorený systém: doprava, elektrina, voda, kúrenie, zdravie, odpady; demo fázy 0 na otvorených dátach Sofie. |
| Deklaratívne funkčné testy, spustiteľné konkurenčnými drivmi | [xmlium-2026](https://github.com/nikiminchev/xmlium-2026) | Scenár je špecifikácia; nezávislé drivery súťažia (ARM); čitateľné pre ne-programátorov. |
| Ústavné rámce pre AI, nezávisle hodnotené | [alternative-ai-constitutions](https://github.com/nikiminchev/alternative-ai-constitutions) | Konkurencia, spolupráca a pozdĺžne nezávislé hodnotenie alternatívnych ústav. |
| Sledovateľnosť vedeckých dôkazov v čase | [versioning-of-scientific-evidence](https://github.com/nikiminchev/versioning-of-scientific-evidence) | Novšie nie je automaticky lepšie: zmeny dôkazov musia ostať auditovateľné. |
| Energeticko-hmotová bilancia Zeme, poctivo kvantifikovaná | [earth-energy-mass-balance](https://github.com/nikiminchev/earth-energy-mass-balance-sha256) | 1 W/m² udržaného čistého príjmu ≈ 179 t/rok energeticky ekvivalentnej hmoty; poctivé negatívne výsledky zahrnuté. |
| Dôkazne založená modulárna filtrácia vody | [modular-water-filtration](https://github.com/nikiminchev/modular-water-filtration-sha256) | Kedy filtrácia poskytuje preukázateľný verejný prínos za rozumnú cenu životného cyklu? (pilot Sofijská oblasť.) |
| Jemnejšia, reprodukovateľnejšia regulácia batérie kohútika | [precision-ceramic-mixer-taps](https://github.com/nikiminchev/precision-ceramic-mixer-taps-sha256) | ZrO₂ + DLC klzné disky: komparatívny výskumný program pre jemnú, reprodukovateľnú kontrolu prietoku a teploty. |
| Menu lokálneho modelu pre laptop alebo tablet | [llm-menu](https://github.com/nikiminchev/llm-menu) | Bash menu pre lokálne llama.cpp GGUF modely, rozhovor medzi zariadeniami, všetko offline. |
| Modulárna AI platforma s ústavnými vrstvami | [Constitutional-AI-Platform](https://github.com/nikiminchev/Constitutional-AI-Platform) | Oddeľte model, ústavný rámec a prostredie vykonávania. |
| Dialóg za tým všetkým | [the-human-being-security-and-the-future](https://github.com/nikiminchev/the-human-being-security-and-the-future-sha256) | Pamätať na to, čo si nepamätáme vymyslieť. |

## Ako sa projekty prepájajú

Všade rovnaká metóda: **otvorená špecifikácia** (© Európska únia (2026), s povinným uvedením autora), **konkurenčné implementácie** a **eval**, ktorý meria „ako ľudia vyhrávajú: nažive, zdraví, s dôstojnosťou" — nie číslo z benchmarku. Rovnaký princíp ide od čipov (iso-quality-energy-eval) cez OS (AI-OS) až po vzdelávanie (ai-education-games).

## O autorovi

Nikolay Marinov Minchev — autor a iniciátor. Väčšina projektov z roku 2026 je spoluvyvíjaná s asistenciou AI (Vibe/Mistral, ChatGPT), vždy s výslovným uvedením v každom repozitári. Dokumentácia: CC BY-SA 4.0 / otvorené opakované použitie EÚ; spoluvyvíjaná práca je venovaná Európskej únii.

Zamykanie (prísne aditívne): aplikácie; pracovné miesta — primárny účel ochrana pred zmenou (overiteľné zmrazenie v hash-reťazi); zámky sa viažu na artefakty, nie na pixely. Pozri zásady: https://github.com/nikiminchev/chat-first-ui/blob/main/PRINCIPLES_SK.md.

**Ak nie ja, kto? Ak nie dnes, kedy?**
