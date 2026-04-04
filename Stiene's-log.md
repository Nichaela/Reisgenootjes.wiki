# Over dit project
Tijdens dit project heb ik me niet alleen op front-end verder ontwikkeld maar heb me ook gefocust op back-end. Iedereen week leerden ik nieuwe termen, begrippen en workflows en maakten deze eigen. De voortgang hiervan vind je terug in deze wiki. De ontwikkelingen en bewijslast staan per competentie beschreven en de bronnen die ik heb gebruikt staan onderaan. 


***


# 1. Oriënteren en begrijpen
**Onderzoekt met nieuwsgierigheid en leergierigheid, analyseert en brengt inzichten in kaart, en ontwikkelt daardoor een referentiekader dat richting geeft aan concepten en ontwerpkeuzes.**

**Github**
GitHub is de plek waar je je code opslaat en samenwerkt met je team. Je werkt niet direct in de hoofdcode(main), maar in een soort eigen kopie van het project. Zo is alles redelijk overzichtelijk en kun je fouten maken zonder dat het de rest kapotmaakt.
* Maak een repository aan of clone een bestaande met git clone 
* Werk lokaal, sla op met git add, git commit -m 'beschrijving' en dan git push
 
**Merge conflicts**
Waar ontstaan merge conflicts?
Meestal bij het pull request mergen in GitHub
Of bij git pull in VScode GitHub laat het ook zien met een melding:
"This branch has conflicts that must be resolved"
Dan moet je het bestand aanpassen en opnieuw committen.

**een pull request**
Hoe ik het begrijp is dat je aan je eigen stukje code, in je eigen branch werkt. Bijvoorbeeld de filter functie. Als je deze wilt toevoegen aan de main, dus de algehele code waar je met je team aan werkt doe je een pull request om hem samen te voegen. Jijzelf of je team genoten kunnen er dan naar kijken en evt handmatig mergen als er merg conflicten ontstaan. Hier in moet je goed opletten en is het belangrijk dat je goed overlegd met je team. Wat we tijdens het project merkten is dat als je overal veilig 'keep both changes' doet je bestand heel snel rommelig wordt dus het is goed om te kijken wel stuk code nieuwer is, die van jouw(Accept Current Change) of die al bestond(Accept Incoming Change)
* Maak een nieuwe branch aan in VScode
* Werk je feature uit en push de branch naar GitHub
* Ga op GitHub naar jouw branch en klik op "New pull request"
* Schrijf een korte beschrijving van wat je hebt gedaan

**API en asynchrone functies**
Een API, application programming interface is een soort koppeling tussen twee systemen zodat ze kunnen communiceren. jouw gemaakte site vraagt gegevens op bij een andere website of dienst. Met 'fetch' kan je een online web-API aanroepen. Het ophalen van de data is een beetje traag en je de Javascript gaat hier niet op wachten en hiervoor gebruik je een asynchrone functie. Dan kan je programma ondertussen gewoon door met andere dingen laden. Met Await geven we aan dat we op het resultaat wachten en dit werkt alleen binnen een asynchrone functie.

**HTTP requests**
Http word gebruikt voor het uitwisselen van bestanden tussen browsers(clients) en webservers. De browser doet voor elk bestand een request en de server antwoord weer met een response.
De HTTP methods:
> * Get - voor het opvragen van data uit de server
> * Post - om formulier data naar de server te sturen
> * Put - aanmaken data op de server
> * Patch - updaten van data
> * Delete - verwijderen van data


| Toepassing in het project |
|--------------------------|
| <img width="300" src="https://github.com/user-attachments/assets/c680561f-2f48-46c0-b8d3-d78249f98c37" alt="Schermafbeelding"> |

