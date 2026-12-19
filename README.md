# Wedstrijdwijzer

Een losse webapp voor Horse Nation. Je plakt je wedstrijdpagina en Mijn stal, en de app laat zien:

- alle uitslagen van de laatste 24 uur (of 3 dagen, 7 dagen, alles), per paard of per discipline
- lage scores in het rood (Western 10 of 0, Engels 1 of 0)
- welke paarden vaak de laagste punten krijgen, vergeleken met je hele stal
- welke paarden (bijna) kunnen promoveren
- hoeveel starts en dagen een paard nog nodig heeft tot de fokbonus
- weetjes: hoeveel starts je gemiddeld per dag rijdt en wat een start oplevert

Versie: 2026-12-19b

## Zo gebruik je hem

1. Open in Horse Nation de pagina **Wedstrijden**, selecteer alles en kopieer.
2. Plak dat in de app bij **Plakken → 1 · Wedstrijdpagina**.
3. Doe hetzelfde met **Mijn stal** bij **2 · Mijn stal**.
4. Druk op **Verwerken**.
5. Kies onder "Wat doet elke groep?" per groep: Western fokbonus, Engels fokbonus, Wedstrijdteam of Niet meetellen. De app raadt dit zelf al aan de hand van de groepsnaam.

Plak elke dag (of vaker) opnieuw. Uitslagen die al bewaard zijn worden nooit dubbel geteld.

## Eigen paarden en verzorgpaarden

Alles wat in **Mijn stal** staat, telt als eigen paard. Een paard dat wel in je wedstrijduitslagen staat maar niet in je stal, is een verzorgpaard van iemand anders en krijgt het label *verzorgpaard*.

Bij Overzicht en Uitslagen kies je bij **Paarden**: Alle paarden, Eigen stal of Verzorgpaarden. Alle cijfers, ook het vergelijkingspercentage en de weetjes, gaan dan alleen over die paarden. Plak Mijn stal opnieuw als er paarden bij komen of weggaan.

## Stalnamen

Paarden van andere fokkers hebben hun stalnaam aan hun naam vast, zoals `Silver NeedleBL` of `Moonstone’sArnulf`. Bij het tandwiel → **Stalnamen** zet je die stalnamen erin; de app haalt ze dan vooraan of achteraan van de naam af. Je eigen initialen komen er vanzelf bij als je Mijn stal plakt.

Onder de lijst toont de app namen waar nog een stalnaam aan zou kunnen zitten. Tik op het deel dat de stalnaam is, of op **Klopt zo** als de naam al goed is.

## Online zetten (GitHub Pages)

1. Maak een nieuwe repository, bijvoorbeeld `Wedstrijdwijzer`.
2. Upload `index.html` en `README.md`.
3. Zet bij Settings → Pages de branch `main` aan.
4. De app staat dan op `https://<jouw-account>.github.io/Wedstrijdwijzer/`.

## Dropbox koppelen

De app bewaart alles in de browser. Met Dropbox blijven telefoon en computer gelijk.

1. Ga naar de Dropbox App Console (https://www.dropbox.com/developers/apps). Je kunt je bestaande app van de Stalmanager gebruiken of een nieuwe maken (type: App folder).
2. Zet bij **Permissions** `files.content.read` en `files.content.write` aan.
3. Voeg bij **OAuth 2 → Redirect URIs** het adres van de app toe, precies zoals hij in je browser staat, bijvoorbeeld `https://<jouw-account>.github.io/Wedstrijdwijzer/`.
4. Kopieer de **App key** en zet hem in `index.html` bij `const DROPBOX_APP_KEY = '';` (tussen de aanhalingstekens). Dan hoeven andere spelers niets in te vullen.
5. Open de app → tandwiel → **Verbinden met Dropbox**.

Elke speler die verbindt, slaat zijn eigen bestand `wedstrijdwijzer.json` op in zijn eigen Dropbox. Er gaan geen wachtwoorden door de app.

## Zo rekent de app

Gebaseerd op de wedstrijduitleg van Horse Nation:

- **Winstpunten Western:** 10 vanaf 65%, 20 vanaf 72%, 30 vanaf 80%.
- **Dressuur:** 0 onder 60%, 1 bij 60–64%, 2 bij 65–69%, 3 vanaf 70%.
- **Springen:** 0 bij 5+ strafpunten, 1 bij 1–4, 2 bij een schone rit.
- **Cross-Country:** 0 bij 21+ strafpunten, 1 bij 1–20, 2 bij een foutloze rit.
- **Laagste punten (rood):** Western 10 of 0, Engels 1 of 0.
- **Valt op:** een paard krijgt in een discipline 2× of vaker de laagste punten, of bij de helft van zijn starts of meer (minimaal 2 starts).
- **Promoveren:** zelf vanaf 100 punten (Western) of 10 (Engels); vanzelf pas bij 300 of 30.
- **Fokbonus:** Western = Reining, Trail en Western Pleasure op L1. Engels = Dressuur M1, Springen ZZ, Cross-Country Z (aan te passen bij Instellingen).
- **Starts nodig:** met de punten die het paard op zijn huidige niveau al heeft (uit Mijn stal) en het gemiddelde van het paard in de laatste 7 dagen. Western rekent met het gemiddelde over alle drie de westerndisciplines, Engels per discipline. Zonder eigen uitslagen: stalgemiddelde, anders 20 (Western) of 2 (Engels).
- **Dagen:** de traagste discipline ÷ het aantal starts per dag dat je kiest (1–4), naar boven afgerond. Een paard mag per discipline maximaal 4× per kalenderdag starten.
- **Percentages:** laag-percentage per paard naast de stal, puntenverdeling per discipline (stal en per paard), schone rondes bij Springen en Cross-Country, podiumpercentage per paard, en hoeveel procent van de 4 starts per dag je benut.
- **Weetjes:** de oudste dag in je gegevens telt niet mee, omdat die bij de eerste keer plakken maar half bekend is.
