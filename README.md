Gebruik deze stijl voor uitleg- en oefen-one-pagers: één HTML-bestand (html + css + js), mobiel eerst, Nederlands. Ontwerp op 360 px breed en controleer ook landscape. Start donker (`bg`, `surface`) en bied licht aan via een ◐-knop in de kop.

## Verhaal

- Open met één haak: een vraag of verbazing, geen definitie. Zet hem in een introbox (`Story`), in `story-lead`. Voorbeeld: "Je verandert één ding. Eén. Hoeveel andere uitkomsten zijn er daarna nog?"
- Volg de boog Haak → Doe → Verklaar → Oefen → Afsluiter. Laat de lezer eerst iets doen (draaien, stap +1, schuiven) en benoem het daarna. Uitleg komt na de interactie.
- Open elke sectie met één vraagzin en sluit met één brugzin naar de volgende. De afsluiter wijst terug naar de haak en beantwoordt hem.
- Zet verteld proza in `story` (serif), bediening in `body` en `control` (sans), elke gemeten of berekende waarde in `readout` (mono). Zo hoort de lezer het verschil tussen verhaal, bediening en meting.
- Schrijf korte zinnen in de je-vorm. Herschrijf bestaande tekst zodat hij vloeiend leest; plak er geen losse regels aan toe. Zet de uitleg van een formule in de lopende tekst, nooit direct onder de formule.
- Geef de pagina een titel die iets belooft en geen tabnamen herhaalt: "Het raadsel van de loterij", niet "Uitleg en oefenen".
- Onthul in stappen: de knoppen "Stap +1" en "Herstel" staan naast elkaar, onder de uitleg bij het beeld (zie Volgorde in een kaart). Elke stap onthult iets nieuws en dooft wat afvalt (`muted`).
- Gebruik geen emoji in uitleg voor volwassenen of tieners; gebruik lijn-iconen. Emoji mogen alleen in apps voor kinderen en als legendasymbool.
- Schrijf juist enkelvoud en meervoud, ook in tellers: "nog 1 zet", "nog 3 zetten".
- Plak geen namen van de verteltechniek op de pagina (haak, brug, afsluiter). Die zijn voor de maker; de lezer ziet alleen het verhaal.
- Een haak is een concreet beeld uit de wereld van de lezer (een vierkante stoep met vierkante tegels), geen stereotiep decor (een regenachtige middag, saaie wiskunde).
- Een conclusie na een beeld verwijst er expliciet naar: "Zoals je in het model hierboven ziet, …". Een losse conclusie ("Er moet dus altijd …") leest alsof de lezer iets gemist heeft.
- Laat zien waarom een voorbeeld er staat. "De drie grootste" zegt niets; "zo weinig mogelijk tegels langs één zijde" wel.
- De slotregel van een stapdemo zegt wat er net gebeurde: waar het laatste stuk lag, tussen welke delen het zit en wat dat betekent ("Eén hokje scheelt het").
- Lees elke tekst hardop. Klinkt hij vertaald of als een LLM, herschrijf hem dan.

## Tabs

- Gebruik tabs alleen voor parallelle modi van hetzelfde onderwerp, zoals Uitleg en Oefenen, eventueel een derde (Naslag). Maximaal 3 tabs, één woord per label.
- Zet een verhaal nooit achter tabs. De hoofdstukken staan onder elkaar, genummerd (`00`, `1`, `2`), en je scrolt erdoor.
- Nest nooit tabs. Diepte binnen een tab maak je met collapsibles (`Panel`).
- Maak de tabbalk sticky direct onder de kop (`header-h`), de tabs even breed (`tab-h`), de actieve tab onderstreept in `accent`, een haarlijn `line` eronder.
- Houd gedeelde toestand (het model op het canvas, score, thema) boven de tabs, zodat wisselen niets terugzet. Onthoud de scrollpositie per tab en zet de gekozen tab in de URL-hash. Eerste bezoek opent de eerste tab, daarna de laatst gebruikte.
- Scroll na een tabwissel naar de tabbalk (`scroll-margin-top` = `header-h` + `tab-h`).

## Kop

- Vaste volgorde: titel, dan (i), weergave-wissel (alleen bij Echt of abstract), taal en ◐. Heeft de app instellingen, dan staat het tandwiel vóór (i). Maximaal vier icoonknoppen.
- De kop is net zo breed als de app (640 px). Balk en onderlijn lopen over de volle breedte, maar de titel begint op dezelfde lijn als de tekst eronder en de laatste knop eindigt op de rechterrand van de inhoud: `padding-inline: max(16px, calc((100% - 640px)/2 + 16px))`, rechts 8 px minder omdat de tikvlakken al ruimte geven. Test op desktop én 360 px.
- Houd de titel in beide talen op één regel; kort hem liever in. Past dat niet naast vier knoppen, dan mag hij naar twee regels (15/18 px). Kap hem nooit af met "…".
- Een wisselknop in de kop toont zijn stand alleen met `aria-pressed` en een iets andere icoonkleur, zonder vulling, net als de andere icoonknoppen. Hij noemt de stand waar je naartoe gaat ("Toon wiskundige tegels").

## Uitlijnen en ruimte

