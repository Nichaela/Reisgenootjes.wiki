hihi
# Competenties
## 1. Oriënteren en Begrijpen
Requirement list, MoSCoW methode, Lijst van gebruikersbelangen

**Technische analyse**
* Git/GitHub voor samenwerking
* Express session voor ingelogde gebruiker onthouden
* Socket.IO voor realtime berichten
* MongoDB voor gebruikers en berichten opslaan
* Multer voor bestandsuploads
* EJS/CSS voor interface en navigatie


## 2. Conceptualiseren & Verbeelden
3 keuzes, gekozen voor reisgenootjes
Job stories

vertalen van ontwerp naar werkende interactie.
Wanneer een bericht wordt verstuurd, wil ik dat deze direct zichtbaar is, zodat het aanvoelt als een echt gesprek.

## 3. Prototypen & Uitwerken
Wireframe
Ontwerp
Wiki
CSS/stijlblad

## 4. Evalueren
Roos wees me erop dat er een terug knop mist op de chat-channel en dat de benaming van chat-channel en chatroom anders moet omdat het logischer is als de chat-channel juist chatroom heet.
Standup op 19 Maart voor feedback en evalueren.


# Week 3
## Plan
1. Server klaar zetten voor team
2. Hoe branch je
3. Branch setup tutorial maken voor team

## GitHub opdracht
**Gezamenlijk**

Laura en ik hadden beiden een repo aangemaakt en anderen uitgenodigd. Vervolgens even de setup geregeld en een .gitignore file met node_modules en .env. Ik heb geleerd dat wat genegeerd word niet overgenomen op GitHub. Wanneer je branched moet je zelf npm install en een .env file aanmaken.

**Review pull requests opdracht**

Pull request: Samenwerking area waar een branch wordt reviewt voordat het gemerged kan worden met een andere branch. 
Voor work in progress werk kan je een "draft pull request" maken.
Bij compare selecteer je de branch die je zou willen mergen met de base branch. Je kan hier een titel en descriptie geven en een pull request aanmaken.
Bij de pull request pagina kan je reviewen en goedkeuren of aanpassingen aanvragen.

Resolve merge conflicts: Ontstaat wanneer er veranderingen zijn gemaakt in hetzelfde stukje van een file in verschillende branches. Resolved conflicten mergen niet automatisch, maar slaat de oplossing op als "reverse merge" commit.

You typically have 3 options for managing a conflict:

1. Accept the version from the base branch.
2. Accept the version from the compare branch.
3. Manually combined the changes from both branches.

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

Huisstijl toegevoegd aan de CSS.
Bottom navigatie route gemaakt en iconen overgenomen van het ontwerp. Grid gemaakt. 

# Week 4
## Plan

1. Waar moet de bottom nav komen
2.. Navigatie met lijst maken 
3. Iconen toevoegen
4. Display veranderen


Ik had er moeite mee om binnenin de bottom nav knoppen de tekst en svg's goed te krijgen, met behulp van order -1 in flex lukte wat ik wilde.

Beetje geleerd hoe git werkt samen.

## Listjs
Heel fijne oefeningen aangezien m'n js erg verroest is.
Snapte echter niet zo goed wat er van me verwacht werd.
Bij oefening 3 miste er type="search" in de input. Op die manier leerde ik hoe belangrijk die is.

## Multer
Multer is a node.js middleware. Handles multipart/form-data. Dit maakt het mogelijk voor een gebruiker een bestand te uploaden die in de backend terecht komt. Bijvoorbeeld een profielfoto.

## Chatroom setup
Voordat ik verder ga werken wil ik de branch up to date hebben. Ik moet dan chatroom als base instellen bij pull request. Ik kreeg toen de alert `Can’t automatically merge.` Dit betekent dat er conflicts zijn die ik handmatig moet afhandelen.
Github zegt blijkbaar altijd dat je merged naar de main, ookal kies je ervoor om het te mergen naar chatroom, ondanks chatroom je base is. Dat is verwarrend.

# Week 5
## Plan
1. eerst login laten werken
2. session laten werken
3. Socket.IO koppelen
4. room per user
5. testbericht
6. privé rooms maken
7. dynamisch maken via klik op een gebruiker

