## **1. Oriënteren en begrijpen**
**Onderzoekt met nieuwsgierigheid en leergierigheid, analyseert en brengt inzichten in kaart, en ontwikkelt daardoor een referentiekader dat richting geeft aan concepten en ontwerp keuzes.**

### Onderzochte technieken
* Github
* Mongo DB
* .env
* .gitignore
* Eslint
* EJS
* Nodemailer

***

#### Github 
<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/b90c4152-81fa-4406-8b30-340dec646f6f" />

**Pull Requests**  
Ik heb geleerd hoe pull requests werken en hoe belangrijk ze zijn voor de samenwerking. Alles wat ik in mijn branch wijzig, wordt eerst gecontroleerd voordat het in de mainbranch komt. Teamleden kunnen feedback geven en opmerkingen plaatsen. Dit zorgt ervoor dat iedereen inzicht heeft in elkaars werk en de code blijft werken met ieder zijn stukje zonder iets te verliezen.

**Merge Conflicts**  
Tijdens het werken aan dezelfde bestanden in verschillende branches kwam ik merge conflicts tegen. Dit gebeurt wanneer hetzelfde stukje code door meerdere mensen wordt aangepast. Git kan sommige conflicten automatisch oplossen, maar vaak moet ik zelf keuzen maken over welke versie behoud blijft en welke code er gebruikt gaat worden. Ik heb geleerd hoe ik deze conflicts handmatig kan oplossen door dubbele of conflicterende code te verwijderen en te combineren. Ook is het heel handig wanneer dit gebeurt om iemand mee te laten kijken zodat er niet iets verloren gaat.

**Manieren om een conflict op te lossen**  
1. De versie uit de base branch accepteren  
2. De versie uit de compare branch accepteren  
3. Beide wijzigingen handmatig combineren

***

#### MongoDB & .env
Ik heb MongoDB geïnstalleerd en een `.env` bestand aangemaakt. Het `.env` bestand bevat alle gegevens die nodig zijn om de database te laten werken, maar mogen niet op GitHub worden geplaatst om veiligheidsredenen. Door zelf de database op te zetten en de verbinding via `.env` te regelen, kreeg ik beter inzicht in hoe backend en database samenwerken. Het was interessant om te zien dat kleine configuratiefouten direct invloed hadden op de werking van de applicatie. Ook ben ik er achter gekomen hoe ik een database kan aanmaken en daarin een cluster. Hier word dan alle informatie opgeslagen die de database bijvoorbeeld binnen krijgt via een formulier.

|MongoDB database/cluster|
|------------------------|
|<img width="459" height="500" alt="database" src="https://github.com/user-attachments/assets/b869fa61-b87c-497f-9f96-96398806dd1c" />|

***

#### .gitignore
Het `.gitignore` bestand gebruik je om aan te geven welke bestanden niet naar Github gestuurd moeten worden. Git negeert alles wat in dit bestand staat, waardoor deze bestanden niet online komen en anderen er geen toegang toe hebben.  

Hierdoor kun je bijvoorbeeld:  
* Tijdelijke bestanden uitsluiten, zoals logbestanden of build directories  
* Bestanden met persoonlijke instellingen negeren  
* Lokaal werk behouden zonder dat het invloed heeft op de online repository  

De bestanden die je negeert zijn nog steeds lokaal beschikbaar. Git verwijdert ze niet van je eigen device, het zorgt er alleen voor dat ze niet worden meegestuurd bij een push. Zo kun je veilig werken met bestanden die je niet wilt delen, terwijl je projectcode gewoon online beschikbaar blijft voor teamgenoten.

***

#### Eslint
Ik heb de ESLint configuratie bekeken van Annabel en een nieuwe regel toegevoegd die puntkomma's als fout markeert. Door 13 errors op te lossen en de code opnieuw te controleren, ontstond een consistente en overzichtelijke codebase. Dit leert mij hoe belangrijk het is om al vanaf het begin duidelijke coding standards te hanteren en daardoor minder snel tegen conflicten aan te lopen. Het is een fijne extensie omdat je dan niet zelf ook nog door de code heen moet gaan om daar op te letten. Zoiets kan je al snel over het hoofd zien, helemaal als je met meerdere aan het zelfde werkt.

|Eslint errors op het einde|
|--------------------------|
|<img width="500" height="244" alt="eslint" src="https://github.com/user-attachments/assets/2526b71d-1d26-4760-ad4b-805cb4a3dd3e" />|


***

#### EJS
EJS staat voor Embedded JavaScript en wordt gebruikt om JavaScript te combineren met HTML. Hierdoor kun je dynamische gegevens vanuit de server direct tonen op een pagina, zonder dat je alles handmatig hoeft aan te passen in losse HTML bestanden. Het handige aan EJS is dat je data uit MongoDB kunt ophalen en automatisch kunt weergeven in de frontend. Zo kun je gebruikersgegevens, reizen of berichten op een overzichtelijke manier tonen. Daarnaast helpt EJS om code overzichtelijk te houden, omdat je herbruikbare onderdelen kunt maken zoals een header of footer. Ook worden gegevens veilig weergegeven, waardoor speciale tekens niet direct als code worden uitgevoerd.

***

#### Nodemailer — Onderzoek en toepassing
**Wat is Nodemailer?**  
Nodemailer is een Node.js module waarmee je e-mails vanuit een applicatie kan versturen. Het is handig voor bevestigingsmails, notificaties en wachtwoordherstel. Ik wil het graag gaan gebruiken voor de functie wachtwoord vergeten, zodat je jou wachtwoord via een speciale link opnieuw kan instellen. 