- Houd één linkeras: koppen, lopende tekst, labels, knoppenrijen, hulpregels en legenda beginnen allemaal op `space-4`. Centreer geen tekstblokken. Twee uitzonderingen: de waarde van een slider (rechts, `readout`) en de tekstlink "Alles uitklappen" (rechts).
- Zet "symbool = betekenis"-regels (legenda) onder elkaar, links uitgelijnd, nooit samengeperst op één regel.
- Zet gelijke knoppen in een grid met gelijke kolommen (`repeat(n, 1fr)`), `control` op één regel, korte labels (Boven, Voet, Zij, 3D), nooit afbreken.
- Zet bediening in een grid waarvan de kolommen de hele regel vullen. De linkerrand van rij 2 sluit exact aan op rij 1; het selectievakje staat links.
- Laat elementen die bij elkaar horen één basislijn of onderkant delen. Regel dat in de container (`align-items`, grid), niet met losse pixelcorrecties per element.
- Voer elke uitlijn- of spatieregel door naar alle gelijke elementen en alle secties. Wijzig je één element, controleer dan elk ander element van dezelfde soort.
- Ruimte: `space-5` tussen groepen controls, `space-2` tussen label en control, `space-1` tussen control en hulpregel, `space-4` kaartpadding, paginamarge en tussen kaarten, `space-6` boven een sectiekop, `space-7` tussen verhaalsecties. Geef knoppen weinig padding; elk tikdoel is minstens `tap-min`.
- Laat de pagina scrollen, niet de kaarten. Alleen een rij chips en brede tabellen scrollen horizontaal (`overscroll-behavior-x: contain`). Maak geen geneste verticale scroll.
- Zet bediening nooit boven het beeld: je hand schuift anders over het canvas en bedekt wat je bekijkt.
- **Volgorde in een kaart:** keuze-tabs (zoals Zijde en Rand), rekenregels, beeld, uitleg, en pas dan de knoppen (Stap +1, Herstel). Staan de knoppen direct onder het beeld, dan bedekt je duim bij elke tik de uitleg; nu lees je wat er verandert tussen beeld en duim. Houd het compact genoeg om beeld en knoppen zonder scrollen te pakken.
- De knoppen verspringen nooit. Geef het uitlegvak en de rekenregels de hoogte van de langste variant (alle stappen, beide talen) en meet opnieuw bij resize en taalwissel. Tussen uitleg en knoppen zit `space-4`.
- Knoplabels krijgen geen nummer ("1 Zijde"). Een volgorde laat je zien met stappen, niet met nummers op knoppen.
- Een legenda die niet op één regel past, breekt af naar een tweede regel; hij scrolt niet en kapt niets af.

## Bediening

- Knoppen zijn vlakke `surface`-vakken met `radius` (2px), zonder rand. Een actieve tab, een gekozen item of een primaire knop is gevuld `accent` met `on-accent`; icoonknoppen in de kop krijgen nooit een vulling, ook niet als ze actief zijn. Houd de padding klein (10px zijwaarts, 40px hoog) en zet knoppen in een rij zo dat ze samen de volle regelbreedte vullen, elk even breed (`repeat(n, 1fr)`).
- Toon selectie met vulling, nooit met een rand. Een tab of knop die actief is, is gevuld of heeft één onderlijn.
- Een paar knoppen waaruit je een variant kiest om uit te voeren (zoals "Eén kant" en "Twee kanten") toont de laatst gekozen als gevuld. Start je een nieuwe ronde (Hussel), dan is geen van de twee gevuld, omdat het resultaat dan weg is.
- Maak een slider zo: label vet links, waarde in `readout` rechts op dezelfde regel, een dunne baan (2px, `muted`) en een ronde greep van 20px in `accent`. Een rechthoekige greep is lelijk; de cirkel is hier de juiste vorm. Daaronder in `small` + `muted` één regel die het waarom uitlegt.
- Maak een aan/uit-keuze als selectievakje, niet als schakelaar: een vierkantje van 20px links van het label (`role="checkbox"`, `aria-checked`), leeg met een rand van `muted`, aangevinkt gevuld `accent` met een vinkje in `on-accent`. De labelregel is minstens `tap-min` hoog.
- Maak een collapsible zo: titel vet, ondertitel `muted`, chevron rechts (omhoog als open), haarlijn `line` tussen de rijen.
- Elke leesregel moet op zichzelf te begrijpen zijn. Twee kale woorden met getallen ("gedraaid 36, mogelijke zetten 18") zeggen niets. Schrijf wat het getal betekent ("zetten gedaan 36", "6 zijden × 3 draaien = 18 mogelijke zetten") en laat elk getal een eigen regel hebben als het anders afbreekt.
- Zet bij een invoerveld een ✕ in het veld, alleen zichtbaar als er tekst staat, en voorbeeldinvoer als kleine chips eronder.
- Gebaren zijn overal gelijk: 1 vinger draait, 2 vingers pannen, knijpen zoomt, een tik is de actie. 2D volgt 3D. Gebruik pointer events met `touch-action: none` op het canvas en test op iOS Safari.
- Laat de hintregel bij het apparaat passen: "knijp om te zoomen · sleep om te draaien" op een telefoon; schrijf nooit "scroll" of "dubbelklik" voor touch.
- Blokkeer na een antwoord verdere invoer tot de speler naar een andere vraag gaat.
- Houd een trainer kort: rondes van 5 of 10, meteen feedback met woord én icoon (`ok` met "Goed", `bad` met "Niet helemaal"), score aan het eind, knop "Nog een spel".

## Kleur en vorm

Nederlands minimalisme: weinig, rustig en zonder standaard-LLM-uiterlijk.