**NodeJS en Templates**
Normaal draait JavaScript alleen in de browser. Met Node.js kun je JavaScript ook op je computer of server draaien, dus buiten de browser. 
Op die manier kan je een server bouwen die verzoeken van gebruikers ontvangt en beantwoordt. Templates zijn HTML-bestanden met lege plekken erin, die je met echte data vanuit je server kunt opvullen voordat de pagina naar de browser wordt gestuurd.
Die templates hebben een bepaalde structuur:
* <% %> — voert JavaScript uit, maar laat niets zien op de pagina. Gebruik je voor loops en if-statements.
* <%= %> — voert JavaScript uit én laat het resultaat zien op de pagina.
* <%- %> — zelfde als die eerste maar dan zonder de HTML te escapen. Gebruik je als je HTML wilt invoegen, bijvoorbeeld vanuit een andere EJS-bestand. (include)

**MongoDB**
MongoDB is een database waar je data in opslaat, maar dan niet in rijen en kolommen zoals Excel, maar als losse documenten die op JSON lijken. Dat werkt fijn samen met JavaScript omdat de data al in hetzelfde formaat is. Via Mongoose geef je aan hoe zo'n document eruit moet zien.

**Libraries en ListJS**
Een library is kant-en-klare code van iemand anders die je in je eigen project kunt gebruiken, zodat je dingen niet zelf hoeft te bouwen. List.js is zo'n library. Super handig alleen heb ik het niet gebruikt in dit project want ik kwam er net te laat achter dat dat ook nog kon. Wel heb ik me er even in verdiept voor het geval dat ik in de toekomst nog een matching pagina zou maken. Ik zou dan Match.js kunnen gebruiken. Die berekend de score tussen twee gebruikers op basis van gedeelde interesses of bestemmingen. Stond gewoon op NPM dus ook niet eens zo moeilijk:)

**Multer**
Wanneer iemand een foto uploadt via een formulier, stuurt de browser die afbeelding op een speciale manier mee. De server begrijpt dat niet zomaar, daar heb je Multer voor nodig. Multer vangt de afbeelding op, slaat hem op en geeft je de bestandsnaam terug zodat je die kunt bewaren.
In onze app kun je dit vinden bij het aanmaken van een profiel. Hier kunnen gebruikers een foto uploaden. Op de matchingpagina haal je vervolgens de profielen op uit de database, inclusief die bestandsnaam, en gebruik je die om de bijbehorende foto te tonen bij elke mogelijke match. Ik gebruik het dus enkel om foto's eigenlijk op te halen. Laura heeft Multer verder aangemaakt in de back-end dus ik heb alleen dit toegevoegd in de server om de foto's daadwerkelijk te kunnen zien:

**Security**
In ons project hebben we een aantal dingen toegepast om de app veiliger te maken. Zo worden wachtwoorden niet zomaar opgeslagen in de database, maar eerst versleuteld met bcrypt. Daarnaast checken we bij elke pagina die alleen voor ingelogde gebruikers bedoeld is of er daadwerkelijk iemand ingelogd is, via een sesssiecheck.

**Routers en MVC's**
Met routers splits je je routes op in losse bestanden, bijvoorbeeld één bestand voor alles rondom gebruikers en één voor reizen. Die koppel je dan aan je hoofdserver. Zo blijft server.js kort en overzichtelijk.
MVC staat voor Model, View, Controller en is een manier om je code op te splitsen in drie lagen. Het model regelt alles met de database, de view is je template die de gebruiker ziet, en de controller zit daar tussenin en regelt de logica. Dat maakt je code makkelijker te lezen, aan te passen en uit te breiden.
We hebben dit uiteindelijk niet toegepast, maar achteraf als we meer tijd hadden gehad en dit eerder hadden geleerd konden we het zeker goed gebruiken omdat server.js aan het einde behoorlijk lang was geworden en het steeds spannender werd om te mergen.

Verder zijn dit wat aantekeningen die ik tijdens de les gemaakt heb weet niet of het duidelijk is maar het heeft me wel geholpen om de abstracte logica van dit vak eigen te maken en uiteindelijk mee te werken voor het project:

