

## 1. Oriënteren en Begrijpen

Mijn component voor dit project is het programmeren van de chatroom component. Om het mezelf overzichtelijker te maken heb ik bepaald wat belangrijke functies zouden zijn. Dit heb ik opgeschreven als gebruikersbelangen. Ik heb deze lijst vervolgens vertaalt naar gebruikerseisen. Deze eisen heb ik geordend met de MoSCoW-methode, zodat duidelijk werd wat noodzakelijk was voor een werkende en bruikbare privéchat.

| Gebruikersbelangen | Producteisen |
|--------------|------------|
|<img width="346" height="129" alt="gebruikersbelangen" src="https://github.com/user-attachments/assets/503adaef-c714-4fba-a938-264175cb98fc" />|<img width="499" height="276" alt="producteisen" src="https://github.com/user-attachments/assets/205169c2-2772-4539-baf3-5032347fd9d9" />|

Voor het ontwikkelen van de chat component heb ik een aantal tools geanalyseerd. Deze heb ik gekozen op basis van de gebruikerseisen. De chatfunctie moest gebruikers in staat stellen om privé met elkaar te communiceren, waarbij berichten direct zichtbaar zijn, gesprekken alleen toegankelijk zijn voor de juiste personen en gegevens blijvend opgeslagen worden. Er is gekozen voor een combinatie van Express Session, Socket.IO en MongoDB.

**Technische analyse**
* Git/GitHub voor samenwerking
* Express session voor ingelogde gebruiker onthouden
* Socket.IO voor realtime berichten
* MongoDB voor gebruikers en berichten opslaan
* Multer voor bestandsuploads
* EJS/CSS voor interface en navigatie

### list.js
List js is voor frontend functies waarmee de gebruiker makkelijk kan zoeken, filteren en sorteren.

****oefeningen****
Heel fijne oefeningen aangezien m'n js erg verroest is.
Snapte echter niet zo goed wat er van me gevraagd werd. 
Bij oefening 3 miste er type="search" in de input. Op die manier leerde ik hoe belangrijk die is.


### Socket.io
Voor de realtime communicatie is gekozen voor Socket.IO. Een traditionele request-response aanpak via Express is voor een chattoepassing minder geschikt, omdat nieuwe berichten dan pas zichtbaar worden na een handmatige refresh of herhaald opvragen van de server. De gebruikersbelangen eisen dat de chat realtime moet functioneren. Socket.IO ondersteunt een blijvende verbinding tussen client en server, waardoor berichten onmiddellijk kunnen worden verstuurd en ontvangen. Daarnaast biedt Socket.IO ondersteuning voor events en rooms, waardoor communicatie gericht kan plaatsvinden binnen één specifiek gesprek.

Binnen de chatfunctie is daarom gekozen voor het gebruik van rooms op basis van een conversationId. Deze keuze zorgt ervoor dat twee gebruikers in één afgeschermde gespreksomgeving communiceren. Dit is een bewust ontwerpbesluit, omdat privéberichten niet zichtbaar mogen zijn voor andere gebruikers van het systeem. Het gebruik van rooms is daarmee niet alleen technisch efficiënt, maar draagt ook bij aan privacy, overzicht en een correcte afhandeling van berichtenverkeer.