- Ontwerp eerst in grijs, met maar drie vlakken: `bg`, `surface` en `ink`/`muted` voor tekst. Geen twintig grijstinten. Kleur is data: alleen de `data-*` kleuren in het beeld zelf (kies ze per project uit de inhoud) en de status `ok` en `bad`. Het enige accent is `accent`.
- Geen randen en geen grote afronding op knoppen, kaarten of canvas: `radius` is 2px. Scheid met een vlak `surface` of met één haarlijn `line`. De enige uitzondering is het lege selectievakje.
- Beeld en interface zijn twee werelden. De interface heeft `radius` 2px. Een beeld van een fysiek voorwerp volgt het voorwerp: een echt voorwerp heeft afgeronde hoeken, dus rond de delen af en zet er een donkere kern achter zodat de hoeken niet doorzichtig zijn. Neem een vaste hoekstraal in pixels (2 tot 3,5 px), ongeveer gelijk voor elke grootte, met een bovengrens van 22% van de zijde voor heel kleine delen. Een percentage maakt grote tegels bijna rond.
- Maak een afgerond 3D-voorwerp als echt volume, niet als afgeronde vlakken. Gestapelde of afgeronde CSS-vlakken (border-radius op zes zijden) zien er uit als afschuiningen met uitsteeksels, ook met een kern erachter. Teken in plaats daarvan een canvas met een eigen mesh: een afgerande doos (afgeronde randen en hoeken, 2 segmenten per kwartboog), schaduw met een lichtrichting en een glanslicht, vlakken gesorteerd op diepte en stickers als afgeronde vlakjes er net bovenop. Zoom in tot de maximale zoom en controleer de hoeken, niet alleen het overzicht.
- Zet de hoofdtabs boven (sticky, onderlijn `accent` voor de actieve) of onderaan; kies er één en houd die plek in alle pagina's.
- Zet een (i)-knop in de kop (volgorde: zie Kop); die opent een gecentreerd modaal venster (zie Infoknop en infoscherm) met een korte over-deze-pagina, bron en uitleg, nooit een paneel onder de kop. Hulpregels onder het beeld komen één keer voor, niet elke sectie opnieuw.
- Een bediening als "Alles uitklappen" is geen brede knop en geen tekst: het is een dubbele chevron (twee carets onder elkaar) in `muted`, rechts boven de lijst, met `aria-label` en `title`. De startstand is "alles inklappen" (dubbele chevron omhoog), want de eerste uitklapper staat open: uitklappen gebeurt buiten beeld en dat is verwarrend. Staat er minstens één open, dan klapt de knop alles in; staat alles dicht, dan toont hij omlaag en klapt hij alles uit.
- Toon focus alleen bij toetsenbord (`:focus-visible`) als solide ring `focus`.
- Teken iconen als inline SVG-lijnen van 1.75px in `currentColor`: chevron, ✕, ?, ◐.
- Laat beweging meeschalen met afstand of hoek (0,25 tot 0,9 s, ease-out), laat het object na de landing stilstaan en respecteer `prefers-reduced-motion`.
- Laat simulaties kloppen met de werkelijkheid (spiegeling, aantallen, verhoudingen) en toets ze aan een bron.

### Tegels, voegen en vlakken

- Een voeg is dun (ongeveer 1 px) en heeft de kleur van het vlak waar het beeld op ligt (`surface` in een kaart). Geef een voeg nooit een data- of statuskleur.
- Vul alleen het gebied dat iets betekent: kleur de 49 lege hokjes `bad`, niet de hele achtergrond.

### Uitsneden

- Een uitsnede toont alleen hele vormen. Laat elke tegel weg die de rand van de uitsnede raakt.
- Het kader heeft dezelfde verhouding als de inhoud (`aspect-ratio` uit de inhoud berekend): geen lege rand, niets uitgerekt.
- Een beeld bij de openingsvraag verklapt het antwoord niet. Zoom in op een stuk, zodat de lezer iets ziet dat nog niet af is.

### Markeren

- De laatst gelegde tegel blijft gemarkeerd, ook bij de laatste stap.
- Is een tegel te klein voor een nummer (kleiner dan ongeveer 14 px), zet dan een ring in `mark` om de tegel met het getal rechts ervan; is daar geen ruimte, dan links.
- Markeer met `mark` (geel), niet met `accent`: in donker is `accent` wit en valt hij weg op een lichte steen.

### 3D-modellen

- Belicht met drie lichten: een hemellicht, een hoofdlicht van schuin boven en zwak licht van onder (ongeveer 0,45). Zonder licht van onder worden onderkanten zwart.
- Vrije camerabediening (draaien, zoomen, schuiven). Bij Stap +1 en Vorige beweegt de camera zelf naar de volgende stand, vanaf waar de lezer op dat moment kijkt.
- Bereken near en far bij elke frame uit de afstand tot het doel, anders verdwijnen kleine details bij inzoomen.
- Zoom geleidelijk: hoe ver je zoomt hangt af van hoe ver je scrolt (`deltaY`, met `deltaMode` omgerekend naar pixels), niet een vaste stap per scroll-signaal. Een trackpad stuurt per veeg tientallen signalen; met de standaard zoom van three.js schiet je dan meteen helemaal in of uit. Richtwaarde: een klein trackpad-tikje zoomt een paar procent, een klik van het muiswiel ongeveer 15%. Knijpen op een telefoon houdt zijn eigen zoom. De pagina scrolt niet mee zolang je in een model zoomt (`preventDefault` op `wheel`, `passive: false`).
- Een kleine kubus zonder nummer krijgt dezelfde `mark` als in 2D. Een label op een object blijft even groot, hoe ver je ook uitzoomt.

## Uitleg die werkt

Een uitleg die alleen zegt wát het doel is, helpt niemand. Zo leert iemand het echt:

- Geef per onderdeel (stap, fase) drie dingen: het doel in één zin, een stappenplan in genummerde stappen (elke stap één handeling die je kunt uitvoeren) en een voorbeeld dat start bij een willekeurige beginstand en je stap voor stap naar het doel brengt.
- Laat het voorbeeld afspelen met "Stap +1" en "Herstel" op het canvas, met de regel over wat er gebeurt tussen canvas en knoppen.
- Zeg erbij hoe je niets stukmaakt: wat al klaar is, hoe je controleert dat het nog klopt, en hoe je een fout terugdraait (omgekeerde volgorde, elke handeling omgekeerd). Zet dit in dezelfde uitklapper, niet ergens anders.
- Houd startstand en kijkrichting in alle beelden gelijk. Moet het beeld toch draaien of omkeren, zeg dat dan in de tekst en laat het zien met dezelfde kijkrichting als de rest van de pagina.
- Laat een voorbeeld door code uitrekenen en controleer het in een simulatie. Schrijf nooit stappen die je niet hebt laten rekenen.
- Elke stap heeft een visueel voorbeeld. Beschrijf een beeld nooit alleen in woorden.

## Taal (NL en EN)

Eerder zo aangepakt in eerdere apps en telkens ging er iets mis bij het wisselen.