**Waarom Nodemailer?**  
Ik heb Nodemailer vergeleken met een alternatief, zoals SendGrid:  
* Nodemailer werkt direct in Node.js en vereist geen externe accounts.  
* SendGrid biedt een API maar kan extra kosten en complexiteit met zich meebrengen.  

Voor ons project was Nodemailer het meest praktisch, omdat het veilig gecombineerd kan worden met `.env` bestanden en voldoende functionaliteit biedt. Ook is ons project voor nu nog klein en word de wachtwoord vergeten functie niet mega vaak gebruikt. Dat maakt Nodemailer geschikter voor ons project en is het een leuke toevoeging om meer over de code te weten te komen

**Toepassing**  
* Nodemailer geïnstalleerd via npm: `npm install nodemailer`  
* SMTP server ingesteld via Gmail  
* E-mails gekoppeld aan registratie en notificaties  
* Login-gegevens veilig opgeslagen in `.env`

**Wat heb ik geleerd?**  
Het versturen van e-mails vraagt niet alleen om functionaliteit, maar ook om veiligheid, betrouwbaarheid en schaalbaarheid. Kleine fouten in authenticatie of configuratie kunnen ervoor zorgen dat e-mails niet aankomen. Ook het veilig opslaan van het speciale wachtwoord voor gmail is heel belangrijk, anders kan zomaar iemand daarmee mails versturen via jou email adres. Door deze in het `.env` bestand te zetten word dit voorkomen.

***

### Eigen ontwikkeling
Ik vond dat het onderzoeken goed ging, ik heb natuurlijk veel informatie gekregen via de les waardoor ik een aantal dingen al wist wat handig was om te gebruiken. Toch als ik over een onderdeel meer wilde weten zoals nodemailer ga ik toch opzoek naar wat het is en hoe ik het beste dit kan toepassen. Ik heb zo ook een aantal vragen gesteld aan ChatGPT waarbij ik altijd heb gevraagd of hij het verder wilde uitleggen zodat ik goed begrijp wat ik aan het doen ben. 

Voor de volgende keer mag ik in het begin, voor het coderen, veel sneller opzoeken wat ik precies gebruik en het niet alleen houden bij de informatie van school. Ik denk dat je dan al snel beter gaat coderen als je gelijk de goede informatie hebt. Zo vond ik het heel fijn dat ik een kleine oefening heb gedaan voor Github zodat ik gewoon wist hoe dit werkte.

### Bewijslast
* Lijst van gebruikersbelangen
* Technische analyse

## **2. Conceptualiseren & verbeelden**
**Ontwikkelt vanuit opgedane inzichten passende ideeën, maakt abstracte visies concreet, en legt verbanden waar die nog niet bestonden. Creëert meerdere opties door een experimentele houdingen en divergente aanpak.**

### Eigen bijdragen
**Concepten:**
Voordat we zijn begonnen met het ontwerpen hebben we nagedacht over 3 verschillende concepten, we hebben gekeken naar onderwerpen die we allemaal leuk vinden om te doen of om het project over te hebben. We kwamen op deze 3 concepten:
1. Reisgenootje -> Als je op reis wilt met iemand maar je hebt niemand om mee samen te gaan dan kan je hier jou reisgenootje zoeken
2. Game genootje -> Als je opzoek bent naar iemand om mee te gamen, die houd van dezelfde games en waar je mee kan praten over de games
3. Gym buddy -> Als je graag wilt sporten maar nog niet helemaal hebt ondervonden hoe of wat, dan kan je opzoek naar jouw gym buddy om de drempel naar de gym kleiner te maken

Uiteindelijk hebben we samen gekozen voor de reisgenootjes, omdat wij allemaal van reizen houden en bij deze de meeste potentie zagen. Het is niet iets wat vaak voorkomt en een leuke/handige oplossing voor mensen uit onze doelgroep. Ook wilde we graag er een app van maken, zodat het makkelijk op mobiel te gebruiken is omdat de doelgroep daar het meeste op zit.

**Job stories:**
Samen met Annabel en Laura hebben we zoveel mogelijk job stories opgesteld zodat we zoveel mogelijk ideeën hebben opgedaan en genoeg opties hebben om uiteindelijk uit te werken. Dit zijn een paar voorbeelden van de job stories:
* **Wanneer ik** opzoek ben naar een maatje, **Wil ik** meteen duidelijk hebben wat diegene zoekt, **Zodat ik** een duidelijk overzicht heb van de voorkeuren
* **Wanneer ik** een account aanmaak, **Wil ik** mijn voorkeur zo duidelijk mogelijk aangeven, **Zodat ik** een betere match krijg voor het reizen

Deze job stories hebben ons geholpen bij het uitbreiden van ons concept en om keuzes te maken die goed aansluiten bij de behoeften van de gebruikers.

**Programma van Eisen:**
Op basis van de job stories hebben we functionele eisen opgesteld die richting gaven aan het ontwerp en de technische uitwerking. Hier hebben we ook de moscow methode op toegepast om duidelijk te hebben wat onze prioriteiten zijn en wat we beter kunnen laten liggen voor deze tijd.

|Programma van Eisen met MoSCoW methode|
|--------------------------------------|
|<img width="550" height="500" alt="Programma van eisen" src="https://github.com/user-attachments/assets/09b33b7d-acb3-4c71-be9e-f6f35534f9a6" />|

### Eigen ontwikkeling
Ik had van te voren al gelijk een aantal dingen in gedachten, toen de groepjes bekent werden was ik erg blij met de uitkomt. Ook waren de andere al snel mee in de ideeën en had iedereen ook wel de zelfde soort ideeën. 