Keuze redenering:
Alternatieven voor Socket.IO zijn onder andere gewone WebSockets en polling. Polling houdt in dat de browser steeds opnieuw bij de server controleert of er nieuwe berichten zijn. Dat is minder efficiënt en minder prettig voor de gebruiker, omdat het minder direct aanvoelt en onnodige requests veroorzaakt. Gewone WebSockets liggen technisch dichter bij Socket.IO, maar Socket.IO biedt extra functionaliteiten die voor deze applicatie handig zijn, zoals events, rooms en automatische afhandeling van verbindingen en herverbindingen. Daardoor is Socket.IO niet alleen geschikt voor realtime communicatie, maar ook praktisch in gebruik tijdens ontwikkeling en testen.
Van Sonja heb ik een link gekregen waar ik vrij weinig hulp bij nodig had. (https://medium.com/@basukori8463/build-a-real-time-chat-app-from-scratch-with-node-js-and-socket-io-9714b7076372)
Maar ik vond dat best saai en aangezien ik voor mijn component vooral Socket.io nodig heb ben ik gaan zoeken naar wat Socket nou echt kan en wat ik zelf moet doen. Hoe ik Socket gebruik. Door Socket beter te begrijpen voordat ik het diepe in ging begreep ik de logica beter en kon ik ook beter errors handlen. Alles werd ook gelijk een stuk minder heftig.

Socket pusht messages naar de connected client. Je hebt nodejs nodig en werkt met de socket.io in node_modules. Deze connectie begin je zo:
<img width="200" height="44" alt="image" src="https://github.com/user-attachments/assets/61ce7d1e-ffb5-40b0-8145-0251ffb7968e" />

Filmpje gekeken: https://www.youtube.com/watch?v=5u7X4F2H3NU

**Wat ik heb geleerd van deze video:** Het zijn niet alleen chat berichten die je kan versturen via socket.io, maar ook prices updates in stock markets die je live ziet verhogen en verlagen, of wanneer je samen tekent en je ziet elkaars tekening live.

Filmpje gekeken: https://www.youtube.com/watch?v=ZKEqqIO7n-k

**Wat ik heb geleerd van deze video:** Wat socket.io doet: Maakt een blijvende connectie tussen de client en server. Fetch > server > client, and repeat is niet meer nodig.
Web socket hoeft maar 1 keer een connection te maken.

<img width="338" height="410" alt="image" src="https://github.com/user-attachments/assets/6fd3ef07-a75e-4f85-94bc-84ee33fb539a" />



Opslag (MongoDB)
Voor de opslag van chatgegevens en gebruikersinformatie is gekozen voor MongoDB. Binnen de applicatie was blijvende opslag noodzakelijk voor onder andere berichten, gebruikersgegevens en likes. Sessies alleen waren hiervoor onvoldoende, omdat deze tijdelijk zijn en niet bedoeld zijn voor structurele gegevensopslag. MongoDB biedt de mogelijkheid om deze gegevens duurzaam op te slaan en later opnieuw op te halen.

Security
Binnen het ontwerp is daarnaast rekening gehouden met veiligheid en onderhoudbaarheid. Omdat een chatfunctie direct invoer van gebruikers verwerkt, is het noodzakelijk om input te valideren en op te schonen. 
 De documentatie van nodejs zelf werd een aantal “best practices” voor security gedeeld. 
Een daarvan was Helmet. Ik heb geleerd over de verschillende “headers” ofwel regels, en hoe je tijdelijk bepaalde header uit kan zetten. Dit was belangrijk om te doen zodat ik nog wel makkelijk kon testen zonder dat het problemen oplevert. 

Maar Helmet voorkomt niet alles zelfstandig. Vooral de header CSP kan veel helpen tegen XSS, maar inputvalidatie en sanitizing blijven ook nodig. Hiervoor hebben we XSS-sanitizing middleware erbij geinstalleerd, waarbij kwaadaardige code via invoervelden of URL’s in de applicatie terecht kan komen. 

Voor gevoelige routes zoals login en wachtwoordherstel is rate limiting belangrijk om brute-force aanvallen en misbruik te beperken. Deze maatregel is zeker relevant  voor de beveiliging van de applicatie,  maar voor ons project is het overbodig om te implementeren.



Week 5,
ik heb geleerd wat een session precies is.
Na inloggen wordt de gebruiker opgeslagen in req.session.user, zodat de server weet wie dit is bij volgende requests.

Ik heb geleerd hoe Express en Socket.IO aan elkaar gekoppeld worden via session middleware en io.engine.use(sessionMiddleware).

Ik heb uitgezocht hoe messaging logica werkt: client stuurt event naar server, server ontvangt dat event, server stuurt het door naar de room van de ander, ontvanger luistert op dat event en toont het bericht.

Ik heb de verschillen onderzocht tussen socket.emit(...), io.emit(...), en io.to(room).emit(...).

In week 6 heb ik uitgezocht waarom berichten niet zichtbaar waren voor de afzender. Daarbij leerde ik het verschil tussen socket.broadcast.emit() en socket.to(roomName).emit(). 
Ik heb onderzocht waarom await alleen werkt binnen een async functie.

Ik heb geleerd waarom MongoDB zoekt op new ObjectId(...) en niet op een gewone string.

In week 7 heb ik eerst de logica van matchen en liken uitgezocht voordat ik verder ging met de chatroom. Ik heb aan Laura gevraagd hoe matchen werkt en dit ook stap voor stap laten uitleggen.

Ik heb uitgezocht dat req.session.gezien de bekeken of gelikete gebruikers opslaat, zodat dezelfde match niet opnieuw verschijnt.

Ik heb onderzocht dat bij het wissen van de sessie de gezien-lijst leeg raakt, maar de likes in de database blijven staan. Daardoor begreep ik beter wat tijdelijk is en wat permanent wordt opgeslagen.

Ik heb uitgezocht waarom profielen niet meer zichtbaar waren op de matchen-pagina nadat alle posts uit de database waren verwijderd.

Ik ontdekte dat de route eerst een post ophaalde en pas daarna een user koppelde. Daardoor werd geen gebruiker getoond als er geen post bestond.

Ik heb onderzocht waarom interests fouten gaf in EJS. Daarbij ontdekte ik dat interests soms als string en soms als array was opgeslagen.

Ik heb geleerd hoe een array er in MongoDB Atlas uitziet en waarom oude en nieuwe data verschillend waren.

Ik heb onderzocht hoe uploads werken, namelijk dat de bestandsnaam uit de database komt, maar dat het pad naar /uploads/ lokaal opgebouwd moet worden.

Ik heb gekeken naar herhaalde code, zoals new ObjectId(req.session.user._id), en onderzocht of dit met helpers of variabelen netter opgelost kon worden.


### Express
Een webframework voor routing en middleware.
Routing is 
Middleware is

Alternatieven: 
* Fastify:
* Koa
* NestJS
* Hapi

### Express session
Voor het herkennen van ingelogde gebruikers is gekozen voor Session. De chatfunctie kan alleen correct functioneren wanneer de server weet welke gebruiker actief is. Door gebruikersgegevens op te slaan in req.session.user blijft deze informatie beschikbaar voor volgende requests. 

Ik dacht dat dit hetzelfde was als express. Blijkbaar is sessions een package voor express enkel als je sessies wilt maken.

Keuze redenering:
Alternatieven voor express-session zijn onder andere cookie-session en token-based authenticatie met JWT. cookie-session bewaart sessiegegevens aan de clientzijde in een cookie, terwijl express-session alleen een sessie-id in de cookie opslaat en de sessiedata server-side bewaart. JWT werkt weer anders, omdat daarbij geen server-side sessie nodig is maar een ondertekend token wordt gebruikt om de gebruiker te herkennen. 

Daar kan je bijvoorbeeld connect-mongo of jwp gebruiken. Ik heb gekozen voor connect-mongo omdat jwp express zou vervangen en mongo speciaal voor mongodb is ontwikkelt. Daarnaast werkt de applicatie met server-side rendering, loginstatus, toegangscontrole en koppeling met Socket.IO. 

### Connect-mongo
Een npm package en store die express sessies koppelt met mongodb. Daardoor als je door de site klikt blijft de sessie bestaan. Blijkbaar gebruikt express uit zichzelf MemoryStore, het nadeel is dan als je de site ververst, herstart je de server. Dat betekent dat het geheugen ook wordt schoon gemaakt. Met connect hoef je niet steeds uit de server de sessie op te halen. 

Ik vroeg me af of dit vooral voor lokaal testen handig is of dat er live ook voordelen zijn. Toch is het wel belangrijker dan ik dacht, er wordt zelfs in de documentatie van MemoryStore gewaarschuwt dat die niet bedoeld is voor productie, omdat geheugen regelmatig lekt.
Technisch gezien is connect-mongo bij dit project niet nodig maar omdat we willen leren hoe we het goed doen is het belangrijk om een goede vervanger voor MemoryStore te gebruiken.

### JWT - jsonwebtoken
Een alternatief voor session-based authenticatie, MemoryStore en connect-mongo. Je werkt dan met tokens in plaats van geheugen of sessions. 

### Multer
Multer is a node.js middleware. Handles multipart/form-data. Dit maakt het mogelijk voor een gebruiker een bestand te uploaden die in de backend terecht komt. Bijvoorbeeld een profielfoto.

### ESLint
Controleert code op syntaxfouten, ongebruikte variabelen en stijlregels.

### Security

Binnen het ontwerp is rekening gehouden met veiligheid en onderhoudbaarheid. Omdat een chatfunctie direct invoer van gebruikers verwerkt, is het noodzakelijk om input te valideren en op te schonen. 
 De documentatie van nodejs zelf werd een aantal “best practices” voor security gedeeld. 
Een daarvan was Helmet. Ik heb geleerd over de verschillende “headers” ofwel regels, en hoe je tijdelijk bepaalde header uit kan zetten. Dit was belangrijk om te doen zodat ik nog wel makkelijk kon testen zonder dat het problemen oplevert. 

Maar Helmet voorkomt niet alles zelfstandig. Vooral de header CSP kan veel helpen tegen XSS, maar inputvalidatie en sanitizing blijven ook nodig. Hiervoor hebben we XSS-sanitizing middleware erbij geinstalleerd, waarbij kwaadaardige code via invoervelden of URL’s in de applicatie terecht kan komen. 

Voor gevoelige routes zoals login en wachtwoordherstel is rate limiting belangrijk om brute-force aanvallen en misbruik te beperken. Deze maatregel is zeker relevant  voor de beveiliging van de applicatie,  maar voor ons project is het overbodig om te implementeren.


Source: https://nodejs.org/en/learn/getting-started/security-best-practices
* hoe je server verzoeken verwerkt
* hoe je sessies en cookies instelt
* hoe je omgaat met uploads en input
* hoe je dependencies beheert
* hoe je DoS en misbruik voorkomt

npm install = aanpassen
npm ci = exact reproduceren

**Helmet**
https://helmetjs.github.io/
Helmet is a Node.js middleware package for Express/Fastify apps that automatically secures HTTP response headers.
"This will set 13 HTTP response headers in your app." Er staat geen uitleg over wat die headers precies zijn, want het wordt gelijk opgevolgd met hoe je bepaalde headers uit kan zetten.
**De CSP header** bepaalt wat de pagina mag laden en uitvoeren. Ik heb besloten om CSP op false te zetten omdat we nog in de testfase zitten. Het staat namelijk niet inline styling en scripten toe, en vind ons gebruik van localhost ook geen goed idee. Ik heb geleerd dat je dit ook met een directive kan regelen specifiek voor localhost, maar ik vind het toch te link om aan te laten voor nu liever veilig.
**HSTS, strictTransportSecurity header** gebruikt HTTPS, transportregel. Een hele belangrijke header, maar bij de develop fase kan het problemen opleveren omdat localhost geen volledige HTTPS-configuratie gebruikt. voor nu uitgezet.

<img width="309" height="99" alt="image" src="https://github.com/user-attachments/assets/006486cc-8ece-46fd-8a75-7b08bffcc9b1" />

Een belangrijke extra beveiligingsmaatregel is rate limiting.
Daarmee wordt het aantal verzoeken naar gevoelige routes,
zoals login en wachtwoordherstel, per gebruiker of IP-adres
beperkt. Dit helpt brute-force aanvallen en misbruik van
formulieren te voorkomen.

**XSS**
Roos had al een mooie sanitizing middleware maar er werd alleen gekeken op strings. ik heb met behulp van chatgpt hem laten nagaan welke value wordt gebruikt. Want voorheen werkte het niet bij bv. multi-select velden.
### Setup

Laura en ik hadden beiden een repo aangemaakt en anderen uitgenodigd. Ik heb vervolgens even de setup geregeld en een .gitignore file met node_modules en .env. Ik heb geleerd dat wat genegeerd word niet overgenomen word op GitHub. Wanneer je branched moet je zelf npm install en een .env file aanmaken.
Ook is het niet handig om in main te werken omdat

### Git(hub) oefeningen

Pull request: Samenwerking area waar een branch wordt reviewt voordat het gemerged kan worden met een andere branch. 
Voor work in progress werk kan je een "draft pull request" maken.
Bij compare selecteer je de branch die je zou willen mergen met de base branch. Je kan hier een titel en descriptie geven en een pull request aanmaken.
Bij de pull request pagina kan je reviewen en goedkeuren of aanpassingen aanvragen.

Resolve merge conflicts: Ontstaat wanneer er veranderingen zijn gemaakt in hetzelfde stukje van een file in verschillende branches. Resolved conflicten mergen niet automatisch, maar slaat de oplossing op als "reverse merge" commit.

You typically have 3 options for managing a conflict:

1. Accept the version from the base branch.
2. Accept the version from the compare branch.
3. Manually combined the changes from both branches.

Ik was een beetje onzeker over hoe je professioneel reviews moet aanpakken op github, ik heb hiervoor chat gevraagd om wat ideeën.
**Review ideas** (Chatgpt)
* Identify potential issues, risks, and limitations.
* Suggest changes and improvements.
* Share awareness of upcoming changes that the pull request doesn't account for.
* Ask questions to verify shared understanding.
* Highlight what the author did well and what they should keep doing.
* Prioritize the most important feedback.
* Be concise and provide meaningful detail.
* Treat the pull request author with kindness and empathy.

<img width="200" height="200" src="https://camo.githubusercontent.com/2b9b8e734b5e4a6f03b7022012287624fb9719755be0137b1ea0dced50a3b1d2/68747470733a2f2f6f63746f6465782e6769746875622e636f6d2f696d616765732f77656c636f6d65746f6361742e706e67"/>

## 2. Conceptualiseren & Verbeelden
We zijn begonnen met drie concepten: Reisgenootje, Game genootje en Gym buddy. De keuze voor Reisgenootje was gebaseerd op gedeelde interesse binnen het team, de herkenbaarheid van het probleem voor de doelgroep en de uniekheid van het concept. Er bestaat namelijk niet veel aanbod voor het koppelen van mensen die op reis willen maar niemand hebben om mee te gaan.

We hebben de methode job stories gebruikt om ons te verplaatsen in de doelgroep. Ik vond het belangrijk om hiervan een programma van eisen te maken omdat we een beetje overdonderd waren met hoeveel functies er mogelijk zijn. We hebben de keuze verder uitgedund door de MoSCoW methode toe te passen. Hieruit kwamen de belangrijkste eisen zodat we de componenten gemakkelijker konden verdelen.

Er is ook bewust gekozen voor een mobiele app omdat het ontwerp bedoeld is voor gebruik onderweg.  Uit de job stories kwam naar voren dat chatten een groot onderdeel moet zijn van het ontwerp, het snel kunnen reageren op andere gebruikers past beter bij een mobiele omgeving. 

We hebben echter geen tijd genomen om deze keuzes te valideren, hier zou ik volgende keer wel rekening mee willen houden.

Op basis van advies van de leraren hebben we ieder maar 1 component gekozen. 

| Job Stories | PvE |
|--------------|------------|
|<img width="251" height="195" alt="Group 6" src="https://github.com/user-attachments/assets/707d9be0-f75e-4437-815f-9540d2870c2a" />|<img width="264" height="195" alt="Group 7" src="https://github.com/user-attachments/assets/8635877a-8c32-47cd-a2df-f4d79741e028" />


## 3. Prototypen & Uitwerken

In deze fase heb ik het concept verder uitgewerkt tot een werkend prototype, waarin content, beeld en code samenkomen tot één geheel. Mijn bijdrage lag vooral bij de technische en visuele uitwerking van de chatfunctie.  Bij het ontwikkelen van deze functionaliteit heb ik rekening gehouden met teamafspraken over samenwerken in GitHub, werken met branches en het overzichtelijk houden van de code. Nieuwe functionaliteiten werden eerst apart ontwikkeld en getest voordat ze in de gezamenlijke codebase werden samengevoegd. Ook heb ik stapsgewijs getest, eerst op basisniveau en daarna in realistische gebruikssituaties, bijvoorbeeld door te controleren of berichten echt alleen in het juiste gesprek terechtkwamen. Deze werkwijze hielp om fouten sneller te vinden en gerichter te verbeteren. Door middel van ESLint kon ik sneller fouten, onduidelijkheden en inconsistente code signaleren en teamafspraken makkelijk nakijken of deze wel werden nageleefd.


**Week 2**
<img width="373" height="224" alt="Schermafbeelding 2026-02-09 134606" src="https://github.com/user-attachments/assets/17368f98-c2d0-46a9-b430-aa9ef0b3faab" />

**Week 3**

**Code setup**
De main op github gezet met express sessies, login, registreer en foutafhandeling routes. Een simpele tutorial hoe je een branch moet maken van de repo en hoe het team het moet opstarten. Deze kan je terugvinden in de readMe. 
- De huisstijl naar CSS vertaalt, hiervoor heb ik custom variables gebruikt. 
- Een streepje gemaakt voor onder de headings zoals in het ontwerp, ik heb hiervoor een vriend om hulp gevraagd. Die leerde mij dat ik in after moest werken
- De navigatie, ofwel het menu, geïmplementeerd. 

<img width="210" height="191" alt="image" src="https://github.com/user-attachments/assets/badc469a-020f-4f6e-8878-8ab505430f96" />
<img width="168" height="200" alt="Schermafbeelding 2026-04-01 221757" src="https://github.com/user-attachments/assets/f1563fbc-40bf-4d0d-9944-68b689fa32da" />

**Socket setup**
Hiervoor heb ik onderzocht hoe sessies binnen realtime communicatie beschikbaar gemaakt kunnen worden. Deze koppeling was belangrijk, omdat de chatfunctie niet alleen live moest werken, maar ook moest weten welke gebruiker actief was. Hiermee heb ik backendlogica en gebruikersfunctionaliteit direct met elkaar verbonden.

Ik heb onderzocht hoe socket.join() werkt en hoe gebruikers in een eigen room geplaatst kunnen worden. Daarnaast heb ik aparte rooms gebruikt voor privégesprekken tussen twee gebruikers. Daardoor kwamen berichten alleen terecht bij de juiste personen. 

*Chat overzicht*
In het chat overzicht worden alleen wederzijdse matches opgehaald en weergegeven. Ook is er onderscheid gemaakt tussen nieuwe matches en al bestaande gesprekken. Daarvoor heb ik logica toegepast waarbij contacten zonder berichten apart worden getoond als nieuwe match, terwijl gesprekken met bestaande conversatiegeschiedenis in een aparte lijst met recente gesprekken verschijnen. Ook heb ik de logica toegevoegd waar je alleen de recentste chatbericht ziet.

Om de logica te schrijven om alleen gematchte users te tonen moest ik weten hoe Likes werkten. Hiervoor heb ik Stiene en Laura ingelicht en gevraagd om uitleg over hun componenten. 

**Privé chatroom** 
D.m.v. een tutorial had ik al een mooie setup staan maar dit kon lang nog niet alles wat in mijn producteisen lijst staat. Zoals private rooms per gebruiker om prive notificaties naar te sturen, private room per match met dynamische url, conversatie geschiedenis, foutafhandeling, enzovoort.

Hiervoor heb ik onderzocht wat het verschil is tussen socket.emit, io.emit en io.to(room).emit. Met deze code heb ik ervoor gezorgd dat een bericht alleen zichtbaar wordt binnen het juiste gesprek.   Ik heb onderzocht hoe socket.join() werkt en hoe gebruikers in een eigen room geplaatst kunnen worden.Daardoor kwamen berichten alleen terecht bij de juiste personen. 

Foutafhandeling ingebouwd voor situaties waarin een gebruiker of chatpartner niet bestaat, of wanneer er geen geldige match is.

Rechts is te zien hoe ik berichten heb opgeslagen in de database. Voor deze stap heb ik onderzocht hoe async en await correct worden toegepast en wanneer ObjectId nodig is in MongoDB-queries. 
|Opslag van berichten|
|---------|
|<img width="129" height="91" alt="Schermafbeelding 2026-04-06 213735" src="https://github.com/user-attachments/assets/b37ff9db-185b-461c-b750-ede77bcf4b5a" />|


**Week 4**

Inmiddels had de rest van de groep al een mooi ontwerp gemaakt, terwijl zij dit verder uitbreidden heb ik:
* De huisstijl naar CSS vertaalt, hiervoor heb ik custom variables gebruikt. 
* Een streepje gemaakt voor onder de headings zoals in het ontwerp, ik heb hiervoor een vriend om hulp gevraagd. Die leerde mij dat ik in after moest werken
* Het menu onderaan geïmplementeerd. 

Ik had er moeite mee om binnenin de bottom nav knoppen de tekst en svg's goed te krijgen, met behulp van order -1 in flex lukte wat ik wilde.

Beetje geleerd hoe git werkt samen.

Chatroom setup
Voordat ik verder ga werken wil ik de branch up to date hebben. Ik moet dan chatroom als base instellen bij pull request. Ik kreeg toen de alert `Can’t automatically merge.` Dit betekent dat er conflicts zijn die ik handmatig moet afhandelen.
Github zegt blijkbaar altijd dat je merged naar de main, ookal kies je ervoor om het te mergen naar chatroom, ondanks chatroom je base is. Dat is verwarrend.
<img width="996" height="152" alt="Schermafbeelding 2026-03-04 171642" src="https://github.com/user-attachments/assets/fefdbcbe-43b3-4f0e-a558-6cedb159ab9f" />


**Week 5**

**Geleerd:**
- frontend noem je ook wel client-side code.
- Geleerd over wat session precies is. Na inloggen wordt deze gebruiken opgeslagen in de req.session.user waardoor de server weet wie dit is bij volgende requests.
- Door middel van session middleware en io.engine.use(sessionMiddleware) koppel je express aan socket.io waardoor een socket verbinding ontstaat bij de sessies.
- socket.join(user._id.toString()) zet een ingelogde gebruiker in zijn eigen room
- client stuurt een event naar de server > server ontvangt dat event > server stuurt het door naar de room van de andere gebruiker > de client van de ontvanger luistert op dat event en toont het bericht

Ik leerde het verschil tussen socket.emit, io.emit en
io.to(room).emit en begreep daardoor beter wanneer je een bericht
naar één socket, naar alle gebruikers of naar een specifieke room
stuurt. Ook heb ik onderzocht waarom berichten eerst niet goed
zichtbaar waren voor de afzender en waarom broadcasten naar
iedereen onbedoeld gebeurde.

socket.emit(...) = naar 1 socket
io.emit(...) = naar iedereen
io.to(room).emit(...) = naar een specifieke room


**Week 6**

## Fout 1: Berichten sturen niet
Volgens chat als ik een bericht stuur naar een andere user wordt het prive bericht alleen naar de ontvanger verstuurt. Door een bool te maken kan ik nakijken of een bericht van die persoon zelf is zodat ik die nog zie.
socket.broadcast.emit() stuurt naar iedereen verbonden met socket.
socket.to(roomName).emit() stuurt naar een specifieke room.

## Fout 2: Broadcast naar iedereen
## Berichten opslaan in database
async en await samen gebruiken. Als de functie geen async heeft kan await niet gebruikt worden. Dit moet gebeuren onder het error handlen.



Niet { _id: "69b7f3987d98307299cc148b" }, maar { _id: new ObjectId("69b7f3987d98307299cc148b") }. Omdat het zonder "new ObjectId" een string is.

## Server side fout verhelpen

- Duplicate log out
- Some variables were declared twice (postUser), resultaat van een foute merge.
- app.get('/post/:id' was broken, now repaired
- new ObjectId overbodig in post/:id ( verbeterd: const postUser = await users.findOne({ _id: post.userId }) van : const postUser = await users.findOne({ _id: new ObjectId(post.userId) }))
- middleware socket was kapoet


De variabele sessionMiddleware is er op de foute niet wat fouten veroorzaakte omdat bij mij nieuwe code deze nodig is om opnieuw te gebruiken wanneer socket middleware wordt gegeven.

|Fouten|Oplossing|
|-----|-----|
|<img width="381" height="194" alt="image" src="https://github.com/user-attachments/assets/d1393266-fd6a-40eb-b2e2-158c2d1d5731" />|<img width="361" height="331" alt="image" src="https://github.com/user-attachments/assets/2876e4f5-6af6-4c5b-adfc-ec4a69f7855e" />

**Week 7**

Ik was vergeten te vertellen aan m'n team dat ik de server heb gemaakt. Door die foute communicatie gingen er dingen mis. Ik had ze moeten vertellen dat ze bij alles incoming moeten kiezen. Maar ook hadden ze eerst reviews aan moeten vragen. We hebben besproken dat we voortaan deze richtlijnen bijhouden:

- Niet een merge request aanmaken als er een fout in je code zit
- Niet comitten zonder review
- Dat er geen puntkomma's gebruikt worden
- Goede formatting 
- Geen dubbele posts en gets
- Juiste closing

Fout:
We wilden graag een schone lij en verwijderde een aantal users en posts, maar nadat alle posts verwijderd waren uit de database, werden profielen niet meer getoond op de matchen-pagina. 

De oorzaak was dat logica zo was geschreven dat de route posts ophaald. De route haalde eerst een post op en koppelde daar pas daarna een user aan. Als er geen post bestond, werd er dus ook geen gebruiker meer getoond.
Daardoor werkte de matchen-pagina niet meer zoals bedoeld, want een gebruiker zou ook zichtbaar moeten kunnen zijn zonder zelf een post te hebben geplaatst.

De nieuwe route zoekt nu eerst een gebruiker in plaats van een post. Daarna wordt alleen nog optioneel gekeken of die gebruiker ook een post heeft.

**Fout2:** Verder liep ik tegen fouten in EJS aan.
Bij matchen.ejs gaf interests problemen, omdat interests niet altijd hetzelfde datatype had.
Soms was het een string en soms een array.
Ik heb geleerd dat ik daar veilig mee moet omgaan, bijvoorbeeld door eerst te controleren met Array.isArray()
en anders een string te splitten. Interests werden eerst opgeslagen als strings, waardoor er nog oude users bestonden in de collectie met strings en nieuwe met arrays. Waardoor ik een if else statement moest maken om te checken of het een array of string is. Ik wist eerlijk gezegd niet hoe een array er uit ziet in de atlas, leuk om nu te weten.
<img width="298" height="214" alt="image" src="https://github.com/user-attachments/assets/4877ec1d-3fd8-444f-90ab-74690c74d89c" />


Ik heb daarna de likes-route aangepast,
zodat bij een like de matchedUserId
wordt opgeslagen in de likes-array van de user, niet meer een string.

Fout 3:
<img width="1166" height="124" alt="image" src="https://github.com/user-attachments/assets/ef3a5e0d-8e1c-4acc-aa14-870935345c4a" />
Laura had vanochtend connect-mango toegevoegd en vervolgens in main gemerged. Alleen dat vond de code niet zo leuk omdat er een unieke key werd verwacht met de naam user_id_1. Omdat deze nooit wordt opgehaald/niet bestaat werd deze altijd null. Wanneer er nog een sessie wordt opgeslagen als null, dan komt er een fout. 

<img width="1820" height="526" alt="image" src="https://github.com/user-attachments/assets/76f14098-e001-434c-a3f4-045e76f892e2" />

**Geleerd**
* Over Stiene's code geleerd dat de bekeken gebruiker wordt toegevoegd aan req.session.gezien, zodat dezelfde match niet opnieuw verschijnt.
* Ook heb ik in profile.ejs en matchen.ejs geleerd om beter op de HTML-structuur te letten. Er stond een extra afsluitende section-tag waardoor de opbouw niet helemaal klopte.
* Daarnaast heb ik geleerd dat paden naar css, javascript en afbeeldingen beter met een slash ervoor kunnen beginnen, zodat ze op alle routes goed laden.

Merge request met Roos nagekeken.

### Het dynamisch maken van matches naar chatroom
**Logica van chatroom en bestaande matches:**
1. Het moment dat user A  user B een like heeft gegeven, wordt die opgeslagen in de database onder die user.
2. Zodra user B ook user A heeft geliked, dan ontstaat er een match.
3. De chatroom pagina haalt alle matches op. Deze komen dan bovenaan de pagina te staan.
4. Wanneer er al een bericht is gestuurd dan worden deze chats bij recente gesprekken gezet.

Om nu verder te gaan moet ik weten hoe matchen en liken werkt. Ik heb gevraagd of iemand al de logica van matchen had gemaakt. Stiene heeft mij uitgelegd hoe dit werkt en chat heeft mij het ook stap voor stap uitgelegd.
<img width="656" height="384" alt="image" src="https://github.com/user-attachments/assets/57fc3caa-71ef-4cb2-864d-60f3aa3bd983" />

1. Het begint met het nakijken of de array gezien leeg is, waar user ids die geliked of geskipt zijn worden opgeslagen.
2. De id van de user wordt in een variabele gezet zodat die niet diens eigen profiel zal tegenkomen.
3. Dan zoekt een query naar de eerst volgende geschikte gebruiker om te laten zien met findOne.
4. Als een gebruiker gevonden is wordt er gekeken of er een post bestaat en opgehaald.
5. Als de actie een like is wordt de id van de user B in de likes array opgeslagen.
6. Dan wordt er nagekeken of user B user A ook heeft staan in de likes array.
7. Als dit zo is opent de chatroom pagina.


Wat ik hieruit ophaal is dat als de sessie wordt gewist, dat de geziende lijst leeg wordt, maar in de database staan de likes nog. Dit is bewust gedaan, namelijk fijn bij het testen.


### Nakijken van code
**Notes:**
- "new ObjectId(req.session.user._id)" wordt 6 keer gebruikt, kan dit in een globale variabele?
-  if (!req.session.user) return res.redirect('/login') in 1 functie

Met Roos door de code gegaan
 **Welkom page:** motiverende tekst, bottom-nav uithalen
- **Post maken:** Je kan een reis in het verleden maken die eindigd in het verdere verleden. Je kan alles leeg laten in de form, belangrijke input types wel moeten, niet met 0 personen een post kunnen maken.
- **Filter:** Doet het goed, Annabel gaat nog de gender filter toevoegen
- **Profiel:** Foto's uit de database doen het, logout optie mooier, logout route naar welkom ipv login
- **Chatroom:** Naam routes veranderen naar chat. Goede profielfoto's toevoegen, niet alle gebruikers zien alleen waarmee je een gesprek hebt, en laatste bericht tonen, bij nieuwe match de nieuwe matches zien 
- **Chat-channel:** Naam veranderen naar "chatroom", terug knop, styling, 
- **Matchen:** Wanneer er een match is dan een popup geven dat er een match is! en dat je nu kan chatten.
- **Login**: Terug knop gaat naar welkom (bestaat niet meer), bottom-nav weghalen
- **Register**: Terug knop gaat naar welkom (bestaat niet meer), bottom-nav weghalen, herhaal wachtwoord error voor niet hetzelfde wachtwoord, wachtwoord voorwaarden inzetten, bij tweede stap gaat die terug naar welkom i.p.v. vorige stap

Waar we naar hebben gekeken:
- CSS samenvoegen die in overal gebruikt word in de style.css zetten (hoeven toch niet alle CSS in 1 bestand te hebben)
- Hebben alle JS bestanden in 1 mapje gezet i.p.v. de 3 mapjes die bestonden
- Pijltje terug naar de vorige stap in register
- Nav-bar moet active states hebben
- Header gemaakt zodat overal de h1 en eventuele knoppen het zelfde eruit zien
- Standaard gap gebruiken in de main css!!
- Voortaan in afspraken zetten of we alles in een css bestand zetten of per pagina -> wordt nu per pagina
- Zijn erachter gekomen dat reisoproep css in de style.css moet omdat het op meerdere pagina's wordt gebruikt
- Duidelijkere errors maken

Wat al gedaan is: 
- bottom-nav weg bij login, register etc.

Samen een standup gedaan, geschreven in de main wiki wat we allemaal moeten doen en gedaan hebben.

Even met Annabel het gehad over haar component en dat ze zich zorgen maakt om haar code. Maar ze doet het allemaal goed! Filter op de discovery page is helemaal perfect, op matchen lukte het niet zo goed. Maar had haar vertelt dat het gaat om wat je leert en niet wat je af maakt! <3

### Update van packages
<img width="619" height="637" alt="image" src="https://github.com/user-attachments/assets/0366b82e-2b61-4d68-ac24-e80f5a14bcc5" />

Styling
terug knop toegevoegd aan de chat-channel. Em en custom vars gemaakt. Ik had wat geprobeerd om de input container onderaan te krijgen, om een of andere manier moest dat recht boven de navigatie menu komen zonder dat er gescrolt moet worden en dat het onder de navigatie verdwijnt. Simpelweg heights geven en position absolute geven hielp niet. Chatgpt vertelde me vervolgens dat


*Week 8*

Checklist:
* [  ] Beveiligde routes maken > url niet id laten zien
* [  ] Variabelen en functie namen nagaan
* [  ] Alles nederlands, File names mogen engels
* [  ] Bestandsstructuur bekijken
* [  ] Zijn de teamafspraken gevolgd?
* [  ] Iconen, lettergroottes en spacing consistent maken

Helper functions toegevoegd, zodat herhaalde code wordt verminderd
<img width="486" height="422" alt="image" src="https://github.com/user-attachments/assets/97114a14-9853-4bc0-8a82-81950c6163f6" />
<img width="862" height="271" alt="image" src="https://github.com/user-attachments/assets/e1f06ae3-e54f-48ec-a90f-63c99696ccd6" />

**Geleerd**
dat je nog zelf het pad naar uploads moet schrijven, het is niet direct een link naar de database. Ik weet soms even niet wat rechtstreeks uit de database komt en wat lokaal. Als ik de foto van een user wil moet het wel lokaal maar ga je wel via de database na welke foto opgehaald moet worden.
"/uploads/<%= otherUser.profileImg %>"

<img width="381" height="813" alt="image" src="https://github.com/user-attachments/assets/40d47f2a-8988-4b73-bf71-96e9d3ae9115" />

Nu gematchte users ophalen. Om dat te kunnen doen moet ik de logica begrijpen van de likes post van Stiene. 

In matchen.ejs wordt er gepost van een formulier naar likes. Waar er wordt opgeslagen wie er gezien is en wie er geliket is. 

In chatroom route ophalen wie de ingelogde user is en met wie deze user matches heeft d.m.v. nagaan of ze allebei elkaar een like hebben gegeven. 


**Geleerd**
* Dat als de key en value dezelfde naam hebben dat je het maar eenmalig hoeft te schrijven. Ik heb dit veranderd in de backend code.
<img width="830" height="368" alt="image" src="https://github.com/user-attachments/assets/ba629748-1b03-4d8d-a35e-a871598662d5" />
<img width="642" height="391" alt="image" src="https://github.com/user-attachments/assets/55579669-8f87-47b2-b4c5-0ccf86a9a6e8" />
Cookie dingen toegevoegd in de sessionMiddleware

* Een Express error handler hoort 4 parameters te hebben. We hadden een staan die er maar 3 heeft, daar heb ik next aan toegevoegd. Next wordt niet gebruikt, daarom moet er een underscore voor staan. Daardoor weet ESLint dat het niet gebruikt wordt.

Ik zag als laatste commit staan dat de mongoStore conflicten had en verwijderd was, maar bij het mergen stond de mongostore er nog in. Ik had de groep gevraagd wat daarmee aan de hand was en of het klopt dat het er weer in staat. Blijkbaar klopt dit en kwam ik er achter dat ik niet bovenaan moet kijken voor de meest recente commits maar onderaan.

Afgesproken om 2 april te gaan zitten over de presentatie en wat de voortgang is.
ik heb doorgegeven aan de groep dat uit m'n test komt dat discover en chat andersom mss beter uit pakt. Roos heeft dat vervolgens voor mij omgedraaid.


<img width="621" height="325" alt="image" src="https://github.com/user-attachments/assets/7b221f80-5276-4b09-9f2c-89f365733f05" />

chatgpt prompt: Zie je iets wat de code kan breken.
<img width="645" height="343" alt="image" src="https://github.com/user-attachments/assets/387f5252-9a53-4477-8973-901fc6f31cba" />


Achtergrond van verzonden berichten omgedraaid met de aangekomen berichten, omdat het input veld blauw is leek het verwarrend dat de berichten die niet van jou zijn blauw zijn. 

Door de code gegaan, alts toegevoegd, alles wat nog Nederlandstalig was vertaalt naar Engels. Er voor gezorgd dat alle afspraken zijn gevolgd en met ESLint extra nagekeken. Ook heb ik een checklist opgesteld in Notion waar het team kon afvinken wat ze al nagekeken hebben.

Vervolgens afgesproken dat zaterdag de laatste dag is dat we mogen werken aan de code zodat ik zondag alles na kon kijken en testen. https://www.notion.so/Reisgenootjes-checklist-33362685f1c380d9b2bdd1805408c67a?source=copy_link


## 4. Evalueren
Tijdens het ontwikkelen van de app hebben we elkaar voortdurend om hulp gevraagd en elkaar ondersteunt als er problemen ontstonden. Een belangrijke situatie deed zich halverwege het project voor, toen er veel fouten in het project zaten. Ik had aangegeven dat ik dit zou oplossen, maar ik heb daarna niet teruggekoppeld dat dit ook daadwerkelijk gelukt was. Daardoor bleef er onduidelijkheid binnen het team bestaan, ontstonden extra fouten en werd onnodig extra werk veroorzaakt. Naar aanleiding hiervan kreeg ik als feedback dat ik meer moest communiceren over mijn voortgang. Ik heb sindsdien waar ik aan werkte en wat al afgerond was gedeeld. Ook heb ik dat weekend een lijstje met nieuwe afspraken met de groep gedeeld om fouten in het vervolg preventief te voorkomen.

Om te beoordelen of het prototype voldeed aan de belangrijkste randvoorwaarden, heb ik een gebruikerstest uitgevoerd met Tareq, een 26-jarige Cyber Security student . Tijdens de test liet ik hem zelfstandig door de app navigeren en hardop vertellen wat hij dacht, zodat duidelijk werd waar verwarring of onduidelijkheid ontstond.
Uit de test bleek dat het prototype in de basis goed werkte. De gebruiker kan inloggen, door posts bladeren, matches bekijken en een chat openen. Ook werkte niet alles al optimaal. Zo gaf de tester aan dat de loginknop dichter bij de invoervelden moest staan, dat lange berichten in de chat beter zichtbaar moesten zijn en dat de groene berichten logischer rechts konden staan. Deze punten zijn vervolgens verbeterd.


Test met Tareq (26, cyber-security student)
* Login pagina: Tester zegt dat het logischer zou zijn als de login button hoger zit, in de duim regio/dichter bij de input velden.
* Ontdek pagina: "Are these destinations Are they ads?" Tester zegt dat hij wel graag zou willen zien wie de eigenaren zijn van de posts. Zoals "Gepost door:" en een profielfoto icoontje, zodat het wat persoonlijker wordt. Dit zorgt er ook voor dat mensen niet per se naar de pagina moeten om belangrijke info te zien. Merkt op dat er hier geen terug knop is.
"A user's own post should be shown differently, or not at all in the discover page."
"The filter on the Discover page is client side, not server side, this can give problems on the long run when there's multiple pages for example."
Misschien beetje ruimte onder search bar want bro klikt meerdere keren mis.
Type reis > age range is kinda weird

* Post: Omschrijving en De route staat in de post, maar er zijn geen input velden in de post form, hij is ook op zoek naar een optie om zijn post te verwijderen.
* chat-channel: "When a message is long, you should be able to see the whole message. And for the aesthetic, I would show the green messages on the right.
* navigation bar: "Chat should make more sense when swapped with Ontdek." De tekst is niet heel makkelijk leesbaar.
Matchen pagina: "Nice that the dislile like function is at the end so you encourage users to look through profiles."

### Belangrijkste bevindingen
- **Loginpagina**
  - De tester gaf aan dat de loginknop hoger op de pagina zou moeten staan, dichter bij de inputvelden en meer binnen de duimregio.

- **Ontdekpagina**
  - De tester gaf aan dat niet meteen duidelijk was wat hij precies zag en vroeg zich af of de bestemmingen advertenties waren.
  - Hij zou graag direct willen zien wie de eigenaar van een post is, bijvoorbeeld met **“Gepost door:”** en een kleine profielfoto, zodat de pagina persoonlijker aanvoelt en belangrijke informatie al zichtbaar is zonder eerst op een post te klikken.
  - De tester merkte op dat er geen terugknop aanwezig is.
  - Volgens de tester zouden eigen posts anders weergegeven moeten worden, of helemaal niet op de Ontdekpagina moeten verschijnen.
  - De tester merkte op dat de filter client-side werkt in plaats van server-side, wat volgens hem later problemen kan geven, bijvoorbeeld wanneer er met meerdere pagina’s gewerkt wordt.
  - Er zou iets meer ruimte onder de zoekbalk mogen komen, omdat hij daar meerdere keren mis klikte.
  - De combinatie van **type reis** en **age range** voelde volgens de tester niet logisch aan.

- **Postpagina / postformulier**
  - De tester zag in de post wel onderdelen zoals **Omschrijving** en **De route**, maar merkte op dat deze niet als inputvelden terugkomen in het postformulier.
  - Daarnaast gaf hij aan dat hij een optie mist om zijn eigen post te verwijderen.

- **Chat-channel**
  - De tester gaf aan dat lange geschreven berichten in de input veld volledig zichtbaar moeten zijn.
  - Voor de vormgeving zou het volgens hem logischer zijn als de groene berichten aan de rechterkant worden getoond.

- **Navigatiebalk**
  - De tester gaf aan dat de link naar **Chat** logischer aanvoelt als deze wordt gewisseld met **Ontdek**.
  - Ook merkte hij op dat de tekst in de navigatiebalk moeilijk leesbaar kan zijn voor sommigen.

- **Matchenpagina**
  - De tester vond het positief dat de dislike- en likefunctie pas aan het einde van een profiel komt, omdat dit gebruikers stimuleert om eerst het profiel te bekijken.


Roos wees me erop dat er een terug knop mist op de chat-channel en dat de benaming van chat-channel en chatroom anders moet omdat het logischer is als de chat-channel juist chatroom heet.

Ik vroeg Ivo om hulp, die gaf me de feedback dat het klinkt alsof ik moeite heb met de logica. Ik ga goed bestuderen wat er gebeurd.

# 5. Samen ontwerpen

Standup 16 maart:
| Annabel | Laura | Roos | Stiene | Nicha |To-do|
|---------|-------|------|--------|-------|-----|
|Filter op Discover page|Aan kunnen melden bij een andere user's reis|Dingetjes fixen|Match functie server side|Users dynamisch maken en gebruikers klikbaar maken in chatroom|

### Feedbacksessie 2 met Ivo 19/03/2026
* Wiki ziet er goed uit, ziet dat het bijgehouden wordt.
* Meer met screenshots werken om bewijslast te tonen.
* Meer onderbouwen. voorbeeld: "Ik heb dit gedaan. > ik heb drie tools formulieren vergeleken. Zo kwam ik eruit dat Multer de beste match was. Vervolgens heb ik deze tutorial gevolgd. etc."
* Onderzoek doen naar wat je doet, vertel over socket bv. Als je een filmpje hebt gekeken vertel dan erover. 
* Voor een hoger cijfer meer technische analyse

Ik heb nog niet veel onderzoek gedaan naar wat ik gebruik, ik nam aan van de leraren dat wat me werd geleerd dat ik daar genoeg aan had. In plaats daarvan werd ik bij de feedback sessie gemotiveerd om ook voor mezelf te denken en te oordelen of iets goed bij ons project werkt of niet. Ik wil hier extra aandacht aan geven volgende week.

### Feedback Ivo, 30 Maart
- Ivo vertelde dat code standaarden belangrijk waren
- Dat je met ESlint regels makkelijk dit kan nakijken
- Vertelde dat hij een regel op teams heeft gestuurd

Op antwoord op Ivo's advies dat de codestandaarden zo belangrijk zijn heb ik  regels toegevoegd aan ESLint die aansluiten op onze afspraken. Ook heb ik een checklist gemaakt en met de groep gedeeld zodat we meer overzicht hadden bij het afronden van het project.

### Feedback op mn wiki:
- Dat de reflectie stukjes belangrijk zijn
- Dat ontwerp niet bij mij moet staan
- Dat ontwerp vertalen naar code bij prototypen moet
- Keuzes moeten nog sterker onderbouwd worden

Ik ben te werk gegaan aan mijn keuzes en heb beter gekeken naar het onderscheid van Ontwerp en concept.

### Standup, 23 Maart 
**Punten:**
* Algemene styling naar style.css, denk aan main en side margins
* Dubbele styling ook naar style.css
* Alle javascript in 1 map
* Word er nog ergens pixels gebruikt?
* Werken alle componenten nog zoals voor de foute server merge?

Vorige week waren er op donderdag onwijs veel conflicten met het mergen van chatroom naar main. Het was heel onduidelijk waar code stukjes begonnen en eindigden en of ze wel op de juiste plek nog stonden.
Dit leerde mij hoe belangrijk het is om elkaar te vragen om reviews. Ik had samen met Roos hier naar gekeken en hebben ook oude codes er naast gezet om te vergelijken of we wel goed bezig waren. 

De ontstaande fouten die je hieronder op de screencap ziet bestaan vooral uit niet correct afgesloten routes-functies. Maar ook dubbele routes. Hier moet men mee op passen wanneer er accept both changes wordt gekozen.
Ik had in onze team gezegd dat ik er naar zou kijken en de server zou fixen. Dit was zaterdag gelukt. Maar ik heb toen vervolgens niet in de teamchat gezegd dat het is gefixt en dat het veilig is om de code op te halen. De dag erna had een teamgenootje ook dingen gefixt bij hun lokaal waardoor de merge daarna weer voor nieuwe fouten zorgden. Toen ik mijn lokale code opnieuw mergde was het weer goed. Dit heeft mij geleerd dat ik altijd moet communiceren wat ik doe zodat er niet alleen onnodig werk wordt verricht maar dat er ook geen nieuwe fouten ontstaan. Ook weet ik nu dat als ik een pull request maak met een comment dat er geen notificaties worden verzonden naar teamgenoten, pas als je ze bv. assignt voor review.


| Teamlid | TIP | TOP |
|---------|-----|-----|
| Annabel | Probeer iets meer te communiceren over of je aanwezig bent of niet. | Je bent echt een rots geweest in dit project, als er bijvoorbeeld iets mis was met onze code konden we allemaal bij jou terecht. |
| Laura   |  Iets meer mededelen waar je mee bezig bent met je functies zodat we je proces ook mee kunnen volgen | veel kennis en wil graag helpen als er een probleem is |
| Stiene  | je kan misschien wat meer communiceren, als je er niet bent of te laat is nie erg maar laat ff weten | je helpt echt goed en legt goed uit als we iets niet snappen of als er iets misgaat met github of de server. |
| Roos   | Vertel wat je aan het doen bent, zo weten mensen waar je mee bezig bent, in het begin van het project was dit vooral het geval, nu gaat het beter, maar alsnog fijn voor een volgende samenwerking | Je bent lekker bezig geweest met de chatroom en hebt je daar ook helemaal op gefocust, ook heb je ons goed geholpen en de server netjes gehouden |

Ik heb van m'n team feedback gehad, hieruit heb ik opgepakt meer te communiceren met mijn team. Sindsdien communiceer ik wat ik doe en wat ik afrond.

# 6. Professioneel & georganiseerd ontwerpen

Aan het beginnen hebben we samen afspraken gemaakt over de code. Deze zijn te zien op de afspraken page van deze wiki. Het was heel handig dat we deze van te voren hadden vastgelegd zodat er geen verwarring kon ontstaan achteraf. Natuurlijk hadden we allemaal op het einde dingen fout staan. Zoals dat sommige variabelen en file namen Nederlandstalig waren of dat er nog hier en daar een puntkomma stond. Op het eind hebben we daarvoor de code snel nagekeken met ESLint en een Checklist van vereisten.

**Plan Week 3**
1. Server klaar zetten voor team
2. Hoe branch je
3. Branch setup tutorial maken voor team

**Plan Week 4**
1. Waar moet de bottom nav komen
2.. Navigatie met lijst maken 
3. Iconen toevoegen
4. Display veranderen

**Plan Week 5**
1. eerst login laten werken
2. session laten werken
3. Socket.IO koppelen
4. room per user
5. testbericht
6. privé rooms maken
7. dynamisch maken via klik op een gebruiker

**Plan Week 6**
1. Inventariseren waar ik was gebleven
2. Users dynamisch maken 
3. Maak in chatroom.ejs elke gebruiker klikbaar met een link naar die route

**Plan Week 7**
1. Er voor zorgen dat de chatroom alleen de users laat zien waar een match mee is ontstaan.
2. Styling van chatroom
3. Code nagaan, kijken wat nog mist
4. Foutjes fixen

**Plan Week 8**
1. Profielfoto's in chatroom
2. Styling chat
3. alleen matches in chat laten zien
4. Checklist afmaken
5. App testen met doelgroep
6. Chat en profiel componenten nakijken op afspraken

<img width="672" height="290" alt="image" src="https://github.com/user-attachments/assets/6bc599a0-770b-4cf2-ae03-7ca7aa514cc0" />


# 7. Onderzoekend en vakkundig ontwerpen
Ik heb een deelbare checklist gemaakt in [Notion](https://www.notion.so/Reisgenootjes-checklist-33362685f1c380d9b2bdd1805408c67a?source=copy_link) die alle punten afgaan. Standaarden, performance, security, toegankelijkheid, coding standards, linters, 
visuele hiërarchie en consistentie, user interface principes 

| Checklist      |
|----------------|
|<img width="233" height="441" alt="Schermafbeelding 2026-04-06 222553" src="https://github.com/user-attachments/assets/fcf49e27-a10a-4fd0-9e86-0e9ce4a7270e" />|

| Helmet      | eslint |
|----------------|---------------------------|
|<img width="528" height="229" alt="image" src="https://github.com/user-attachments/assets/1f1009b5-8e5a-498e-ac37-4ec23ff35319" />|<img width="642" height="192" alt="image" src="https://github.com/user-attachments/assets/85505c0c-e7c4-4815-8f52-490170a928b0" />|


# Reflectie

Waar ik het programmeren erg leuk vond, had ik vaak moeite met bepalen wat belangrijk was om op te schrijven in de wiki. Ook merkte ik dat ik moeite had met uitleggen waarom bepaalde keuzes gemaakt werden. Door hier samen stap voor stap naar te kijken, heb ik geleerd dat een goed verslag niet alleen beschrijft wat er in het project is gebeurd, maar vooral laat zien hoe ik heb onderzocht, afgewogen, gebouwd en verbeterd. In het begin moest ik erg wennen aan het idee dat ik mijn voortgang moest opschrijven. Daardoor heb ik niet veel van de eerste weken kunnen opleveren als bewijslast. Ik heb geleerd beter onderscheid te maken tussen verschillende onderdelen van mijn proces, zoals producteisen, gebruikersbelangen, ontwerpkeuzes, technische analyse en reflectie. Eerst liep dit voor mij nog door elkaar heen. Daardoor schreef ik soms te veel in een logboekstijl, terwijl er eigenlijk van mij werd verwacht dat ik keuzes onderbouwde en mijn ontwikkeling liet zien. Door hiermee te oefenen, begrijp ik nu beter hoe ik mijn werk op een meer professionele en inhoudelijke manier kan verwoorden.

Daarnaast heb ik geleerd kritischer te kijken naar mijn communicatie binnen het team. Ik merkte dat ik soms wel werk uitvoerde, maar niet altijd duidelijk terugkoppelde wanneer iets af was of was aangepast. Daardoor besefte ik dat samenwerken niet alleen betekent dat je taken uitvoert, maar ook dat je je voortgang zichtbaar maakt voor anderen. Juist die communicatie is belangrijk om misverstanden, fouten en dubbel werk te voorkomen. Ik ben mij daar tijdens dit project bewuster van geworden en heb daarin ook verbetering laten zien door duidelijker te delen waar ik mee bezig was.

Ook heb ik geleerd bewuster om te gaan met hulpmiddelen zoals AI. Tijdens het project merkte ik dat AI mij kon helpen bij het structureren van mijn gedachten en het verwoorden van mijn werk, maar ik merkte ook dat ik kritisch wil blijven op hoe ik zulke middelen inzet. Ik vind het belangrijk om zelf te blijven begrijpen waarom een oplossing werkt, in plaats van alleen een antwoord over te nemen. Daarom heb ik geleerd dat AI voor mij vooral een ondersteunend hulpmiddel moet zijn, en niet iets dat mijn eigen denkproces vervangt. In de toekomst wil ik daarom bewuster kiezen wanneer ik AI inzet en daarnaast ook zelf blijven zoeken in documentatie, tutorials en andere bronnen, zodat ik mijn technische kennis echt blijf ontwikkelen.

Wat ik meeneem naar toekomstige projecten, is dat ik eerder moet beginnen met het vastleggen van mijn proces en niet pas achteraf moet proberen mijn keuzes te reconstrueren. Ik wil voortaan vanaf het begin gerichter bewijslast verzamelen, beter letten op welke screenshots passen bij welke tekst en mijn keuzes tussendoor al duidelijker onderbouwen. Dit project heeft mij laten zien dat professioneel werken niet alleen draait om technisch iets kunnen bouwen, maar ook om kunnen uitleggen wat je doet, waarom je dat doet en hoe je samenwerkt. Juist daarin heb ik dit project de meeste groei doorgemaakt.