- Zet de taalknop rechts in de kop, links van ◐. Eén knop van `tap-min`, korte code zonder emoji. Hij toont de taal waarnaar je wisselt ("EN" in het Nederlands). De pagina start in het Nederlands.
- Houd alle tekst in één woordenboek `{ nl, en }` met één sleutel per tekst. Geen dubbele elementen met `-nl` en `-en` klassen, die liepen uit de pas.
- Eén functie `applyLanguage()` zet alles opnieuw: vaste tekst, knoplabels, tekst die door code wordt opgebouwd, labels in het canvas, uitslag en feedback, `<html lang>` en de knop zelf. Eerdere fout: de schakelaar deed niets omdat alleen de vaste tekst meeging.
- Vertaal ook getallen en datums: komma wordt punt, duizendtal wordt andersom, enkelvoud en meervoud per taal.
- Bewaar de keuze in `localStorage` (in try/catch).
- Vertaal nooit de data: waarden, veldnamen en opgeslagen antwoorden blijven Nederlands. Alleen het label verandert.
- Wisselen mag niets laten verschuiven: tekst blijft links en bovenaan uitgelijnd, knoppen houden hun grid. Engelse teksten zijn vaak langer: test op 360px.
- Test door midden in een spel of animatie te wisselen, niet alleen bovenaan de pagina.
- Ook teksten in het canvas (nummers, slotregel, stapregels), `aria-label`, `title` en linktitels in het infoscherm horen in het woordenboek.
- Een wisselknop noemt de stand waar je naartoe gaat, net als de taalknop.
- Engels is vaak korter in titels en langer in uitleg. Test beide op 360 px, ook de kop.
- Eigennamen en jaartallen blijven gelijk. Controleer na elke tekstwijziging beide talen.

## Menu en canvas

- Het canvas krijgt alle ruimte die overblijft. Een menu dat eroverheen hangt, dekt nooit de bediening of het beeld af waar je naar moet kijken.
- Een canvas in een kaart krijgt `surface` als achtergrond, niet `bg`. Zo vallen beeld en kaart samen en lijken de voegen geen gaten.
- Licht en donker gelden voor de interface. Een 3D-scène met een eigen sfeer (zoals een donkere omslag) mag zijn eigen licht houden; zeg dat in de info.
- Staand: kop, tabs, dan het canvas direct onder de rand (ongeveer twee derde van het scherm), bediening en bijschrift eronder binnen duimbereik. Zo deed het weefgetouw het.
- Opties bij het canvas: één `tap-min` knop in de hoek van het canvas (zoals 1:1 in Sierpinski); een klein paneel opent over het canvas en sluit bij een tik ernaast. Uitleg over het canvas opent geen paneel maar hetzelfde gecentreerde venster als de (i) in de kop. Extra knoppen zoals "1:1" stapelen eronder, op dezelfde linkeras of rechterrand.
- Een menu naast het canvas (zijbalk) telt mee in de breedte: canvasbreedte is vensterbreedte min menubreedte, opnieuw berekend bij elke resize.
- Liggend (hoogte onder 500px): kop en tabs worden lager, hinttekst verdwijnt, het canvas krijgt vaste hoogte of de hele hoogte en de bediening scrolt in een eigen kolom. Een instellingenvenster blijft binnen de schermhoogte min `space-4` aan elke kant en scrolt zelf (zoals de getallenlijn).
- Het canvas herberekent zijn maat bij `resize`, bij oriëntatiewissel en als een verborgen tab zichtbaar wordt.
- Zwevende knoppen van de viewer of browser horen er niet bij: laat ruimte vrij langs de randen en plaats niets onder de duim-hoeken.

## Uitklappers

Geleerd van de dierenstamboom ("Alles uitklappen" en "Alles inklappen"), de boom-app (accordeon, eerste sectie open, pijl draait mee), Mathematics of Secrets (titel in kleine hoofdletters en pijl rechts, standaard dicht), de swimlane-app (chevron in plaats van "toon/verberg") en Trix (rijen met chevron).

- Elke paragraaf van de uitleg is een uitklapper. De kop heeft een nummer, een titel (liefst een vraag of belofte), een grijze ondertitel en rechts een caret die 180° draait bij open. De eerste is open, de rest dicht.
- Accordeon: een andere openen sluit de open uitklapper. Het scherm blijft rustig: de kop die je aantikt blijft op dezelfde plek op het scherm. Compenseer de scroll na het wisselen, gebruik geen hoogte-animatie en geef de pagina onderaan extra ruimte (70dvh) zodat die compensatie altijd kan.
- "Alles uitklappen" is een dubbele chevron rechts boven de lijst onder de intro, zonder tekst. Geen brede knop (onderzocht: Schotland, Alberta en Canada plaatsen hem bovenaan de lijst). Het `aria-label` wisselt naar "Alles inklappen" en het icoon draait. Bij alles open mogen er meer tegelijk open blijven; na inklappen werkt het accordeon weer. Staat dezelfde bediening ook boven een lijst van onderdelen binnen een sectie (06.1, 06.2, ...), maak de chevron daar kleiner dan die van de hoofdsecties: 16 px tegen 22 px, met hetzelfde tikvlak en dezelfde rechterrand van het teken.
- Het caret in de kop van een onderdeel binnen een sectie (06.1, 05.1, ...) is kleiner dan dat van een hoofdsectie: 16 px tegen 20 px, en de titel 17 px tegen 20 px. Zo is altijd te zien welk niveau je opent. Een niveau dieper (tips) blijft ook 16 px en wordt gedempt weergegeven.
- Gebruik alleen de caret als teken. Geen ▶ ▼ of emoji uit oudere apps.
- Zet bediening en canvas nooit achter een uitklapper die ze verplaatst. Een uitklapper met extra uitleg (zoals de fasen) komt na het canvas, zodat het canvas niet naar beneden schuift.
- Eén niveau nesten, niet meer. Een uitklapper in een sectie werkt los van het accordeon van de hoofdsecties, maar volgt dezelfde wet: eerste open, een andere openen sluit de open, en een open uitklapper laat zich gewoon dichtklappen. Elke set (de secties én de fasen of stappen erin) krijgt zijn eigen dubbele chevron voor alles in- of uitklappen, rechts naast het label van de set.
- Een verborgen canvas heeft geen maat: laat het zijn maat berekenen als de uitklapper opengaat.
- Verbindingszinnen naar de volgende sectie staan onderaan binnen de sectie, niet ertussen.
- Een uitklapper is voor uitleg die je wilt overslaan. Gebruik tabs voor parallelle werkwijzen, niet voor volgorde.