Toch wil ik een keer niet met het voortouw komen om voor mezelf te kijken hoe het dan loopt, ik ben snel iemand die graag duidelijk heeft en daardoor snel de leiding kan nemen. In een volgend project zo ik toch willen kijken hoe het is om iets meer op de achtergrond te zijn.

Ook geld voor de job stories en programma van eisen dat ik snel het voortouw neem zodat het duidelijk word wat we willen maken en daarop verder kunnen. Ik merk dat dit wel een handige manier is van tot een concreet concept te komen, en wil dit ook zeker meenemen in andere projecten. Je hebt gelijk op een rijtje wat belangrijk is en wat voor opties er verder allemaal zijn.

### Bewijslast
* Concepten
* Job stories
* Programma van eisen

## **3. Prototypen & uitwerken**
**Werkt concepten uit door content, beeld en code te combineren tot een samenhangend geheel. Werkt meerdere opties uit in varianten en variaties.**

### Eigen bijdragen
Samen met Stiene hebben wij het stijlblad, schermschetsen & wireframes gemaakt. 

**Stijlblad:**
Ik was al snel op onderzoek uit naar bijpassende kleuren, ik heb inspiratie opgedaan op pinterest en dribbble. Daar ben ik uitgekomen op de kleuren en was iedereen al snel akkoord. De kleuren wilde ik laten passen bij onze doelgroep, ook wilde ik er een soort rust mee uitstralen, op vakantie gaan kan nogal stressvol zijn, of het zoeken van van een reisgenootje. Daarom de blauw, dit straalt rust en kalmte uit, ook betrouwbaarheid word met de kleur blauw extra benadrukt. Verder hebben we gekozen voor het font Inter als hoofd font, dit font helpt bij de leesbaarheid en is lekker simpel. Als extra font hebben we gekozen voor een wat geschreven font, het past goed bij de doelgroep en maakt het een stukje speelser, ook omdat deze vaak gebruikt gaat worden in het oranje. Het font heet Indie Flower en word met regular gebruikt zodat het wel leesbaar is, dit was ook voornamelijk de reden waarom we hebben gekozen voor dit geschreven font. Het kan namelijk al snel onleesbaar worden en dat wilde we juist voorkomen.

**Schermschetsen & wireframes:**
Wij vonden het erg belangrijk om een duidelijk overzicht te maken van de schermen die gecodeerd gaan worden. Zo kan iedereen zich aan de stijl houden en zitten er geen onduidelijkheden hoe de schermen eruit komen te zien. Uit eigen ervaring weet ik dat het ook makkelijker is om de frontend te coderen met een schermschets. Ook was het handig om te zien hoe de kleuren, typografie eruit zou komen in het ontwerp. Het was belangrijk dat er niet al te veel tijd in ging zitten, omdat de schermschetsen & wireframes natuurlijk niet de hoofd prioriteit hebben. Daarom hebben we er samen even snel een aantal gemaakt en aangevuld waar nodig.

| Stijlblad      | Schermschetsen/wireframes |
|----------------|---------------------------|
|<img width="770" height="238" alt="Stijlblad" src="https://github.com/user-attachments/assets/49cf1bd7-99f0-44de-8daf-edaec474500d" />|<img width="410" height="238" alt="Wireframes" src="https://github.com/user-attachments/assets/97c3d5d7-ca2b-4a98-b502-1e09a274e63c" />|

**Werkend prototype:**
Hier komt alles over de code uitdagingen, wat ik heb gedaan en waar ik tegenaan liep

_Week 4:_
Het design was zo goed als af en vanaf waardoor we de taakverdeling konden starten. Iedereen kreeg een onderdeel, ik heb gekozen voor de onboarding. Hier valt het welkom scherm, inlogscherm en registreer scherm onder. Het lijkt me een leuke uitdaging met veel back en frontend mogelijkheden. 

Laura en ik kwamen al snel samen tegen een probleem aan, we hadden allebei een formulier wat over meerdere "pagina's" verliep. Als je allemaal verschillende forms aanmaakt voor de verschillende stappen per pagina kregen we gedoe met de database, omdat het dan allemaal als losse gegevens word opgeslagen. Dit is natuurlijk niet handig als het over 1 persoon gaat. We hebben hier hulp voor gevraagd aan Ivo en kwamen snel tot de conclusie dat we een multi-step form nodig hadden. Omdat we dit allebei nodig hadden, hebben we een form.css en form.js aangemaakt zodat we het allebei kunnen gebruiken. 

Deze week heb ik me vooral gefocust om het ontwerp van de pagina's die ik ging doen in de code te zetten. Vooral gefocust op het registreren, omdat dit nog een behoorlijk formulier was en het er wel zo goed mogelijk uit wilde laten zien.

|Multiform code|
|--------------|
|<img width="774" height="500" alt="multiform" src="https://github.com/user-attachments/assets/af05ea77-3d15-423a-aa7b-e673bcbefcac" />|


_Week 5:_
Ik merk dat ik het lastig vind om me te focussen op 1 ding, ik ga al snel van registreren naar inloggen naar de welkom pagina. Ik switch daarin wel heel erg met waar ik mee bezig ben, en in de tussentijd probeer ik iedereen zo goed mogelijk te helpen waar vraag is. 

