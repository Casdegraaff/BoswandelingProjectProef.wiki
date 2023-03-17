# Pipeline
***
## Art
### Inhoud
* Pre-production
* Production
* Taakverdeling
* File informatie en structure
* Naming conventions
* styleguide

### Pre-production
We hebben al onze ideeën naast elkaar gelegd en zijn vervolgens op één concept gekomen voor
onze game en minigames. We zijn allemaal in ons eigen software aan de slag gegaan om onze ideeën
een visueel beeld te geven. In deze eerste week van het project hebben we regelmatig vragen
gesteld.

### Production
We hebben er voor gekozen om alles in Adobe Illustrator uit te werken, in onze styleguide hebben
we besloten om te werken met niet meer dan vier kleuren.
De afbeeldingen voor de puzzel zijn wel gemaakt in Adobe Photoshop, hier was wat meer vrijheid
voor kleurgebruik en software mogelijk.
Voor de developers is er gekozen om Unity versie 2021.3.16f1 te gebruiken

### Styleguide
Dit is de link naar onze google docs styleguide: Styleguide link

### Taakverdeling
We willen graag agile werken, we hebben een gezamenlijke trello aangemaakt waar we alle losse
taken in zetten. Zo kan iedereen ten alle tijden inzien welke taken er nog gedaan moeten worden en
welke prioriteit ze hebben en zelf iets kiezen. Op deze manier zorgen we er voor dat we niet achter
kunnen lopen met een specifiek onderdeel van de minigames als er iemand vast hangt.
We hebben een artlead aangegeven zodat er één persoon is die de stijl bij houdt en zorgt dat het
project goed loopt, dit persoon houd ook bij wat de progressie is van de art.
Voor de developers hebben we ook een devlead, deze rol is zo goed als hetzelfde. Dit zorgt ervoor
dat ook implementatie en progressie voor de developers wordt bijgehouden.

### File informatie en structure
We gaan voor illustrator bestanden met de Iphone 7/8/9 preset met een canvasgrootte van 750 x
1334, exporteren doen we met PNG’s en SVG’s. SVG filetype hebben we als backup gekozen omdat
dit goed werkt met vector bestanden, hiermee hebben we de keuze bij de developers liggen om een
keuze te maken met welke bestandsoort zij het liefst gebruiken of wat het fijnst werkt voor hen.

### Naming conventions
We hebben alleen maar 2D art dus we hoeven veel minder soorten namen te gebruiken, wij hebben
onder andere gekozen voor de komende namen:

### Voor UI:
* UI_assetnaam_01
* UI_assetnaam_minigame_01
* Voor achtergronden:
* BG_assetnaam_minigame_01

### Voor losse onderdelen:
* SP_assetnaam_01
* SP_assetnaam_minigame_01
***
## Scripts
Voor het ontwikkelen van de Scripts hebben wij deze punten gevolgt: 

### Onderdelen:

1. UI: Dit is alles wat je ziet buttons en menu's. 
2. Game Mechanics: Alle systemen en regels van het Product. Zoals physics, score en sound.
3. Tools: Alle hulpmiddelen die we hebben gebruikt bijvoorbeeld: Unity packages

### Volgorde: 
1. Als development team stellen we vast wat er gemaakt moeten voor het project. De onderdelen die we bedacht hebben zetten we het als To Do's in Trello. Als ze in Trello staan verdelen we de taken onder de developers.

2. De programmeur begint met het leggen van de basis componenten, Bijvoorbeeld: de UI screens of het maken van een aparte branch waar de developer op gaat werken. 

3. De programmeur gaat als de basis staat aan het werk met de code. Tijdens het schrijven houdt hij zich aan de code conventies en de regels die we hebben afgesproken als team zoals: de benamingingen van fucties of de leesbaarheid van de code. 

4. Als een machanic af is pusht de developer het naar de branch en maakt een pull request. De pull request moet gecontroleerd worden door een andere developer. 

5. Als de pull request is goedgekeurd wordt hij gemerget met de main branch.
***
## Audio & Sounds

### Onderdelen:
1. Er is bijvoorbeeld muziek voor op de achtergrond om de game's leuker te maken en om de omgeving te weergeven.
2. Sound effects voor als je dingen doet in de game bijvoorbeeld een nootje dat in een mand valt.

### Volgorde
1. Online muziek/sound Effects vinden en die downloaden.
2. Die in de game zetten en die aan linken aan de audio player in de game. 
3. Dan met de behulp van code maken dat hij speelt op het moment dat de speler op de start knop drukt.
4. Tijdens het spelen van de game krijg je ook sound effects als je bepaalde doet in de game.
5. Maken dat als de game klaar is de muziek stopt en je het win muziekje hoort. 