## Werkwijze tegen herhaalfouten

Dezelfde beginnersfouten (links uitlijnen, knoppen buiten beeld, interne woorden op de pagina) kwamen terug omdat ze alleen als les bestonden. Ze moeten falen in een controle.

- Voor het bouwen: schrijf per demo op wat de gebruiker doet en wat hij daarbij moet zien. Bediening en dat wat reageert horen in één kaart.
- Na het bouwen: draai `checks/check-mobile.py.txt` (sla op als .py). Die faalt op horizontale scroll, een canvaskaart die niet in één scherm onder de kop past, en woorden die alleen de maker kent.
- Test toestanden, niet alleen het beginscherm: klik, wissel van taal, klap open, geef een fout antwoord.
- Meld de gebruiker een fout, voeg dan in dezelfde ronde een regel aan de gids toe en een controle aan het script.
- Lees de pagina als lezer vóór oplevering.

### Demospeler

- Drie knoppen in één rij, even breed: "Stap +1" (volgende zet), "Herstel" (terug naar het begin van dezelfde willekeurige start) en "Hussel" (nieuwe willekeurige start, nieuwe seed).
- Herstel bewaart de laatste randomisatie; alleen Hussel vervangt die.
- Duurt een nieuwe start even, toon dan een korte melding en zet de knoppen uit; bij een mislukte poging blijft de huidige start staan.

### Doelzinnen

- Begin elk doel met "Doel:" en schrijf een volledige zin die zegt wat er na afloop klopt, zonder jargon of opsommingen van onderdelen.

### Tellers en letters

- Een teller staat voorop en buigt mee: "0 zetten gedaan", "1 zet gedaan", "2 zetten gedaan" (EN: "1 move made").
- Een uitlegalinea die iets beweert over zetten krijgt een eigen oefening, net als de alinea's erboven: korte tekst, dan een kaart met knoppen en canvas. Wissel-knoppen (zoals ') staan in een extra rij onder de basisknoppen.
- Letters op een vlak lees je altijd rechtop en nooit gespiegeld, ongeacht de zijde.

### Getallen uitleggen

- Leg een getal eerst uit in één zin: wat meet het, en voor wie. Laat dan zien hoe de waarden verdeeld zijn (staafdiagram met een schuifregelaar) in plaats van alleen de grens te noemen.
- Noem het verschil tussen het getal en wat de lezer zelf doet, voordat de lezer het zelf ontdekt ("jij komt hieronder op meer zetten uit; dat klopt, omdat ...").
- Een knop die iets toevoegt heet "Voeg toe", niet "Stap +1": "stap" betekent op de pagina al een zet of een fase.
- Een teller met aantallen staat op één regel met zijn eenheid: "0 zetten gedaan".
- Meerdere oefeningen die één onderwerp delen (zoals draai en tegendraai) staan onder tabs met één gedeeld canvas, niet in aparte kaarten met elk een eigen canvas.
- Een demo met een willekeurige start gebruikt een kant-en-klare, gecontroleerde voorraad en nooit een berekening in de browser; "Hussel" kan dan niet mislukken.

### Ruimte na bediening

- Staat er tekst direct onder een rij knoppen of tabs, geef die tekst dan 16 px ruimte erboven. Een knoppenrij kleeft nooit aan de tekst eronder.
- Is een tekstalinea afhankelijk van de gekozen tab, zet de tabrij dan boven de tekst en de tekst boven de kaart met bediening.

### Oefenspel

- Een spel heeft altijd een stopknop, onderaan de kaart, die terugkeert naar het keuzescherm. Zonder stopknop zit de speler vast tot de laatste vraag.
- Een optie "Letters" naast de voortgang laat labels op het canvas zien, zodat de speler niet hoeft te raden welke zijde bedoeld wordt.
- Bied oefenvormen aan die elk iets anders trainen: herkennen (zie het, kies de naam), uitvoeren (lees de opdracht, doe het zelf), betekenis (lees de naam, kies de uitleg) en omkeren (lees een reeks, kies de tegenreeks).
- Een uitvoeroefening geeft de opdracht nooit in de notatie die de speler moet invoeren, anders staat het antwoord in de vraag. Beschrijf de opdracht in woorden ("onderzijde, halve slag"). De speler draait het canvas, tikt een zijde aan (die krijgt een duidelijke rand) en kiest de draai, in welke volgorde dan ook. Zodra beide gekozen zijn wordt het antwoord gecontroleerd; er is geen aparte controleknop. Alle oefenvormen controleren dus op dezelfde manier: het laatste wat de speler kiest, is het antwoord.
- Op het keuzescherm staat tussen twee groepen (spel, rondes) minstens 24 px; een label hoort bij de groep eronder, niet bij de tekst erboven.
- Het canvas staat standaard met de voorzijde duidelijk groter dan de zijkant, zodat "voor" zonder uitleg herkenbaar is.
- Zet `-webkit-tap-highlight-color: transparent`; het standaardkader dat telefoons bij een tik tonen is groot en rond en past niet bij een radius van 2 px.

- **Navigatierij:** onder de antwoorden staat altijd dezelfde rij van drie gelijke knoppen: Vorige, Opnieuw, Volgende (bij de laatste vraag heet de laatste Uitslag). Wat op dat moment niet kan, is uitgeschakeld in plaats van verborgen: Vorige bij de eerste vraag en tijdens het onthullen, Volgende tot het antwoord onthuld is, Opnieuw tot er iets af te spelen valt. Vorige toont een eerdere vraag met het gegeven antwoord en verandert de score niet.
- **Opnieuw** speelt de animatie van het juiste antwoord af, in elke oefenvorm op dezelfde plek. Een oefenvorm met een vraag-animatie (zie de zet, kies de naam) speelt die ook af voor het antwoord.
- **Groepen:** tussen de antwoordknoppen en de navigatierij staat minstens `space-4`, zodat te zien is dat het twee groepen zijn: antwoorden en bediening. De stopknop staat daaronder.
- **Kijkstand:** elke vraag en elke reset zet het canvas terug in de ingestelde beginstand, ook na draaien, schuiven of zoomen.