| | |
|--|--|
| <img width="300" src="https://github.com/user-attachments/assets/7d3130c0-797d-492e-80d3-2cec5efbf5d5" alt="IMG_0713"> | <img width="300" src="https://github.com/user-attachments/assets/b9128439-7aba-4760-8105-f6a71fcaee11" alt="IMG_0714"> |
| <img width="300" src="https://github.com/user-attachments/assets/a7b46d88-5cdc-4314-b4cb-bd64c3bac112" alt="IMG_0715"> | <img width="300" src="https://github.com/user-attachments/assets/acc583a5-8ffa-4fc1-be42-8d7e74c8db31" alt="IMG_0716"> |

***


# 2. Conceptualiseren & verbeelden
**Ontwikkelt vanuit opgedane inzichten passende ideeën, maakt abstracte visies concreet, en legt verbanden waar die nog niet bestonden. Creëert meerdere opties door een experimentele houdingen en divergente aanpak.**

**Week 4:**
Ik heb samen met mijn team nog een keertje het programma van eisen kritisch doorgelopen. Wat kan nog concreter omschreven worden, wat heeft toch minder prioriteit. Dit leek me slim zodat we en allemaal beter begrepen wat de doelen waren en omdat we als feedback kregen dat we het iets haalbaarder voor ons zelf moesten maken.

**Week 5 (onderbouwing schermen)**
De user interface principes in het kunnen je terug zien in de consistentie natuurlijk dus overal de zelfde titels, kleuren en knoppen. 
De labels die Roos bijvoorbeeld heeft in de onboarding heb ik weer in mijn matchingpagina.

We hebben een duidelijke visuele hiërarchie door de belangrijke informatie zoals titels of knoppen meer op te laten vallen door grootte, kleur en/of positie. En we zorgen voor genoeg witruimte tussen de verschillende elementen en components.


<img width="641" height="645" alt="Ontdek" src="https://github.com/user-attachments/assets/5fa71ed3-ad2d-447a-889a-0c167c30e814" />
<img width="698" height="252" alt="Scherm­afbeelding 2026-03-12 om 10 07 22" src="https://github.com/user-attachments/assets/c1d42349-3937-4119-a1e7-b21b02ead99a" />
<img height="600" alt="swipen" src="https://github.com/user-attachments/assets/30086a62-8f97-4a67-bb83-5eec2c604a09"/>


***


# 3. Prototypen & uitwerken
Werkt concepten uit door content, beeld en code te combineren tot een samenhangend geheel. Werkt meerdere opties uit in varianten en variaties.

**Week 3:**
Met het team hebben we samen de stijl uitgewerkt en een styleboard gemaakt met kleur, fonts en al sommige components zodat we snel aan de slag konden met de frond-end en zo kunnen we met z'n vijven goed één lijn aanhouden. Het stijlbord heeft Annabel donderdag gepresenteerd.
We hebben gekozen voor een simpele maar toch bijpassende stijl die zowel serieus aanvoelt als tijdloos. We hebben gekeken naar andere reis apps en websites en hebben daar onze eigen draai aangegeven zodat we er wel uitspringen en het uniek is.

<img width="612" height="774" alt="Moodboard" src="https://github.com/user-attachments/assets/2618a26d-5a3e-414e-81d7-29df3634e548" />


Roos en ik hebben alle schermen uit het Programma van Eisen uitgewerkt in Figma. Roos en ik hebben samen veel ontwerp ervaring dus kunnen we met zijn tweeën goed de stijl bewaren en blijft het ontwerp goed consistent.

<img width="795" height="496" alt="Scherm­afbeelding 2026-03-02 om 12 52 34" src="https://github.com/user-attachments/assets/4ed1c85f-c514-4f71-b618-b000f503159c" />