Toch heb ik mij deze week erg gefocust op het wachtwoord vergeten stuk. Ik wilde heel graag kijken wat daarin de mogelijkheden waren en of het echt een mogelijkheid was. Na een klein onderzoek kwam ik er al snel achter dat dit het geval was. Ik heb dit voornamelijk met behulp van ChatGPT tot stand kunnen brengen. Bij ieder stukje waarvan hij zei wat ik moest doen heb ik wel gevraagd of ie het kan uitleggen zodat ik ook begrijp wat ik nou aan het doen ben. 

Ik kwam er al snel achter dat het ingewikkelder is dan alleen het installeren van nodemailer en 2 nieuwe ejs pagina's toevoegen. Je hebt helemaal van je eigen mail een code nodig die dit ondersteunt en deze was erg lastig te vinden al zeg ik het zelf. Deze moest natuurlijk in het `.env` bestand zodat niemand met mijn speciale wachtwoord aan de haal kan en zelf mails versturen via mijn email. Het is wel gaaf dat je uiteindelijk een mail krijgt als je op wachtwoord vergeten klikt en dat je het wachtwoord kan resetten. 

Ook ben ik deze week gelijk bezig gegaan met security omdat ie moeilijk ging doen over dat de wachtwoorden niet worden gehasht. Ook in dit onderdeel heb ik me meer verdiept in de volgende securitymaatregelen:
* Xss
* bcryptjs
* Validator

|Wachtwoord vergeten| Code |
|-------------------|------|
|<img width="182" height="500" alt="wachtwoord vergeten" src="https://github.com/user-attachments/assets/7cf16bcd-b234-4f1b-b4f8-c92a5abf8df9" />|<img width="680" height="500" alt="wachtwoord vergeten code" src="https://github.com/user-attachments/assets/a37dc532-97ef-46d3-afec-3985962beb77" />|


_Week 6:_
Deze week ben ik vooral bezig geweest om met Nicha te kijken naar de code. Door al het mergen was er wat code verwijderd en sommige stukken stonden dubbel. Hier hebben we ons erg mee bezig gehouden en heeft een lange tijd geduurd voordat het weer klopte. 

Verder heb ik mijn onderdelen verder uitgewerkt voornamelijk gekeken naar de require velden die pas na het submitten wilde aangeven dat er iets niet was ingevuld of dat een wachtwoord niet lang genoeg was. Ook kreeg je daar geen melding van en moest je zelf kijken wat hierin dan het probleem was. Dit heb ik opgelost doormiddel van javascript toe te voegen zodat hij de velden wel herkende als require er niet pas bij de submit button bekent werd. Ook dat je dan een melding krijgt als het niet klopt.


_Week 7:_
Ik kwam er achter dat het stukje met wachtwoord en herhaal wachtwoord nog niet overeen kwamen. Je kon bij herhaal wachtwoord iets heel anders invoeren dan je hebt bij wachtwoord. Dat is natuurlijk niet de bedoeling en dit moest even gefixed worden. 

Ook wilde ik graag dat je ervoor kan kiezen om je wachtwoord te zien zodat je weet wat je hebt getypt. Dit was al snel op te lossen met een stukje javascript waardoor je op het oogje kan klikken en je dan je wachtwoord kan zien en weer niet zien.

|Wachtwoord herhalen| Code daarvan|Wachtwoord zien| Code daarvan|
|-------------------|-------------|---------------|-------------|
|<img width="146" height="400" alt="wachtwoord herhalen" src="https://github.com/user-attachments/assets/9c788f88-ed65-4d3a-b304-a932463e2fc4" />|<img width="339" height="400" alt="code wachtwoord herhalen" src="https://github.com/user-attachments/assets/3f8dc78c-c1da-4d4b-a613-948a5229c4ed" />|<img width="146" height="400" alt="oogje" src="https://github.com/user-attachments/assets/d4bffbd2-bb2d-4ed2-a262-2038a7726ade" />|<img width="684" height="400" alt="code oogje" src="https://github.com/user-attachments/assets/c18a4982-ba8a-4c51-8248-504c11f7eb2c" />|


_Week 8:_
Nu echt nog de laatste dingen aan het ontwerp, vooral de styling bijwerken. Ik heb nog een dark/light mode toegevoegd en daarin heel wat styling moeten aanpassen. Voornamelijk kleurcodes en img met svg afbeeldingen erin. Deze veranderen natuurlijk niet mee van kleur als het geen svg is. Dit heeft behoorlijk wat tijd gekost, omdat ik iedere pagina af was gegaan om te kijken wat er nog gedaan moet worden. 

Ook heb ik deze week getest en daar kwamen een paar punten uit die ik nog wilde veranderen in het ontwerp. Ik wilde zelf ook nog even kijken naar de afbeeldingen toevoegen in het registreer formulier. In het ontwerp hadden we het op een mooiere manier vormgegeven en ik wilde toch nog even kijken of dat mogelijk was in de code. Ik moet eerlijk zeggen dat ik zeer tevreden ben met het hoe het eruit is gekomen, wat dus ook leuk is dat je de afbeelding ook echt kan zien.

|light versie| dark versie| code|
|------------|------------|-----|
|<img width="110" height="300" alt="lightmode" src="https://github.com/user-attachments/assets/56b9eecd-ded6-4708-9ed5-1c2562df3d75" />|<img width="110" height="300" alt="darkmode" src="https://github.com/user-attachments/assets/e66fc540-8b4f-4584-b67e-d6773da89f74" />|<img width="915" height="300" alt="code" src="https://github.com/user-attachments/assets/ca2c2ba7-15fb-425c-8e13-5842051408f5" />|