### Infoknop en infoscherm

- Info (de (i) in de kop) en instellingen openen een gecentreerd modaal venster, nooit een paneel onder de kop, nooit een onderschuif en nooit aan een rand. Gebruik een native `<dialog>` met `showModal()`, of een element met `role="dialog"` en `aria-modal="true"`.
- Het dialoog staat vast over het hele scherm met een gedimde achtergrond (`scrim`: zwart, 60%). De pagina erachter verschuift niet en scrolt niet mee zolang het venster open is.
- Het vak is `surface` met `radius` (2px) en zonder rand, hoogstens `modal-max` (480px) breed (op een smal scherm schermbreed min 2×`space-4`), horizontaal en verticaal gecentreerd, en hoogstens de schermhoogte min `space-4` aan elke kant, met eigen scroll. Padding: `space-5` boven, `space-4` aan de zijkant en onderaan.
- Sluiten kan met ✕ rechtsboven (lijn-icoon van 1.75px, `tap-min` groot), met een tik op de achtergrond, met Escape en met een tik op (i). Zet de focus bij het openen op ✕ en bij het sluiten terug op (i).
- Inhoud: een kopje in `label` (mono, hoofdletters), tekst in `small`-formaat en daaronder de bronnen.
- **Bronnen:** een lijst zonder bolletjes (`list-style: none`), één bron per rij, een haarlijn `line` ertussen. Regel 1: de titel in `ink`, onderlijn alleen bij hover. Regel 2: site of auteur in mono 12 px `muted`. Herhaal op regel 1 niet wat op regel 2 staat ("Bewijs zonder computer, 70 × 70", niet "Bewijs (FUN 2024)" boven "FUN 2024").
- Noem ook de herkomst van beeldmateriaal (foto, maker, licentie) als bron, en in één zin in de infotekst. Een app die naar een bekend werk knipoogt, noemt en linkt dat werk.
- Werk de bronnen bij in dezelfde ronde als de inhoud. Elk feit op de pagina is terug te vinden in een bron.
- Icoonknoppen in de kop ((i), tandwiel, taal, ◐) krijgen nooit een gevulde achtergrond, ook niet als ze actief zijn (`aria-expanded`): ze blijven transparant, zonder vulling en zonder rand. De open modal toont zelf de stand. Gevulde `accent` is alleen voor actieve tabs, gekozen items en primaire knoppen.
- Het icoon is een cirkel met een punt boven een streep. Een punt tekenen als een streep van nul lengte met platte uiteinden verdwijnt; teken hem als gevulde cirkel.

## Vaste voorkeuren van de ontwerper (elk project, niet opnieuw vragen)

- Modalen en dialogen staan gecentreerd met een gedimde achtergrond (60%), niet onderaan en niet als paneel onder de kop.
- Radius overal 2 px, behalve de ronde schuifknop.
- Geen aan-staat-stijl (zwarte vulling) op knoppen die een scherm openen.
- Controleer elke nieuwe tekst op het scherm, niet alleen met een script.
- Werk dit design system in elke chat bij, en houd het algemeen.

### Eén woord per begrip

- Kies voor elk begrip één woord en gebruik dat overal. Een voorwerp (de kubus) en een toestand ervan (een stand) zijn twee begrippen: tel nooit "kubussen" als je standen bedoelt.
- Controleer bij elk aantal in een zin wat er precies geteld wordt en zeg dat in de zin.
- Schrijf "afmeting" of "grootte", niet "maten".

### Beloning en terugkoppeling

- **Tempo:** na een antwoord wordt de gekozen knop neutraal grijs en lichten alle antwoordknoppen kort op, elk op een eigen willekeurig moment (0,4 s per knop, vertraging tot 0,4 s). Dat laat zien dat het antwoord eraan komt zonder iets te verklappen. Na 0,8 s onthult de pagina het oordeel. Alles tegelijk (kleur, animatie, tekst) is te veel.
- **Kleur is het enige oordeel:** de knop met het juiste antwoord kleurt goed; is de keuze fout, dan wordt de gekozen knop grijs. Geen tekst als "Goed" of "Niet goed", geen vinkje, geen beschrijving van wat de speler koos.
- **Afspelen op verzoek:** de animatie van het juiste antwoord start nooit uit zichzelf. Opnieuw in de navigatierij speelt hem af, zo vaak als de speler wil. Het juiste antwoord zelf draagt geen speelteken of ander extra element: een antwoordknop is alleen tekst, dus de tekst springt nooit.
- Geen trillen, geen rand of gloed om het canvas, geen confetti.
- Toon een reeks goede antwoorden ("op rij 3") vanaf twee, en noem aan het eind de langste reeks.

### Instellingen

- Instellingen openen met een solide tandwiel (gevuld, geen lijn-icoon en nooit een emoji) links van de infoknop. Het scherm is hetzelfde gecentreerde `<dialog>` als het infoscherm: label bovenaan, sluitknop rechtsboven.
- Alles staat in één oogopslag, zonder scrollen. Houd het aantal instellingen klein; past het niet, dan is er te veel.
- Een keuze tussen standen laat de standen zien: een raster van 2 × 2 met een klein voorbeeld en een korte naam, geen lijst met alleen woorden. De gekozen stand is gevuld (`off`), geen rand; de rest ligt op `bg`.
- Een instelling werkt meteen overal, blijft bewaard (`localStorage`, in try/catch) en geldt voor elke nieuwe start.
- Een aan/uit-instelling die een standaard bepaalt ("Letters: standaard tonen") bepaalt alleen hoe een andere schakelaar begint; die schakelaar blijft per ronde omzetbaar.
- Laat de verticale scrollbalk weg (`scrollbar-width: none` en `::-webkit-scrollbar { display: none }`), maar behoud het scrollen zelf.

### Monospace