**Week 4:**
We waren als team lekker bezig toen we bedachten dat we nog helemaal geen logo hebben. Dat kan natuurlijk niet dus heb ik in de trein een toepasselijk logo gemaakt. Hier wilden ik niet te veel tijd mee kwijt zijn maar heb toch wel wat versies gemaakt en geëxperimenteerd waar we de leukste hebben gekozen. Deze vonden we bij Reisgenootjes passen omdat de 2 personen in het font passen bij het zoeken naar mensen en samen zijn en het vliegtuigje slaat weer goed aan bij reizen. Die dashed lijn van het vliegtuigje komt ook terug in de illustraties waardoor het één geheel is.

<img width="755" height="198" alt="LogoOntwerp" src="https://github.com/user-attachments/assets/8142a73c-f250-4db6-a461-76934c9f1ded" />


**Week 5:**
Nadat het design in Figma zo goed als af was hebben we de schermen onder het team verdeelt. Ik ging aan de slag met de errorstate state en loading state. De loading state was uiteindelijk niet nodig omdat we die helemaal niet gebruiken. Of dat is niet de bedoeling. omdat dat wel weinig was heb ik ook het match scherm erbij genomen. Ik had bedacht dat het slim was om eerst het scherm te bouwen in simpele HTML/CSS met evt al wat JS en hem daarna om te bouwen naar template model. Dit was ook de enige optie omdat heel veel info nog niet op te halen was vanuit te database. 

**Week 6:**
Deze week heb ik me vooral bezig gehouden met het verbouwen van mijn simpele html pagina's naar echte EJS templates. Het was echt leuk om te zien dat dingen gingen werken zoals wij het hadden bedacht. Soms was het even lastig met hoe ik nou precies iets moest laten werken in de server. Ik heb daarbij hulp gehad van Ivo, Claude(ai) en mijn teamgenoten. Het was ook een beetje een rommeltje omdat we bij merge conflicten soms beide stukken hielden om errors te voorkomen. Deze heeft Roos gelukkig opgeruimd en we weten nu dat we daar op moeten letten.

<img width="765" height="241" alt="Scherm­afbeelding 2026-03-18 om 14 22 12" src="https://github.com/user-attachments/assets/1fea20a5-a82d-46f3-b87d-fc75e940c948" />

De matchroute moet gegevens van andere personen uit de database halen om te laten zien aan de gebruiker. Ook het stukje code dat de geboortedatum omrekent naar een leeftijd staat erin. Eerst werkten dit niet omdat het alleen in een js bestandje stond. EJS wordt server-side uitgevoerd, op het moment dat de pagina wordt opgebouwd. Een los JavaScript bestand wordt pas client-side uitgevoerd, in de browser, nadat de pagina al geladen is. De leeftijdsberekening moest daarom verplaatst worden naar de server-side route in server.js. Toen we daar achter kwamen hebben we het dus zo opgelost.

**Week 7**
De puntjes op de I! Ik heb de laatste bugs uit mijn pagina's gehaald en eventjes goed gemerged De foto's van de profielen deden het namelijk nog niet bij iedereen omdat ik nog niet had gemerged nadat ik alle profielen had aangemaakt. Dus deze staan nu bij iedereen netjes:) Verder heb ik getest en deze testresultaten zo goed als ik kon nog verwerkt. In het vervolg moet ik iets eerder testen zodat het nog beter voldoet aan de wensen van de gebruiker.

- Readme aandeel?


***

# 4. Evalueren
**Organiseert gestructureerde gebruikerstests en evaluaties met belanghebbenden, verzamelt waardevolle feedback op het product en verwerkt deze op een effectieve manier in het ontwerpproces. Reflecteert kritisch op eigen ontwerpkeuzes.**

**Week 6:**
We gaan onze 'app' valideren aan de hand van de volgende CMD method:
-Thinking out loud
De test personen die ik heb ondervraagd zijn mijn zusje en een wat collega's. Alle hebben een affiniteit met reizen dus zouden de app ook zelf kunnen gebruiken.