### Eigen ontwikkeling
In het begin vond ik het wel lastig om niet uitgebreide schermschetsen te maken, het is toch iets wat ik snel al doe omdat het in mijn vakgebied ligt. Nu hebben we er samen ongeveer 3 dagen aan besteed en was dat de enige tijd die we hadden voordat we verder moesten met de lessen en coderen. Het heeft wel heel erg geholpen dat we er niet heel veel tijd voor hadden, omdat je dan ook niet eindeloos kan discussiëren of het ontwerp continu veranderen. Hierdoor zijn we snel en op tijd begonnen het coderen. 

Ik heb wel geleerd dat het niet altijd belangrijk is om een super goed ontwerp te hebben als dat niet de hoofdzaak is, soms is het belangrijker om je aandacht op andere dingen te focussen die belangrijker zijn, niet alles hoeft perfect te zijn.

Met het coderen ging het goed, ik heb veel vragen gesteld aan mijn groepje en als ik er niet met hun samen uitkwam heb ik chatGPT op hulp gevraagd. Toch moet ik echt leren om niet gelijk alles links te laten liggen als mensen vragen of hulp nodig hebben. Ik merk dat mijn werk daar soms onder kan leiden. Het houd natuurlijk niet in dat ik geen antwoord meer geef of niet meer help, maar het moet wel in combinatie zijn met mijn werk. Ook is het in een volgend project misschien beter dat ik 1 functie bijvoorbeeld inloggen gelijk goed uitwerk en niet van het ene naar het andere en weer terug. Dan kan gelijk iets goed zijn en kost het opzoek gaan naar fouten of dingen die nog aangepast moeten worden minder moeten.

### Bewijslast
* Schermschetsen
* Stijlblad
* Wireframes
* Werkend prototype
* Readme

## **4. Evalueren**
**Organiseert gestructureerde gebruikerstests en evaluaties met belanghebbenden, verzamelt waardevolle feedback op het product en verwerkt deze op een effectieve manier in het ontwerpproces. Reflecteert kritisch op eigen ontwerp keuzes.**

### Eigen bijdragen
Om de app te testen hebben we besloten om gebruikerstesten te doen. Ik heb mijn test afgelegd met Ingrid en dit is wat er uit haar test is gekomen:
* Er staat nog hier en daar fake tekst
* Bio was voor Ingrid niet helemaal duidelijk wat je daar precies moet neerzetten
* De input velden van bio en opzoek naar gaan niet automatisch mee in de lengte waardoor je horizontaal moet scrollen om te zien wat je allemaal hebt opgeschreven, dit werd niet als prettig ervaren
* Er was geen terugpijltje op de post pagina waardoor er verwarring was over het terug gaan naar het overzicht

Verder was Ingrid zeer te spreken over de app en was het voor haar snel al duidelijk wat de bedoeling was. Ze vind het een leuk concept waarvan ze denkt dat het snel zou aansluiten in de doelgroep waarvoor het bedoelt is.

Wat ik wil meenemen uit deze test zijn een paar kleine aanpassingen. Het viel me op dat over het algemeen voor wat we wilde bereiken de app goed te volgen is, alleen een paar kleine puntjes die niet duidelijk zijn of werken. Ik wil de fake tekst nog vervangen voor echte tekst, dit komt ook professioneler over. Ook wil ik nog even kijken naar het registreer formulier en dan vooral de puntjes die benoemd waren/opvielen. En het terugpijltje op de post pagina.

|            | Fake test| Terugpijltje | Input veld| Afbeeldingen|
|------------|----------|--------------|-----------|-------------|
|Voor de test|<img width="203" height="500" alt="horizontaal scrollen" src="https://github.com/user-attachments/assets/b9a493ee-4df4-4f06-9959-9fcaa6004d08" />|<img width="203" height="500" alt="zonder pijl" src="https://github.com/user-attachments/assets/262ff718-1c97-4ed9-869e-bc16e5e62205" />|<img width="203" height="500" alt="horizontaal scrollen" src="https://github.com/user-attachments/assets/fade54a5-69c2-426b-b0c4-d47b60c5d8f0" />|<img width="203" height="500" alt="horizontaal scrollen fix" src="https://github.com/user-attachments/assets/4b8ac225-ab2c-435e-a629-c8bb566c9223" />|
|Na de test  |<img width="203" height="500" alt="met tekst" src="https://github.com/user-attachments/assets/afe92403-6455-49b1-9e2d-730278c15c91" />|<img width="203" height="500" alt="met pijl" src="https://github.com/user-attachments/assets/d7c206e9-334f-4d7c-903c-d76eda9f8a95" />|<img width="203" height="500" alt="horizontaal scrollen fix" src="https://github.com/user-attachments/assets/5a35ecf1-bcb0-42d6-ac32-90ad546a3870" />|<img width="203" height="500" alt="input afbeeldingen" src="https://github.com/user-attachments/assets/84e9284e-b45c-4bce-b7b0-cae9abe921f8" />|


### Eigen ontwikkeling
Ik vind testen altijd fijn om te doen, ben altijd benieuwd of het werkt zoals bedoeld, het logisch is voor de gebruiker en of er nog onderdelen missen. Wat erg prettig was, was dat het testen erg makkelijk ging en het testpersoon ook de intentie van de app begreep en er maar een paar kleine aanpassingen waren. Het is toch altijd fijn dat er dingen worden opgevallen waar je zelf niet aan denkt of gezien hebt

Ik wil in het vervolg graag sws per project of test moment 2 of meer mensen laten testen. Je krijg dan meer inzichten. Nu hadden we met elkaar afgesproken dat sowieso iedereen 1 iemand zou laten testen. Ook iets eerder in het proces testen zodat er genoeg tijd is om dingen aan te passen die niet werken, anders worden begrepen of weg kunnen