## Geleerd
- frontend noem je ook wel client-side code.
- Geleerd over wat session precies is. Na inloggen wordt deze gebruiken opgeslagen in de req.session.user waardoor de server weet wie dit is bij volgende requests.
- Door middel van session middleware en io.engine.use(sessionMiddleware) koppel je express aan socket.io waardoor een socket verbinding ontstaat bij de sessies.
- socket.join(user._id.toString()) zet een ingelogde gebruiker in zijn eigen room
- client stuurt een event naar de server > server ontvangt dat event > server stuurt het door naar de room van de andere gebruiker > de client van de ontvanger luistert op dat event en toont het bericht

socket.emit(...) = naar 1 socket

io.emit(...) = naar iedereen

io.to(room).emit(...) = naar een specifieke room

# Week 6
## Plan 
1. Inventariseren waar ik was gebleven
2. Users dynamisch maken 
3. Maak in chatroom.ejs elke gebruiker klikbaar met een link naar die route

## Berichten sturen niet
Volgens chat als ik een bericht stuur naar een andere user wordt het prive bericht alleen naar de ontvanger verstuurt. Door een bool te maken kan ik nakijken of een bericht van die persoon zelf is zodat ik die nog zie.
socket.broadcast.emit() stuurt naar iedereen verbonden met socket.
socket.to(roomName).emit() stuurt naar een specifieke room.

## Broadcast naar iedereen
## Berichten opslaan in database
async en await samen gebruiken. Als de functie geen async heeft kan await niet gebruikt worden. Dit moet gebeuren onder het error handlen.



Competentie 1. Oriënteren en begrijpen
Welke producteisen heb je onderzocht? 
In welke onderwerpen (technisch/visual/interactie) heb je je deze week verdiept?
Welke oplossingen kun je gebruiken in het product?
Welke is het meest geschikt en waarom?



Competentie 2. Verbeelden en conceptualiseren
Welke belangen van de eindgebruiker heb je verwerkt in het concept?
Hoe heb je ze gevalideerd?
Welke keuzes heb je gemaakt om het ontwerp functioneel en gebruiksvriendelijk te maken voor de doelgroep?
Competentie 3. Prototypen en uitwerken
Hoe heb je de gekozen oplossingen verwerkt in het prototype? Welke code heb je daarvoor geschreven? Welk onderzoek heb je daarvoor gedaan?
Welke teamafspraken, technieken, methoden en activiteiten (best-practices) heb je hierbij toegepast?
Wat heb je gedaan om de functionaliteit en gebruiksvriendelijkheid te verbeteren?
Welke methoden en technologieën heb je gebruikt om de kwaliteit van de code te verbeteren? 
Competentie 4. Evalueren
Voldoet je prototype aan de randvoorwaarden die zijn gesteld? (validatie)
Hoe heb dit geëvalueerd (test, gebruikersonderzoek)?
Welke verbeteringen zou je in een volgende iteratie van het ontwerpproces willen doorvoeren?
Competentie 5. Samen ontwerpen
Tijdens de feedbacksessie

Licht je jouw verslag toe aan je medestudenten (in jouw team) en de docent.
Stel je jouw feedbackvragen. Bepaal welke feedback bruikbaar is en verwerk dit in het verslag.
Geef je constructieve feedback aan teamleden die bijdraagt aan het verbeteren van het prototype.
Stel hulpvragen aan je teamleden. Bij welke aspecten van jouw rol heb je hulp nodig?
Competentie 6. Professioneel & georganiseerd ontwerpen
Is er een projectplanning waarin tijdlijnen, mijlpalen en de taken per teamlid zijn vastgelegd?
Wordt deze planning door elk teamlid bijgewerkt en nageleefd?
Is er een zorgvuldig gedocumenteerd verslag van de fasen van het ontwerpproces? 
Zijn de belangrijkste opbrengsten en beslissingen vastgelegd?
Competentie 7. Onderzoekend en vakkundig ontwerpen
Passen jullie individueel en als team professionele standaarden toe zoals WCAG-richtlijnen voor toegankelijkheid?
Worden input velden opgeschoond alvorens ze worden verwerkt?
Gebruikt het team linters om de codekwaliteit te waarborgen?
Is de website consistent en gebruiksvriendelijk vormgegeven?