# GitHub afspraken
## GitHub strategie
* Per component/persoon een branch
* Commit regelmatig, geef duidelijke namen (feature, bug, styling)
* Merge 1 of 2 keer per dag
* Pas mergen na een review
* Conflicten oplossen in Issues tab
* Projects tab bijhouden

## Coding standards
* We doen alles in het Engels
* Namen van variabelen en functies camel case - ditIsCamelCase
* CSS classes kebab case - dit-is-kebab-case
* File namen met kebab case - dit-is-kebab-case???
* Commentaar: boven is algemenere uitleg over het stukje code, ernaast is een genuanceerde uitleg over het stukje code.
* Arrow functions waar kan
* Geen puntkomma's ;
* 1 witregel tussen de code, 5 witregels als het ergens anders over gaat
* Minimaal 2 reviews voor merging
* Hoe gitmessages opstellen? komt later
* Hoe heten de branchnames: letterlijk wat je aan het doen bent (login of zoeken)

## Bij reviewen van merge requests:

* Niet een merge request aanmaken (branch naar main) als er een fout in je code zit, liever main naar branch!!
* Niet comitten zonder review
* Dat er geen puntkomma's gebruikt worden
* Goede formatting
* Geen dubbele posts en gets
* Juiste closing

server.js indeling
1. IMPORTS (Packages)
2. CONFIGURATIE & DATABASE
3. MIDDLEWARE (Algemeen)
4. ROUTES (GET - Pagina's bekijken)
5. POST ROUTES (Data verwerken)
6. ERROR HANDLING & SERVER START


## Kleine setup tutorial

0. "Git clone https://github.com/Nichaela/Reisgenootjes" in een lege folder
1. Maak een branch 
2. npm install en alle andere dingen in terminal ("npm install nodenv", express, nodemon, ejs, mongodb, eslint, listjs) 
3. Maak een ".env" file in root (project folder)
4. Plak dit in .env: "PORT=3000

DB_USERNAME=
DB_PASSWORD=
DB_HOST= blabla.blalba.mongodb.net
DB_NAME=sample_mflix
DB_COLLECTION=users
SESSION_SECRET=blabla"