### Bewijslast
* Verslag van gestructureerde evaluatiemethode

## **5. Samen ontwerpen**
**Reflecteert kritisch op eigen rol en handelen binnen het team, vraagt hier regelmatig feedback op en verwerkt deze teneinde het teamproces te verbeteren en de persoonlijke ontwikkeling te sturen.**


**Presenteert het ontwerpproces gestructureerd en overtuigend aan teamleden en andere belanghebbenden, met duidelijke argumentatie en visuele ondersteuning.**

### Eigen bijdragen

Feedback sessies op school:

In week 3 hebben we ons concept gepresenteerd aan de klas en docent. Daar kregen we feedback op onze ambities en de haalbaarheid van het project.

**Presentatie week 3**
- Onze andere ideeën in de wiki zetten (tot en met waarom)
- ⁠⁠We hebben heel veel ambities, houd het haalbaar.
- ⁠⁠Op mobiel heb je minder ruimte als op desktop, maar we mogen het natuurlijk wel proberen

**Ivo 19/03/2026**
- Wiki ziet er goed uit
- Ziet dat het bijgehouden wordt.
- Met screenshots werken om bewijslast te tonen.
- Meer onderbouwen, voor een hoger cijfer meer technische analyse. Voorbeeld: "Ik heb dit gedaan. > ik heb drie tools formulieren vergeleken. Zo kwam ik eruit dat Multer de beste match was. Vervolgens heb ik deze tutorial gevolgd. etc."
- Onderzoek doen naar wat je doet, vertel over nodemailer
- Op het einde duiken in o.a. coding standards toegankelijkheid etc. op basis van competentie 7.
- Voortaan elkaars pull requests reviewen!

**Ivo 30/03/2026**
- Code standaarden zijn belangrijk
- Dat je met ESlint regels makkelijk dit kan nakijken
- Vertelde dat hij een regel op teams heeft gestuurd als voorbeeld

We hebben elkaar allemaal een tip en top gegeven, dit is wat ik heb ontvangen van mijn teamgenoten:
| Teamlid | TIP | TOP |
|---------|-----|-----|
| Annabel | Soms kan je wat afgesloten zijn voor de ideeën van anderen, zoals met de locatie van de like- en dislike-knop. Misschien kan je iets opener zijn voor de ideeën van anderen. | Je bent erg behulpzaam, je helpt bijvoorbeeld altijd je teamgenoten. |
| Laura   | Meer merge reviews vragen en als je ergens niet uitkomt, meer vragen stellen. | Lekker bezig, goede functies voor inloggen en andere features gemaakt. |
| Stiene  | Soms eerst aan jezelf denken :) | Je bijt je er helemaal in vast en bent erg betrokken bij het project. |
| Nicha   | Nog onderweg | Je pakt dingen zelf goed op en neemt je werk serieus, vraagt waar nodig, heel blij met jullie mooie ontwerp |

Na de feedback van Ivo over de pull requests kwamen we er al snel achter dat het heel handig is als andere mensen mij kijken naar je code en die dan ook goedkeuren en eventueel ook comments kunnen achterlaten. Zo is het ook duidelijk terug te lezen voor andere mensen als ze geen onderdeel waren van de pull request. 

|Comments op pull requests| | |
|-------------------------|-|-|
|<img width="375" height="350" alt="comment 1" src="https://github.com/user-attachments/assets/e5b266f3-96bb-4663-b594-0576260ba5ba" />|<img width="375" height="350" alt="comment 2" src="https://github.com/user-attachments/assets/b6210c44-4ca0-4f37-96f5-6517802da7b5" />|<img width="456" height="350" alt="comment 3" src="https://github.com/user-attachments/assets/3a382b44-13f1-4363-a365-f2eec9d13779" />|





### Eigen ontwikkeling
Ik ben iemand die graag individueel werkt, het samenwerken met andere is altijd een puntje geweest waar ik soms moeite mee kan hebben. Het heeft niets met andere te maken, alleen dat ik graag dingen in eigen handen heb en daardoor controle. Ik wil graag weten wat er is gedaan, nog gedaan moet worden en dat alles goed is. Dit maakt samenwerken vaak wel lastig, toch gaat het steeds beter en probeer ik dit zo goed mogelijk los te laten.

De samenwerking tijdens dit project heb ik echt als positief ervaren, iedereen ging gelijk aan de slag en was lekker bezig met zijn eigen stuk. Ik help waar nodig, alleen voor de volgende keer moet dat niet ten koste gaan van mijn eigen werk.

In de tips van de andere kan ik me wel verdiepen, vooral in die van Stiene omdat ik dat zelf ook zo merk. De gene waar ik me het minste in kan verdiepen is die van Annabel, ik merk dat zelf niet zo maar kan wel begrijpen dat het zo kan overkomen. In het geval met het voorbeeld wat gegeven was, was ik niet de enige die het er niet mee eens was en had een goede beredenering gegeven. Soms kan het wat bot overkomen waardoor het lijkt alsof ik niet opensta voor anders mans ideeën

### Bewijslast
* Zelfreflectie in wiki
* Quotes/verslag feedback sessies
* Hulp vragen aan teamleden
* Presentatie feedback sessies en eindpresentatie

## **6. Professioneel en georganiseerd ontwerpen**
**Ontwikkelt een gedetailleerd projectplan met taken en verantwoordelijkheden, en houdt nauwkeurige documentatie bij van alle fasen van het ontwerpproces, inclusief notulen, beslissingen en feedback van belanghebbenden.**