* Vragen die worden gesteld per pagina:
* Wat kan je hier doen denk je?
* Wat valt je op?
* Wat mis je hier?
* Hoe zou je dit aanpakken?
* Waarom denk je dat dit zo moet?

Pagina's die ik test:
* Profiel aanmaken
* Match pagina
* Profielpagina
* Discovery en aanmaken van een post
* Algeheel design (UI en ontwerpkeuzes)



**Week 7:**
Uit de testen kwam de volgende Feedback:

**Rosanne, Mijn zusje**
* Het ontwerp ziet er erg overzichtelijk en verzorgt uit. Het is herkenbaar en ik vind de interesses heel leuk gedaan. Ik denk dat je wordt gematched aan de hand van interesse.
* De app lijkt wel veel op een dating app dus ik ben bang dat het daar ook voor gebruikt kan worden. Misschien moet er nog iets van een reis element in dat het echt een reisapp maakt. 
* Ik vind het logisch dat als je een match hebt, je gelijk naar chat gaat.
* Ik zou op de gallerij willen klikken op de foto's groter te maken.
* Je kan je profiel niet aanpassen, dus hoe moet ik mijn foto's aanpassen? Ik verwacht een potloodje in de hoek ofzo.
* De bio is niet te zien op de profiel pagina
* Rosan ging eerst naar profiel om een post aan te maken. 'Oh wacht gwn op het plusje! Ja, logisch.'