Onderzocht in eerdere apps (Sierpinski, streepjescodes, publieke en private sleutel, financieringsopties, fototagger): daar stond mono steeds waar tekens onder elkaar of naast elkaar moeten uitlijnen, nooit in lopende tekst.

- Gebruik mono voor tekens die in een vaste cel horen: bitreeksen, adressen, notaties en cijfers in cellen of cirkels (een cijfer in een hoekpunt, een 0 of 1 in een vierkantje). Elke cel is even groot, één teken per cel, en de waarde of rol blijkt uit vulling (`accent` of `off`), niet uit een rand.
- Gebruik mono voor getallen die onder elkaar of naast elkaar vergeleken worden: tabellen, legenda's, tooltips, tellers, sliderwaarden en nummers van secties en stappen (`01`, `05.2`). Zet `font-variant-numeric: tabular-nums` ook op getallen in sans.
- Gebruik mono voor kleine labels en bijschriften in hoofdletters met letterspatiëring (`label`, 11 px, 0,14 em) en voor korte statusmeldingen. Dat houdt ze herkenbaar als meting of etiket, niet als verhaal.
- Gebruik mono niet voor lopende tekst, koppen, knoppen en uitleg. Het is ook niet alleen voor code: een stuk code is één geval van "tekens die moeten uitlijnen", niet de reden.
- Kies één mono-familie per pagina en gebruik hem in maar twee of drie maten (11, 13 en 14 px). Eerdere apps combineerden vier verschillende; dat lijkt toevallig. Zonder webfont is de systeem-mono uit de tokens voldoende en blijft de pagina één bestand.
- Kleiner dan 11 px is te klein, ook in mono; eerdere apps gebruikten 9 px voor labels en dat leest slecht op een telefoon.
- Nummers op een beeld met textuur (foto): twee lagen, zwart 1,5 px naar rechtsonder verschoven met wit erbovenop, gewicht `600`. Een vage schaduw (blur) leest niet op een foto.

### Kijkstand per beeld

- Elk beeld volgt de gekozen beginstand. Heeft een onderdeel een ander standpunt nodig (bijvoorbeeld schuin van onderen om een onderlaag te zien), leid dat dan af uit de beginstand: dezelfde kant (links of rechts), alleen de hoogte gespiegeld. Zeg in de tekst dat de camera hier anders kijkt.
- Een instelling die de kijkstand wijzigt, werkt door in alle beelden, ook in die met een afgeleid standpunt.
- Houd boven en onder van het voorwerp in de hele uitleg gelijk. Laat de lezer het voorwerp niet omdraaien of van onderen bekijken, tenzij het echt niet anders kan: bedenk liever een opbouw die de vaste stand behoudt (bij de kubus: wit blijft boven en de eerste laag is geel onderaan, gemaakt met een madeliefje). Letters die een zijde aanduiden (U, D, F, ...) horen bij een plek, niet bij een kleur, en blijven dus bij elke stap dezelfde zijde noemen. Leg dat ook uit op de plek waar de letters worden ingevoerd, in één zin ("U is de zijde die boven zit") en met een korte uitklapper voor wie de kubus in zijn handen draait.

### Oplosdemo met teller

- Toon een gehusseld voorwerp met twee knoppen onder elkaar over de volle breedte: de actie ("Los op binnen 20 zetten") en "Hussel". De tekst van de actieknop noemt de grens.
- Gebruik een gecontroleerde voorraad starts, elk met een oplossing die binnen de grens blijft; reken nooit in de browser.
- Speelt een demo vooraf berekende oplossingen af in plaats van ze te zoeken, zeg dat eerlijk in de info: wat vooraf is berekend, hoe de pagina het afspeelt en waarom (een echte oplosser past niet in één lichte pagina). Zeg ook wat wel echt is, bijvoorbeeld dat elke oplossing gecontroleerd is.
- Tel tijdens het afspelen mee ("7 zetten gedaan") en zet onder de animatie per zet een nieuwe regel: nummer en notatie, eerdere regels gedempt, de laatste vet. Aan het eind staat één regel met het aantal en de grens.
- Hussel breekt een lopende demo af en begint een nieuwe start.

### Fase met demo en patroon