### Eigen bijdragen
**Taakverdeling:**
We hebben goed gekeken naar wat haalbaar is voor ons idee en daarbij de taken verdeeld wie welk onderdeel op zich gaat nemen. Ik zelf ga me focussen op het aanmelden en inloggen van de gebruiker. Ook hebben Stiene en ik de schermen verder uitgewerkt in Figma zodat iedereen een goed beeld heeft van hoe de schermen eruit komen te zien en is het frontend gedeelte een stuk makkelijker.

### Eigen ontwikkeling
De projectplanner heb ik als zeer positief ervaren, ik ben zelf namelijk slecht in plannen en doordat we een gezamenlijke planner hadden is het overzichtelijker en ga je het toch sneller gebruiken. 

In mijn eigen onderdelen weet ik vaak wel wat ik nog moet doen en waar ik al klaar mee ben. Ik kan daarin wel overzicht houden en verder communiceren we ook wie waar staat en wat er nog gedaan moet worden

Voor de volgende keer mag ik nog beter gebruik maken van de planner, heb er nu vooral in het begin en het einde gebruik van gemaakt. Ook het eerder opdelen van de stukken die ik heb gedaan.

### Bewijslast
* Projectplanning in GitHub
* Verslaglegging in GitHub

| Projectplanning      | Eigen onderdelen  |
|----------------------|-------------------|
|<img width="897" height="500" alt="planning" src="https://github.com/user-attachments/assets/467a289f-54a0-45d5-bf64-1ce3684fcf6c" />|<img width="235" height="500" alt="mijn onderdelen" src="https://github.com/user-attachments/assets/1fa2ff09-ccce-43e7-80d2-633c13973339" />|

Standup 16 maart:
| Teamlid | Taak / Update |
|---------|---------------|
| Annabel | Filter op Discover page |
| Laura   | Aanmelden bij andere gebruiker |
| Roos    | Dingetjes fixen |
| Stiene  | Match functie server-side |
| Nicha   | Users dynamisch maken + klikbaar in chatroom |

Standup 24 maart:
| Teamlid | Taak / Update | To-do |
|---------|---------------|-------|
| Annabel | Filter van matchpagina | - |
| Laura   | De reis joinen optimaliseren -> meer naar de eisen kijken en afbeeldingen | - |
| Roos    | Wachtwoorden moeten nog overeenkomen | Style nog bijwerken van alle pagina's en log-out knop toevoegen op profiel|
| Stiene  | Afbeeldingen van de mensen erin zetten | Knopen uit elkaar halen matchen |
| Nicha   | Matches zie in je chatroom | Styling van de chat |

## 7. **Vakkundig en onderzoekend ontwerpen**
**Ontwerpt volgens professionele standaarden zoals WCAG-richtlijnen, technische specificaties en visuele hiërarchie en consistentie, en integreert deze correct in het eindproduct.**

### Security
Tijdens het maken van dit project was bij mijn onderdeel security wel erg nodig om het veilig te houden voor de gebruikers. Ik vond het daarom ook leuk om mij daarin te verdiepen. Tijdens de les hebben we het gehad over security en hoe belangrijk dit is voor een database en server. Omdat de gebruikers op onze app/website gegevens invoeren en persoonlijke informatie delen, is het belangrijk dat deze gegevens goed beschermd worden. Binnen ons project heb ik daarom gekeken naar verschillende securitymaatregelen die helpen om de applicatie veiliger te maken. Hierbij heb ik mij verdiept in xss, bcryptjs en validator.

#### xss
XSS staat voor Cross-Site Scripting. Dit is een vorm van beveiligingsrisico waarbij een gebruiker kwaadaardige code kan invoeren in een formulier of invoerveld, waarna deze code uitgevoerd wordt in de browser van een andere gebruiker. Dit kan bijvoorbeeld gebeuren wanneer iemand HTML of JavaScript invoert in een tekstveld en deze invoer zonder controle direct op de website wordt weergegeven. Om dit te voorkomen is het belangrijk dat invoer van gebruikers altijd gecontroleerd en veilig weergegeven wordt. Het is erg belangrijk om hier rekening mee te houden zodat je kan voorkomen dat gebruikers schadelijke scripts kunnen toevoegen aan de website, helemaal in ons project waar we veel gebruik maken van input velden en invul formulieren.

Wat ik hiervan geleerd heb, is dat iets wat op het eerste gezicht onschuldig lijkt, zoals een tekstveld, toch een beveiligingsrisico kan vormen als invoer niet goed gecontroleerd wordt. Security begint dus al bij het verwerken van simpele gebruikersinput. Als je zelf zo'n invul formulier invult ben je helemaal niet met mensen die hier andere bedoelingen mee kunnen hebben en geeft je daar ook meer inzicht over. Wie had gedacht wat je wel allemaal niet met een input veld kan doen.

#### bcryptjs
bcryptjs is een library die gebruikt wordt om wachtwoorden veilig op te slaan in de database. Wanneer een gebruiker een account aanmaakt, wordt het wachtwoord niet letterlijk opgeslagen, maar eerst versleuteld. Dit proces heet hashing. Het voordeel hiervan is dat het originele wachtwoord niet meer direct zichtbaar is, ook niet wanneer iemand toegang krijgt tot de database. In plaats daarvan wordt er een lange versleutelde reeks opgeslagen die niet zomaar terug te herleiden is naar het oorspronkelijke wachtwoord. Bij het inloggen wordt het ingevoerde wachtwoord opnieuw vergeleken met de opgeslagen hash. Als deze overeenkomen, krijgt de gebruiker toegang. Het is veel veiliger voor de gebruiker, stel dat de database gehackt word kunnen ze de wachtwoorden niet achterhalen.