| | |
|---|---|
| ![IMG_0717](https://github.com/user-attachments/assets/76d325b5-e68e-4ad9-b4f1-73590d44aa64) | ![IMG_0718](https://github.com/user-attachments/assets/4856448c-8d15-494d-bf00-5bfa6c6e7212) |

**Joey, een collega**
* De stijl ziet er gaaf uit! Maar misschien iets te formeel voor reizigers. Of naja de kleuren vooral het lettertype en die streep maken het wel weer speels.
* Ik zou de bio graag langer willen zodat ik beter kan zien wat ik typ. Dus meer een soort box.
* Kan ik mijn profiel niet wijzigen. Ik zo dat graag willen doen door bijvoorbeeld op instellingen te klikken op profiel
* De eerste foto op de matching pagina is wat lang waardoor ik niet meteen snap dan ik naar beneden moet swipen.
* Het is simpel om een reis aan te maken maar ik zou misschien bij leeftijd of gender kunnen aangeven dat het niet uitmaakt
* Je kan niet op een soort go knop klikken bij filters. Dat is wat onduidelijk.


| |
|---|
| ![IMG_0722 2](https://github.com/user-attachments/assets/549b5475-dada-42ca-8a1c-325bd8dffa5e) |


**Wendy, een collega**
* De typografie ziet er schattig uit en past wel bij reizen ook.
* De profielpagina voelt nog wat leeg misschien kan daar nog iets van een reisverslag of mijlpalen.
* probeerd eerst op een profielfoto te tikken om meer info te zien, maar er gebeurde niks. Ze verwachtte daar een uitgebreide profielweergave.
* Het zou leuk zijn als je een reisgeschiedenis kon bijhouden, zodat je kunt zien met wie je al eerder op reis bent geweest.
* Ik zou graag reviews of ratings kunnen zien van eerdere reisgenootjes, zodat je weet wat je kunt verwachten van iemand.

| |
|---|
| ![IMG_0729](https://github.com/user-attachments/assets/035f1ddd-ebfb-4f5c-afb6-a29504a253ad) |

***


# 5. Samen ontwerpen
**Reflecteert kritisch op eigen rol en handelen binnen het team, vraagt hier regelmatig feedback op en verwerkt deze teneinde het teamproces te verbeteren en de persoonlijke ontwikkeling te sturen**. 
**Presenteert het ontwerpproces gestructureerd en overtuigend aan teamleden en andere belanghebbenden, met duidelijke argumentatie en visuele ondersteuning.**

**Week 4**
Van Ivo kregen te horen dat we al lekker bezig waren. We hebben ons kanban bord laten zien en vertelt waar iedereen mee bezig was. Ik was toen nog bezig met de details voor de errorstate. Ivo zei dat niet zo belangrijk nog was dus ben ik gelijk begonnen aan de matching pagina die ik ook moest maken. Verder was de taakverdeling duidelijk en wist iedereen in het team waar we aan toe waren.

**Week 5**
Het gaat erg goed met het project en met de samenwerking. We overleggen veel ook buiten de lessen om. We vragen vaak hulp aan elkaar en als we iets nodig hebben van een ander teamlid kijken we er samen naar. Als we een pull request doen handelen we die eigenlijk altijd zelf af. Dat is lekker snel en als er iets is vragen we het mondeling aan elkaar. Als tip kregen we mee dat we onze commit-message wat kunnen verduidelijken en een beschrijving toevoegen in Github. Dat kunnen we dan mooi als onderbouwing gebruiken voor de competenties.
Verder gaan we nog de Package.json aanvullen met een beschrijving, titel en een license. Dat laatste ga ik verder onderzoeken voor ons team. Verder gaat Nicha bezig met de beveiliging en Annabel met Lintjs.
-> choose a license

**Week 6**
Voor het werkend maken van de match pagina heb ik Sonja om hulp gevraagd omdat ik een beetje vastliep in de logica ervan dus heb ik het samen met haar even uitgetekend. Nu ga ik daar even wat mee proberen.
In het gesprek met Ivo kwam deze week naar voren dat we in onze wiki's de onderzoeken en keuzes nog iets beter kunnen onderbouwen.
Verder gaan we volgende week wat meer proberen pull requests van andere teamgenoten uit te voeren en te checken zodat het beter zichtbaar is van wat we doen.

Roos, Nicha en ik hebben op donderdag even de server doorgelopen om deze op te schonen. Annabel had van Sonja gehoord dat als je dingen uit comment in de server ze toch nog wel worden gelezen dus dat heb ik er van mijn kant ook even uitgehaald en opgeschoond.

**Week 8**
Er was nog een mooi voorbeeld, Ik mijn dingen aan het opschonen met linter maar had dit per ongeluk op de main gedaan(matchen en main lijkt op elkaar) Dit was me gelukkig nog nooit gebeurt. Ik wilden gelijk tijdig syncen als iet pushen maar dat snapt het systeem niet wat hij moet volgen dus daar ging het fout. Ik had de hele server code van Roos gekopieerd en de 3 merge conflicten die dat opleverden opgelost in VScode. Dit kon gwn omdat ik de laatste versie van de server van Roos had en verder zelf niets had gewijzigd. Sonja heeft meegekeken maar uiteindelijk heb ik het zelf opgelost.



**Week 7**
We hebben als feedback gekregen dat we de pull requests meer met elkaar via Github moeten doen. Dus nu assign ik bij grote veranderingen een teamlid en kijken we er even goed samen naar maar is dat ook zichtbaar in Github en kunnen we het makkelijk terug vinden als er iets mis gaat. Dit blijkt ook handig omdat de server.js steeds langer en gecompliceerder aan het worden is.
| |
|---|
| <img width="1321" height="942" alt="Scherm­afbeelding 2026-03-19 om 14 54 25" src="https://github.com/user-attachments/assets/f55f65ff-cfa8-43a0-8ce2-af8f033ae196" /> |

Ik ben niet de beste in mooie nette css schrijven. (Ik ben daar ongeduldig mee en ik wil gewoon dat het er mooi uit ziet) Dat weet ik van mezelf dus heb ik Nicha en Roos gevraagd of ze die even konden nalopen, omdat ik weet dat zij hier wel netjes en contentieus in zijn:)


***


# 6. Professioneel en georganiseerd ontwerpen
**Ontwikkelt een gedetailleerd projectplan met taken en verantwoordelijkheden, en houdt nauwkeurige documentatie bij van alle fasen van het ontwerpproces, inclusief notulen, beslissingen en feedback van belanghebbenden.**

**Week 4:**
De volgende stap in ons project was het verdelen van de schermen onder de teamleden. Hiervoor hebben we een Kanban bord aangemaakt in github waar we samen alle belangrijkste schermen op hebben aangemaakt als issue. Iedereen koos welke ze wilden coderen. Het is fijn dat we dit in Github kunnen doen want dat houdt het overzichtelijk en iedereen weet ook waar ze aan toe is en waar andere mee bezig zijn.

| |
|---|
| <img height="878" alt="kanban bord" src="https://github.com/user-attachments/assets/9bd52aa0-8128-4b72-ba52-77194ca4aa89" /> |

**Week 7**
We hebben even samen gekeken naar waar iedereen mee bezig was, wat die heeft gedaan en wat we nog moeten doen. De deadline komt namelijk steeds dichterbij en het is goed om op tijd even een kleine inventarisatie te maken.
Ik loop aardig op schema. Ik heb de frond-end van matching en profiel gedaan, de stijl en logo gemaakt, en de backend gekoppeld aan beide pagina's. Nu rest enkel nog even wat positioning van buttons en de foto's ophalen vanuit de database zodat die ook zichtbaar worden op de pagina.

**Week 8**
We hebben een lijst gemaakt met standaarden en alles om onze app langs te leggen. Er kwamen nog wat punten naar boven die we nog even moesten checken. Deze hebben we verdeeld over het team.
| |
|---|
| <img width="620" height="715" alt="Scherm­afbeelding 2026-03-30 om 14 35 22" src="https://github.com/user-attachments/assets/987fc2f3-5f8c-403a-b6b5-2a32287fc83f" /> |


***

# 7. Vakkundig en onderzoekend ontwerpen
**Ontwerpt volgens professionele standaarden zoals WCAG-richtlijnen, technische specificaties en visuele hiërarchie en consistentie, en integreert deze correct in het eindproduct.**

**standaarden en linters**
In week 8 had ik eindelijk een idee van wat linters nu precies is. Een linter is een soort tool die je code automatisch controleert op fouten en stijlproblemen. Denk aan ontbrekende puntkomma's, verkeerde inspringing of variabelen die je aanmaakt maar nooit gebruikt. Het helpt om de code consistent en netjes te houden, zeker als je met een team werkt.
Voor ons groepje had Annabel de linter al aangemaakt en Nicha heeft er meer aan toegevoegd. Ik heb er in het begin vooral ruzie mee gehad maar daarna snapten ik hoe ik het kon gebruiken. Wel denk ik dat je dit echt aan het begin van het project moet installeren anders krijg je mega veel foutmeldingen die je weer op moet lossen.


**performance**
De performance van onze site is wel prima, beetje aan de lage kant. Ik heb below the fold wel lazy loading gebruikt maar omdat we verder niet veel scroll hebben kan dit niet overal. De performance heb ik gecontroleerd via Lighthouse in de browser.
Wat ik in het vervolg zou toe voegen (kwam hier een beetje laat achter) is sharp installeren. Die comprimeert of verandert geuploadden Jpeg of png naar Webp. Dit werkt ook goed samen met Multer. Nu had ik net alle profielen er mooi en netjes ingezet dus ging het voor de performance nu niet meer zoveel uitmaken.
Daarnaast zou het 'minifyen' van CSS en JS de laadtijd verder kunnen verbeteren.

| |
|---|
| <img width="867" height="528" alt="Scherm­afbeelding 2026-03-31 om 15 15 39" src="https://github.com/user-attachments/assets/d67897ea-4fe1-4087-9d50-669a03148a83" /> |


**toegankelijkheid**
In week 8 zag ik dat de oranje tekstkleur te licht was en daardoor slecht leesbaar. Ik heb de kleur iets donkerder gemaakt en dit gecontroleerd via een contrastchecker. Daarmee voldoet de tekst nu aan de WCAG-norm.

| | |
|---|---|
| <img width="1234" height="453" alt="Scherm­afbeelding 2026-03-31 om 14 17 47" src="https://github.com/user-attachments/assets/fa229fad-daf9-4519-bb62-5346b455f5ea" /> | <img width="373" height="521" alt="Scherm­afbeelding 2026-03-31 om 14 17 35" src="https://github.com/user-attachments/assets/ea68c163-8af8-4a6f-a365-e4b1fbc7280f" /> |


**License**
In het groepje was ik verantwoordelijk voor de juiste license. Ik heb eerst onderzocht welke licenses er zijn en wat voor ons relevant is.

Nicha wilde eigenlijk liever een uitgebreidere license, omdat ze bang was dat iemand zomaar met onze code aan de haal zou gaan. Dat is een goed punt, maar na wat onderzoek ben ik tot de conclusie gekomen dat een strengere license voor ons project niet perse de oplossing is.

Een uitgebreide license zoals de GPL zou een beetje overbodig zijn. GPL is eigenlijk bedoeld voor grote projecten waarbij je echt wil afdwingen dat iedereen die jouw code gebruikt, zijn eigen code ook open source moet maken. Die bescherming is voor een lokaal schoolproject niet nodig.

Uiteindelijk heb ik getwijfeld tussen twee licenses die goed bij ons project aansluiten: Apache 2.0 en MIT. Als je de twee naast elkaar legt, is er eigenlijk niet zoveel verschil. Het verschil zit hem voornamelijk op juridisch gebied: Apache 2.0 biedt patentbescherming, wat betekent dat gebruikers van de code geen patentclaims kunnen indienen tegen de maker. Ook vereist Apache 2.0 dat wijzigingen in de code gedocumenteerd worden.

Uiteindelijk heb ik gekozen voor MIT. Deze license wordt wereldwijd het meest gebruikt en is de standaard binnen veel open source projecten. Belangrijk voor Nicha's punt: MIT vereist wel dat de originele license en de namen van de makers altijd meegeleverd worden als iemand de code gebruikt of verspreidt. Iemand kan dus niet zomaar claimen dat het zijn eigen werk is. Voor ons schoolproject is de extra juridische bescherming van Apache 2.0 verder niet nodig. MIT is kort, duidelijk en wordt door iedereen herkend, ook door platforms zoals GitHub.

| |
|---|
| <img width="1004" height="918" alt="Scherm­afbeelding 2026-03-23 om 10 34 25" src="https://github.com/user-attachments/assets/2e24dc5d-af35-41d1-83ca-b187b778884b" /> |


***

# Bronnen

https://stackoverflow.com/questions/65744362/how-to-align-icon-to-left-and-text-to-the-right-of-it
https://fossa.com/blog/open-source-licenses-101-apache-license-2-0/
https://accessibleweb.com/color-contrast-checker/
https://cmdmethods.nl/
https://www.sonarsource.com/resources/library/linter/
https://www.npmjs.com/
https://www.youtube.com/watch?v=nCKdihvneS0
https://www.youtube.com/watch?v=1m4RRnu7sY4
https://www.youtube.com/watch?v=FDXSgyDGmho

**AI disclaimer**
Tijdens de ontwikkeling van Reisgenootjes is gebruikgemaakt van AI-tools zoals ChatGPT en Claude als ondersteuning. Dit is ingezet bij:

Het schrijven en debuggen van code
Het oplossen van technische problemen
Het formuleren van teksten en feedback

Alle gegenereerde output is door mijzelf gecheckt, eigen gemaakt, aangepast en verwerkt in het project. De uiteindelijke keuzes en implementaties zijn van mijzelf.
***