- **Nummering:** onderdelen van een onderdeel dragen het nummer van hun ouder, met een punt: sectie 05 heeft fasen 05.1, 05.2, enzovoort. Het nummer staat in mono, klein en gedempt, links van de titel, met dezelfde opmaak als het sectienummer. Een fase is kleiner van titel (17 px) dan een sectie (20 px), met dezelfde indeling: nummer, titel, regel eronder, pijl rechts.
- **Een getal opbouwen:** leg een groot getal uit als een reeks van korte stappen die allemaal zichtbaar onder elkaar staan, in een uitklapper. Elke stap heeft een vet nummer en titel, een korte uitleg, een visueel voorbeeld in een `surface`-vlak en een rekenregel in mono. Behandel een natuurkundige of mechanische beperking ("dit kan niet met draaien") als eigen stap met een voorbeeld dat kan en een dat niet kan.
- **Extra onderaan:** een verdiepend voorbeeld dat niet nodig is voor het verhaal staat als laatste sectie, genummerd als de andere, met "extra:" in de ondertitel. Het volgt na de brug naar Oefenen. De onderdelen staan als genummerde uitklappers (06.1, 06.2, ...) met een dubbele chevron erboven, net als de fasen.
- **Stap +1 en Herstel alleen bij een canvas:** gebruik deze knoppen alleen om een beeld op het canvas stap voor stap te laten afspelen. Heeft een uitleg geen canvas (rekensommen, tekstuele stappen, schema's), zet de stappen dan onder elkaar in een uitklapper of in genummerde uitklappers (06.1, 06.2, ...). Knoppen die een echte actie starten, zoals Hussel of Zoek, mogen wel.
- **Volgorde binnen een fase:** kort doel, dan het canvas, het caption met de stappen, de knoppen, en pas daaronder het ingeklapte "Stappenplan en tips". Uitleg komt na het doen.
- **Patroon:** het caption bewaart de reeksen van alle voorgaande stappen binnen dezelfde fase, genummerd, zodat het herhaalde patroon opvalt. Eerdere regels staan in de gedempte tekstkleur (lichtgrijs op donker, donkergrijs op licht), de huidige regel in de gewone tekstkleur en vet. Reeksen van voorgaande fasen horen er niet bij.
- **Tips-schakelaar:** de uitklapper met tips moet er duidelijk anders uitzien dan een fase, anders lijkt hij een gelijke. Hij heeft geen lijnen en geen regel eronder, alleen een korte gedempte kop van 14 px met een klein pijltje direct achter de tekst, linksuitgelijnd en niet over de volle breedte.
- **Tips zonder nummering:** stappenplan en tips zijn losse alinea's zonder cijfers of bolletjes. Verwijs in de tekst dus nooit naar "stap 2"; beschrijf wat er gedaan wordt.
- **Elk historisch voorbeeld een eigen beeld:** twee ontdekkingen die op elkaar lijken (Moroń 1925 en Sprague 1939) krijgen elk een eigen uitklapper en een eigen visual. Kun je de echte data niet vinden of controleren, toon dan tijdelijk "bron onbekend", nooit een beeld dat er alleen op lijkt. Geen schijnvertoning.
- **Een bewijs in stappen:** een bewijs met meer dan één idee is geen enkel beeld met alles erop. Elk idee krijgt een eigen tab, elke tab een reeks met Stap +1 en Herstel, en per stap komt er één ding bij. Voorbeeld: Zijde (24, dan 23, dan 22, 1 hokje over) en Rand (4 × 70 = 280; 12 randtegels; hoeken tellen dubbel; minstens 281).
- Een feit uit de bron dat je niet kunt laten zien, noem je als uitkomst ("het bewijs laat zien dat …"). Teken nooit een legging die niet bestaat. Een schets krijgt "schets, niet op schaal".
- Moet een verschil van één eenheid zichtbaar zijn (280 tegen 281), zoom de schaal dan in (bijvoorbeeld 272 tot 282) en laat het afgebroken begin van de balk zien.

### Selectors bij geneste uitklappers

- Een regel voor de laatste uitklapper van een lijst gebruikt het kindteken (`.lijst>details:last-child`), niet een spatie. Met een spatie krijgt ook een uitklapper binnen een uitklapper een onderlijn, en dan staan er twee lijnen onder elkaar.

### Omlijsting van voorbeelden

- De omlijsting om een voorbeeld op deze pagina (rand en ronde hoeken) hoort bij de pagina die de stijlgids toont, niet bij de stijl zelf. Die is in een voorbeeld niet aan te passen. Een voorbeeld behoort er daarom niet op te rekenen: laat elementen niet tot de rand lopen, maar houd minstens 32 px (space-6) vrij, zodat de afronding van de omlijsting niets afsnijdt en de stijl van het voorbeeld zelf (2 px radius, geen randen) ongestoord blijft.

## Echt of abstract (optioneel)

Alleen voor onderwerpen met een herkenbaar echt voorwerp (stoep, kanonskogels, kubus).

- Een wisselknop in de kop zet alle beelden tegelijk op wiskundig (vlak grijs) of echt (foto-textuur). De keuze wordt bewaard in `localStorage` en geldt ook in 3D: textuur op de kubussen, metaal voor de kogels.
- Gebruik voor echt een foto, geen berekende textuur: die ziet er nep uit (wolkerig, rare korrel, afschuiningen als in PowerPoint).
- Bron: CC0-foto's (Poly Haven, ambientCG) op 1K, als data-URI in het bestand, zodat de pagina één bestand blijft. Reken op ongeveer 350 kB extra.
- Knip uit de foto losse stenen, alleen het binnenste stuk zonder voeg. Elke tegel krijgt er willekeurig één (met een seed), soms gedraaid of gespiegeld, met een eigen onregelmatige omtrek. Controleer elke uitsnede op een blad met alle uitsneden.
- Een markering op een echte steen is een tint (`multiply`), geen vlakke vulling, zodat de steen zichtbaar blijft.
- Toon eerst voorbeelden en bouw pas in na een keuze. Een textuur is smaak.

## Controle voor oplevering

- Test op 360 px breed en in landscape: niets breekt af en er is geen horizontale scroll buiten de tabs.
- Trek in gedachten een verticale lijn door de pagina: alles begint op dezelfde x.
- Heb je een fix doorgevoerd naar alle gelijke elementen? Staat er geen uitleg direct onder een formule? Kloppen enkelvoud en meervoud? Past de hint bij het apparaat?
- Werken de gebaren met touch én muis?
- Raad niet. Twijfel je welk element de gebruiker bedoelt, laat hem dan iets loggen of vraag het. Stel op mobiel nooit "bekijk de bron" voor.
- Vraagt de gebruiker alleen de gewijzigde regels, geef dan alleen die.
- Taal: wissel midden in een spel; alles verandert, niets verschuift, data blijft Nederlands.
- Menu en canvas: staand en liggend op 360px; niets bedekt het canvas, canvas past naast of onder het menu.
- Lees de pagina als lezer: staan er woorden die alleen voor de maker betekenis hebben (haak, brug, id, fase)? Weg ermee.
- Uitklappers: eerste open, accordeon, de aangetikte kop blijft op zijn plek, "Alles uitklappen" werkt.
- Staan bediening en canvas samen in één scherm onder de plakkende kop (360×640)? Meet het, schat het niet.
- Tik elke stapdemo door, in beide talen: blijven de knoppen op dezelfde plek? Meet het.
- Doorloop elke stapdemo tot de laatste stap: staat de markering er nog en zegt de slotregel waar het laatste stuk ligt?
- Test beide weergaven (echt en wiskundig) in licht én donker.
- Zoom elk 3D-model op een echte laptop met trackpad én muiswiel: gaat het geleidelijk, en scrolt de pagina niet mee?
- Is het beeld bovenaan een uitsnede? Dan zijn er geen afgesneden vormen en wordt er niets verklapt.
- Klik elke bronlink aan.