Wat ik hierbij interessant vond, is dat gebruikers vaak alleen merken dat een wachtwoord werkt of niet werkt, maar dat daar achter de schermen een heel beveiligingsproces achter zit om hun gegevens veilig te houden. Ook grappig om te zien in de database hoe dat werkt. Ik heb bijvoorbeeld in het begin vak al dezelfde wachtwoorden gebruikt en de hash lijkt niet op elkaar. Het is dus echt een unieke reeks van cijfers, letters en tekens.

|gehasht wachtwoord|
|------------------|
|<img width="1310" height="307" alt="user database" src="https://github.com/user-attachments/assets/5d940338-eb60-42f6-8431-0bee853ce13e" />|


#### validator
Validator is een library die gebruikt wordt om invoer van gebruikers te controleren voordat deze verder verwerkt wordt. Dit betekent dat je kunt controleren of gegevens voldoen aan bepaalde voorwaarden, bijvoorbeeld of een e-mailadres echt een geldig formaat heeft. Bij formulieren is dit belangrijk, omdat gebruikers anders verkeerde of onbruikbare gegevens kunnen invoeren. Ook helpt het om onveilige input tegen te houden.

Met validator kun je bijvoorbeeld controleren:
* of een e-mailadres correct is opgebouwd  
* of een wachtwoord een minimale lengte heeft  
* of tekst geen ongewenste tekens bevat  
* of velden niet leeg zijn  

Het voordeel hiervan is dat je al vóórdat data opgeslagen wordt fouten kunt onderscheppen. Hierdoor blijft de database schoner en voorkom je problemen later in het systeem. Daarnaast draagt validator ook bij aan veiligheid, omdat het voorkomt dat ongecontroleerde input direct wordt doorgestuurd naar de server.

Wat ik hiervan geleerd heb, is dat goede validatie niet alleen helpt tegen fouten van gebruikers, maar ook een belangrijk onderdeel is van beveiliging. Het zorgt ervoor dat alleen gegevens die aan de juiste voorwaarden voldoen verder verwerkt worden. Ook krijgt de gebruiker gelijk feedback dat het wachtwoord niet lang genoeg is of het email adres ongeldig is.

#### Waarom security belangrijk is bij MongoDB

Binnen het project maken we gebruik van MongoDB als database, het is belangrijk dat ook daar goed wordt nagedacht over beveiliging. In MongoDB worden gegevens opgeslagen van gebruikers, zoals accountinformatie, wachtwoorden en andere persoonlijke data. Wanneer de database niet goed beveiligd is, kunnen gevoelige gegevens toegankelijk worden voor onbevoegden. 

Een belangrijk onderdeel hierbij is dat verbindingen met de database veilig verlopen. Daarom worden databasegegevens meestal niet direct in de code geplaatst, maar opgeslagen in een `.env` bestand. Op die manier houden we de gebruikersnamen, wachtwoorden en connectiestrings buiten de publieke codebase en worden deze niet zichtbaar wanneer de code op Github wordt geplaatst.

Daarnaast is het belangrijk dat gegevens die naar de database gestuurd worden eerst gecontroleerd worden. Wanneer invoer van gebruikers direct in database queries terechtkomt zonder controle, kan dit risico geven op ongewenste aanpassingen of foutieve data in de database. Daarom werkt inputvalidatie, bijvoorbeeld met validator, ook als extra bescherming voor MongoDB. Ook de wachtwoorden worden niet direct opgeslagen in de database, maar eerst gehasht met bcryptjs. Daardoor staan er geen leesbare wachtwoorden in MongoDB en blijven gebruikersgegevens beter beschermd als er ooit toegang tot de database zou ontstaan.

Wat ik hierbij geleerd heb, is dat security niet stopt bij de frontend of servercode, maar juist ook belangrijk is bij de database zelf. Omdat daar alle gegevens samenkomen, moet je extra zorgvuldig omgaan met wat je opslaat, hoe je verbinding maakt en welke data wordt toegelaten.

### Visuele hiërarchie & consistentie
Naast security heb ik ook gekeken naar visuele standaarden binnen het project. Omdat we met meerdere mensen aan de frontend werkten, was het belangrijk dat de pagina's er consistent uitzagen. Denk aan het gebruik van dezelfde kleuren, fonts en knoppen op elke pagina. We hadden dit al deels vastgelegd in het stijlblad, maar in de praktijk merkte ik dat het toch kon afwijken als iedereen zelfstandig aan het coderen was.

Bij visuele hiërarchie heb ik gekeken of het voor de gebruiker duidelijk is wat het belangrijkst is op een pagina. Dat doe je bijvoorbeeld door koppen groter te maken dan gewone tekst, genoeg witruimte te gebruiken en knoppen duidelijk te onderscheiden van andere elementen. Dit heb ik meegenomen bij het opmaken van de onboarding pagina's die ik heb gemaakt.

Voor coding standards hebben we ESLint gebruikt om de code consistent te houden. Ik heb zelf een regel toegevoegd die puntkomma's als fout markeert en de bijbehorende errors opgelost. Dit zorgt ervoor dat de code van iedereen op dezelfde manier is opgebouwd, wat het samenwerken en teruglezen makkelijker maakt.

Ik heb dit alles oppervlakkig bekeken en niet heel diep onderzocht, maar het heeft me wel bewust gemaakt van hoe belangrijk het is om hier al vroeg in een project afspraken over te maken. Een volgende keer zou ik dit liever aan het begin vastleggen in plaats van later te moeten bijsturen.
