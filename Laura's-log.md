# Reisgenootjes 

## 1. Oriënteren en begrijpen
### Producteisen & Oplossingen
Week 4: Samen met het team hebben we nog een keer gekeken naar het programma van eisen omdat we als feedback kregen dat we het iets haalbaarder voor ons zelf moesten maken. Iedereen heeft 1 van de must-haves feature gekozen om te gaan uitwerken en de rest hebben we later nog opgenomen als er tijd was. 
De rest is toegelicht in het volgende hoofdstuk

### Technische analyse 
#### **Pull Requests:** 
Een samenwerkingsomgeving waar je aanpassingen in van branch kan beoordelen.  
Feedback geven kan op 3 manieren: Comment, Approve of Request Changes
#### **Branches**
Het maken van branches met een specifieke naam om aan een bepaald onderdeel te werken is erg belangrijk, zo raak je niet de weg kwijt als je bijvoorbeeld na het weekend weer terug komt naar je code. Ook is dit heel fijn voor je teamleden zodat ze goed kunnen zien wat er toegevoegd is aan de main. Op het begin heb ik wel nog even gestruggeld met de branches. Bijvoorbeeld na het mergen dat ik vergeet om weer een nieuwe te maken waardoor ik aanpassingen in de main aan het maken ben, dit is een aantal keer gebeurd maar gelukkig was er toen niks aan de hand omdat ik het al snel zag. Ook is het even wennen dat iedereen in een andere branche versie werkt, als een teamgenootje hulp nodig heeft met een ondedeel en in een oudere branche werkt dan jij dan heb je soms niet door dat je teamgenootje stukjes code mist waardoor het bijvoorbeeld niet werkt bij hun. 

#### **MongoDB en .env**
We hebben een MongoDB en een .env gemaakt. 
MongoDB is een database waar je makkelijk gegevens kan opslaan. Dit word op deze manier ingevuld: { field: 'value' }
We hebben dit gebruikt voor onze users en posts van de users.

|Database |
|------------------------|
|<img width="629" height="286" alt="image" src="https://github.com/user-attachments/assets/daa90ee8-b3b2-4bf9-9a7a-1146173289d6" />|

Als een gebruiker een post maakt word deze automatisch gekoppeld. Dit heb ik gedaan via de _id: user._id, . Deze word opgeslagen per user en toegevoegd aan de post met: userId: new ObjectId(req.session.user._id). Hierdoor kunnen we later weer de posts op de juiste profielen tonen en kunnen andere users zich aanmelden bij een post als die niet door hun gemaakt is!
|Gebruik user ID |
|------------------------|
|<img width="515" height="337" alt="image" src="https://github.com/user-attachments/assets/99f03f14-1065-46e8-867e-73527860d547" />|
 
In het .env bestand staan alle gegevens in die nodig zijn om de database te laten werken, maar niet gepubliceerd mogen worden op Github zodat buitenstaanders niet belangrijke info hier uit kunnen halen. Zo word onze creatie niet gehacked!

#### **express-session**
Express zelf kan sessies beheren via express-session. Dessies worden dan in het RAM-geheugen van je server opgeslagen. Hier zitten een paar nadelen aan: Als je server herstart zijn alle users uitgelogd, Geheugen raakt vol bij veel gebruikers, Minder geschikt voor productie. Dit kan je dus gebruiken als je meer in de testfase zit voor een kleine site en geen echte gebruikers hebt.

#### **Mongostore**
Dit is een npm package je samen met Express gebruikt om gebruikerssessies in MongoDB op te slaan. We hadden wat problemen met het testen van onze app na het maken van accounts met sessions. Het probleem was dat als we te lang op een pagina bleven en daarna naar een andere pagina wilde gaan of als de server herstart werd we elke keer opnieuw moesten inloggen. Ik heb onderzoek gedaan of er iets was wat dit oploste. Ik kwam op connect mongo, dit slaat de sessions op in onze database waardoor de sessie blijft bestaan als je door de site heengaat. Hierdoor hoef je niet steeds uit de server de sessie op tehalen. Normaal gesproken bewaart Express sessies in tijdelijk geheugen. Met MongoStore blijven sessies bestaan na server restart waardoor je je gebruikers ingelogd kan houden.
|Mongostore |
|------------------------|
|<img width="381" height="214" alt="image" src="https://github.com/user-attachments/assets/67b88e05-e03e-4eac-a709-e162b11736f1" />|


#### **API**
Wij hebben in ons programma geen API gebruikt. Maar ik was wle benieuwd hoe dit werkt. Daarom heb ik simpel onderzoek gedaan naar een weer api. Het werkt als volgt: Als ik een weer api gebruik dan vraagt de app via een API: “Wat is het weer in Amsterdam?” De server stuurt data terug (temperatuur, regen, etc.) De app laat dat zien. Het haalt dus informatie uit een bestaande database van een ander die dit aanbied. Dit is handig als je veel data nodig hebt en iemand anders al een database hiervoor heeft gemaakt. Dit scheelt veel werk. Hoe werkt dit met code: Fetch roept een web-api aan. Omdat het vaak traag is gebruik je een asynchrone functie. 
- async function --> maakt de functie asynchroon
- await fetch(...) --> wacht tot de API reageert
- await response.json() --> wacht tot de data is omgezet

|API voorbeeld |
|------------------------|
|<img width="784" height="451" alt="API" src="https://github.com/user-attachments/assets/f6d232c7-c51a-41a5-b0e6-56c91cbfbf9c" />|


#### **Multer**
2 belangrijke dingen die je moet toevoegen aan je form waarin je een img wilt uploaden zijn: enctype="multipart/form-data" en type="file"
In de server sla een file op met upload.single('naam') & multer vult in req.file(filename). In de database sla je alleen de bestandsnaam op. 
Ik heb multer gekoppeld op deze manier. Ik probeerde het eerst met de code van de slides op dlo maar dit werkte niet, de bestanden werden opgeslagen als tekst en niet als een file. Dit heb ik opgelost met een simpele vraag aan ai hoe ik het wel goed kon koppelen. 
|Multer database koppelen |
|------------------------|
|<img width="369" height="194" alt="image" src="https://github.com/user-attachments/assets/c1cd3feb-968b-4f93-892d-79b477e16cd7" />|

Je moet in je html enctype="multipart/form-data" toevoegen aan je form om een of meerdere img te kunnen uploaden.


|Single img |
|------------------------|
|<img width="772" height="140" alt="image" src="https://github.com/user-attachments/assets/74aec183-f39e-4b25-902a-ed73dbcce39c" />|
|1. upload.single() + req.file|
|const profileImg = req.file ? req.file.filename : null|
|Alle variabelen krijgen dan hetzelfde bestand, dit werkt voor een image.|

|Multiple img |
|------------------------|
|<img width="663" height="282" alt="image" src="https://github.com/user-attachments/assets/bf53e591-7f51-48e4-9381-bbc43a3eba01" />|
|2. upload.array() / upload.fields() + req.files|
|const profileImg = req.files['profileImg'] ? req.files['profileImg'][0].filename : null|
|Elk veld heeft zijn eigen bestand, dit werkt voor meerdere images.|

In onze forms hebben we meerdere img's nodig, dit doe je op een andere manier, dit was uitzoeken maar nu weet ik het verschil:
Ik heb dit gebruikt bij het maken van een reis post, de gebruiker kan een coverfoto toevoegen en een optionele route foto. 
|voorbeeld|
|------------------------|
|<img width="537" height="42" alt="image" src="https://github.com/user-attachments/assets/fcad31cd-aa2b-435c-b745-a996512d8c9d" />| 
|<img width="337" height="74" alt="coverimg" src="https://github.com/user-attachments/assets/9db59eb6-0016-46c3-9eaf-6e1878759ef8" />|


## 2. Conceptualiseren & verbeelden
Samen met ons hele team hebben we flink zitten brainstormen over wat voor concept we wilden gaan uitwerken. 
We hadden 3 onderwerpen die ons allemaal wel aanspraken, reizen, gamen en sport. Voor elk van deze onderwerpen hadden we een simpel concept bedacht. Na wat overleg waren we er al snel mee eens dat we voor onze eerste keuze van reizen gingen omdat dit ons allemaal het leukste leek.
Vanaf daar kwamen we al snel op het reisgenootje idee. We hebben ons concept verduidelijkt en definitief gemaakt doormiddel van Job stories en Programma van Eisen. We hebben nagedacht over wat het doel is van de user en welke functies hiervoor nodig zijn om bij het doel te komen. 
|Jobstories |
|------------------------|
|<img width="1002" height="705" alt="image" src="https://github.com/user-attachments/assets/f91284f7-4d4e-4e50-a41c-7d804c03d335" />|
|programma van Eisen |
|<img width="305" height="405" alt="Programma van eisen" src="https://github.com/user-attachments/assets/62f3021c-ca27-4ed8-8ce9-980a9ccdd1b2" />|

Omdat je tijdens het brainstormen enorm veel ideeen hebt en je niet alle tijd van de wereld hebt om het volledig uit te werken hebt is het belangrijk dat je deze organiseerd op belangrijkheid. 
Daarom hebben we de moscowmethode toegepast op ons programma van eisen. We nog onderverdeeld in Musthave, Shouldhave en Couldhave. Hierdoor hebben we de schermen die we nodig hebben voor de belangrijkste punten duidelijk om uit te gaan werken. 

Ik vind dit een van de fijnste manieren om duidelijk te krijgen wat nou de eisen voor het product zijn. Hierdoor kom je snel tot een concreet concept met belangrijke en minder belangrijke functies. Dit is een goede manier om het begin van de productie soepel te laten verlopen. Deze manier van jobstories, programma van eisen en moscow methode hebben we eerder tijdens de studie geleerd en gebruik ik nu ook voor mijn eigen projecten dus dit is zeker iets van ik voortaan blijf doen. 


## 3. Prototypen & uitwerken
Mijn taak voor ons project is het uitwerken van de discovery pagina en de reis aanmaken. Hier heb ik een aantal pagina's voor gemaakt
|**discovery pagina** ||
|------------|------|
|<img width="557" height="821" alt="discoverypagina" src="https://github.com/user-attachments/assets/e6b14463-f14c-47f0-b967-1ff6984e6901" /> | <img width="495" height="305" alt="image" src="https://github.com/user-attachments/assets/f872a525-5f91-4d27-b247-1ec0533deb8d" />|
Hier zie je alle reizen die zijn aangemaakt door gebruikers. Deze kunnen gefilterd worden via Annabel's filter functie. Als je op een reis klikt kom je op de detailpagina.|


|**Reis aanmaken**||
|------------|------|
|<img width="555" height="822" alt="image" src="https://github.com/user-attachments/assets/4889a0a8-dd75-4a1c-8941-f980c202d0a6" /> | <img width="475" height="775" alt="image" src="https://github.com/user-attachments/assets/5511a53c-4bf3-4df9-8034-88307b4400bc" />|
|Klik op de plus knop en je maakt een nieuwe post. Hier kan een user een reis toevoegen als die ingelogd is, dit word gechecked in de code. 
<img width="356" height="16" alt="image" src="https://github.com/user-attachments/assets/bd6706a5-5d8a-4d06-9eb8-89aa658ae828" />|
|<img width="555" height="336" alt="image" src="https://github.com/user-attachments/assets/6bcf6784-648c-48e2-8102-ddce5f267561" /> |Deze reis word aangemaakt met een form. De data word opgeslagen in de database samen met de userID van de gebruiker die op dat moment is ingelogd. Hierdoor kunnen we de reizen koppelen aan de profielen. Dit was wel leuk om uit te zoeken omdat hier het gebruik van sessions belangrijk was. Eerder bij 1. MongoDB heb ik uitgelegd hoe de user aan de post gekoppeld word.|

Week 4: Roos was deze week bezig met het registreren van een user, hier liepen we beide tegen hetzelfde probleem aan met ons ontwerp. We wilden beide een form dat over meerdere pagina's loopt. Dit konden we op meerdere manieren oplossen maar door de feedback van ivo kwamen we tot de conclusie dat we een multi-step form konden gebruiken. Omdat we dit beide nodig hadden hebben we een form.css en form.js aangemaakt zodat we het allebei kunnen gebruiken. Ik heb het uitgewerkt met de hulp van ai code omdat ik zelf echt niet wist hoe dit opgelost kon worden. Hoe het inelkaar zit is doormiddel van steps, de volgende word getoond als je op de 'volgende' knop klikt en je kan weer terug met 'vorige' de data word opgeslagen en pas verstuurd naar de database als je op de input send klikt.

|**Detailpagina**||
|------------|------|
| <img width="363" height="820" alt="image" src="https://github.com/user-attachments/assets/302c89b0-7fba-46c4-a7eb-33ae694f4d32" /> | <img width="410" height="404" alt="image" src="https://github.com/user-attachments/assets/faa8c567-f4e5-4f1c-871a-ee1ddf38b2bf" /> |
| Als je op een reis klikt word de /post/:id pagina ingeladen. Hier word alle data ingvuld die bij de id horen! |

|**Join reis** ||
|------------|------|
|Een gebruiker kan zich aanmelden voor een reis via een "Join reis" knop op de postpagina. De knop is alleen zichtbaar als de gebruiker is ingelogd en niet de maker van de reis is. Ook verdwijnt de knop als de reis al vol zit. Dit word berekend met de gegevens die de maker in het form heeft bepaald zoals de aantal personen toegestaan. |
| <img width="818" height="440" alt="image" src="https://github.com/user-attachments/assets/8bbed1e2-f306-4adf-b444-238fc75821f2" /> | <img width="454" height="808" alt="image" src="https://github.com/user-attachments/assets/082249fa-aa0b-4ca8-b135-963c47acf52b" /> |
| Je kan de reis alleen maar joinen als je voldoet aan de eisen van de reismaker. Dit is opgeslagen in de database dus met het joinen moest dit gechecked worden. Je gender en age moet voldoen aan wat in de database staat. Dit was redelijk makkelijk om te doen met vergelijkingen van de user.gender en de post.gender die opgeslagen zijn. | 
| <img width="464" height="157" alt="image" src="https://github.com/user-attachments/assets/bbf007d9-6453-42b1-99a3-5e13b562cbde" />| Als je niet voldoet aan de eisen krijg je een melding|

Na het maken van deze functie kreeg ik tijdens de gebruikerstest nog wat feedback dat het nog niet helemaal fijn werk. "Als ik op join klik dan moet ik de pagina refreshen omdat de user niet meteen word toegevoegd aan het rijtje van medereizigers.' Dit zou ik willen uitzoeken als ik wat meer tijd had want ik denk dat het niet zo heel ingewikkeld zou moeten zijn om op te lossen en het neemt toch wel een beetje van de gebruikerservaring weg

Tijdens het maken van de detailpagina had ik een stukje toegevoegd voor de medereizigers en een card van de post maker, het leek me dan ook leuk en handig dat je naar het profiel van deze personen kan. Deze pagina was nog niet uitgewerkt dus die heb ik op me genomen. Ik dacht dat dit wel makkelijk ging omdat ik inprincipe hetzelfde moest doen als dat ik al gedaan had met post/:id maar ik liep toch tegen een paar problemen aan tijdens het schrijven van de code.
- Je werd alsnog gestuurd naar je eigen profiel
- De gebruikers id werd wel goed opgehaald maar de content van de pagina werd ingevuld als de ingelogde user
- Je eigen profiel werd niet meer gevonden
- Door andere namen in de database werd het moeilijk met koppelen

Maar na flink struggelen met de code heb ik het toch kunnen oplossen. De   app.get('/profile/:id' heb ik boven de app.get('/profile' gezet zodat de :id als eerst werd ingeladen ipv je eigen pagina. De goede gebruiker ophalen door const profileUser = await users.findOne({ _id: toObjectId(req.params.id) }). <%= profile.name %> algemeen maken ipv <%= user.name %>. Hierdoor kon de juiste content inladen met de opgebragede profile id in de database. Door deze extra pagina nog te maken heb ik toch nog behoorlijk veel geleerd omdat ik veel verschillende dingen heb geprobeerd!


## 4. Evalueren
### Zelfreflectie
Zelfreflectie
Ik vind mijn deel uitwerken erg leuk omdat het een wat complexer deel is met veel verschillende stukjes. Ik heb dit ook onderverdeeld en ga per keer weer werken aan een nieuw stukje, dit werkt voor mij zodat de code overzichtelijk blijft en ik geen dingen opnieuw en door elkaar ga doen. Ik vind werken in een team af en toe nog wel lastig omdat ik hou van alles zelf doen. Ik vind het met code af en toe ook lastig te begrijpen wat de ander nou heeft gemaakt en hoe het werkt. Werken in een team kost dus wel extra moeite voor mij om het geheel van de code te snappen en hoe ver we in de functies van het project zijn. Maar gelukkig gaat dat met dit team wel prima, dit leg ik verder uit bij samen ontwerpen. Als feedback had ik aanwezigheid gekregen als tip maar hier ben ik van mening dat als ik goed weet wat ik uit moet werken en daar geen hulp bij nodig heb dat aanwezigheid niet altijd belangrijk is. Ik was tijdens dit project natuurlijk ook altijd online beschikbaar en vaak hebben we ook samen de beslissing genomen om niet naar de les te gaan. We hadden dagen waarop we bepaalde dingen wilde bespreken, dit hadden we meer gestructureerd en duidelijk moeten afspreken omdat project dan toch soepeler verloopt als iedereen weet waar die aan toe is.

Ik vind dat ik dit project enorm veel heb geleerd en heel veel verschillende dingen heb uitgewerkt. Ik heb gemerkt in eerdere projecten dat ik zelf graag wil dat alles helemaal goed is en dat ik zelf de leiding neem, dat heb ik nu wat meer proberen los te laten maar aan het einde heb ik gemerkt dat ik uiteindlijk toch nog veel heb gedaan (natuurlijk ook nodig voor mijn uitgekozen feature!) Ik ben zeker blij met mijn eindresultaat.

### Feedbacksessies & Vragen
**Week 4** 
Van Ivo kregen te horen dat we al lekker bezig waren. We hebben ons kanban bord laten zien en vertelt waar iedereen mee bezig was. 

**Week 5** 
Onze samenwerking verloopt goed, iedereen is lekker bezig met zijn eigen onderdeel en als er vragen zijn helpen we elkaar hierbij. 
We kregen als tip van Ivo Dat we onze commit-message wat kunnen verduidelijken en een beschrijving toevoegen in Github, hierdoor blijft het overzichtelijk wat er bij elke push gedaan is. 

** Week 6 ** 
Ik liep een beetje vast met het uitzoeken van Multer, Sonja heeft in de les nog een keer de theorie opnieuw uitgelegd en dat was wel fijn om weer even opnieuw te snappen hoe het werkt. Ik had eerst geprobeerd met de code van dlo maar hier kwamen problemen, dit heb ik opgelost met ai. Later in de les heb ik Sonja gevraagd of deze code wel kloppend was en ik kreeg een goedkeuring!

In de wekelijkse feedback gesprekken met Ivo kwam deze week naar voren dat we in onze wiki's de onderzoeken en keuzes nog iets beter kunnen onderbouwen. Ook kwamen we erachter dat er ondertussen wel aan aantal aandachtspuntjes zijn over onze afspraken dus hebben we een aantal nieuwe gemaakt.

_Nieuwe afspraken_
Op het begin was het een beetje zelf nog kijken hoe alles werkt en maakte het nog niet heel erg uit als niet alles perfect volgens de afspraken verloopt. Maar richting het einde van het project kwamen hier wel problemen en irritaties bij kijken. Daarom hebben we een in een groepsoverleg nog een paar extra afspraken gemaakt waar we ons echt aan gaan houden. 
1. Als je code nog niet klopt en/of je wilt iets testen maak dan een merge request aan om Main op te halen naar jouw branch, niet andersom. Anders komen er fouten. 
2. Vraag iemand voor een review voordat je merged.
Let op deze dingen als je reviewt:
•⁠  ⁠Geen puntkomma's
•⁠  ⁠Goede formatting
•⁠  ⁠Geen dubbele posts en gets
•⁠  ⁠Juiste closing
•⁠  ⁠Andere afspraken

Dit zijn nu wel goede afspraken omdat het project echt complex word met zo veel code van verschillende personen!

Na de feedback van Ivo over de pull requests kwamen we er al snel achter dat het heel handig is als andere mensen je code nog even nakijkt. Zo voorkom je fouten en kan de rest van het team beter zien waar je mee bezig bent en wat je gemaakt hebt. Ik heb wat voorbeelden toegevoegd bij 6. Professioneel ontwerpen


We hebben elkaar allemaal een tip en top gegeven in de laatste week van het project, dit is wat ik heb ontvangen van mijn teamgenoten:
| Teamlid |tip | Top|
|----------|--------|------|
| Roos | Vertel wat je aan het doen bent, zo weten mensen waar je mee bezig bent, in het begin van het project was dit vooral het geval, nu gaat het beter, maar alsnog fijn voor een volgende samenwerking | Lekker veel opgepakt, je gaat makkelijk en snel aan het werk en doet goed je onderdelen. Als je iets niet begrijpt zoek je het gelijk op! |
| Annabel | Het is fijn als je bij de les bent. | Jij stond dit project altijd voor iedereen klaar als iemand een vraag had. Ook als we niet op school waren dan kon ik je altijd appen. Of wanneer je zelf ergens druk mee bezig was dan wilde je nog steeds helpen. |
| Stiene | Miss iets meer zeggen waar je mee bezig bent|e zoekt veel uit en werkt lekker door. Je doet je taakjes en alles is op tijd en goed. |
| Nicha | Aanwezigheid | Je deelt altijd heel goed met de groep ideeën vraagt ook om advies erover. | 

Wat hebben we hier van geleerd? Dat het fijn is als er duidelijker gewerkt word, duidelijke datums waarop iedereen aanwezig is en we samen aan iets werken, feedback geven of overleggen. Op deze datums kan iedereen dan bijvoorbeeld vertellen waaraan gewerkt is en wat af is. 

###**Gebruikerstest**
Ik heb met een vriendin een gebruikerstest gedaan met onze site, ik heb gevraagd of ze een account wilde maken en daar een reisoproep op wilde doen. Dit verliep soepel, ze vond alles duidelijk omdat alle titels een goede context gaven, ze had wel als feedback dat er subtitels toegvoegd konden worden die net wat meer uitleg gaven of voorbeelden gaven, bijvoorbeeld bij de coverfoto en routefoto. Na het maken van een reis vroeg ik of ze een bestaande reis wilde joinen. Dit ging goed maar ze had wel commentaar dat de eisen voor de reis wat duidelijker op de detailpagina konden staan. Ook werd haar img niet meteen aan het lijstje met medereizigers toegevoegd. Dit nam wat weg van de gebruikerservaring. Deze feedback was fijn, hier kunnen we aanpassingen mee maken in het ontwerp voor een volgende keer!

**Pull requests en code reviews**
Wat we gemerkt hebben richting het einde van het project was hoe belangrijk het was om de code reviews en comments te doen met je teamleden. Ook is het fijn om samen te kijken tijdens het mergen zodat alle code erin blijft. Soms bleek er stukken van mijn code weg te zijn omdat een merge niet goed ging. Hier ga ik volgend project zeker wat meer op letten zodat het meer gestructureerd is.

## 5. Samen ontwerpen
Samen werken aan een opdracht is ingewikkeld en dat merk je heel erg als je je code wil mergen. Hier heb ik wel een aantal keer een frustratie van gekregen, maar als je hier samen even naar kijkt dan is alles best snel opgelost.
Pull requests: Dit is een handige manier om gezamelijk aan een project te werken, de code in de main is de complete goedgekeurde code door iedereen. Hierdoor voorkom je fouten of slechte stukken code in de main.  

Samen hebben we natuurlijk veel overlegd over de ontwerpkeuzes waardoor iedereens mening erin verwerkt is. Roos en Stiene hebben de visuele stijl van de main schermen uitgewerkt. Hierdoor is de huisstijl mooi en consistent overgebracht. Zelf heb ik hier en daar nog wat dingetjes aangepast als ik dacht dat het beter uitgewerkt kon worden of als ik later nog een toegevoegde functie had. Bijvoorbeeld de profiel van de maker ook tonen bij de reis post


## 6. Professioneel en georganiseerd ontwerpen
We hebben samen de wiki ingevuld met regels waar we ons aan willen houden tijdens het uitwerken, denk hierbij aan de namen die we gebruiken voor branches, pagina's, classes, Id's enz. Dit was in de werkelijkheid toch iets lastiger om aan te houden dan we dachten. Hierdoor kwamen in de code wel nog foutjes omdat we de ene keer nederlandse titels gebruikt hadden en de andere keer weer engels. Dit is een les voor de volgende keer om hier onszelf strakker aan te houden zodat het toch overzichtelijker blijft en soepeler werkt.

**Backlog planner**
Ook hebben we een planner in github aangemaakt om een duidelijk to-do lijstje voor onszelf bij te houden met de functies die er gemaakt moeten worden en wat de status hiervan is. Dit vind ik zelf wel heel handig omdat ik dan mijn deel in kleine stukjes kan opdelen en hierin kan zetten, zo kan ik zien als ik elke keer een functie binnen mijn deel af heb. Dit geeft me een motiverender gevoel waardoor het project niet zo groot en ingewikkeld lijkt.
|Planner |
|------------------------|
|<img width="1239" height="472" alt="Planner" src="https://github.com/user-attachments/assets/3fa075df-6d04-49ab-bb31-8eaee5f8974c" />|

|Comments en reviews op PullRequests| | |
|-------------------------|-|-|
|<img width="922" height="750" alt="image" src="https://github.com/user-attachments/assets/490ff847-32c1-4701-9249-5651cc64cceb" />|<img width="918" height="719" alt="image" src="https://github.com/user-attachments/assets/19406760-5b6a-4546-99b4-41aacd120523" />|<img width="906" height="576" alt="image" src="https://github.com/user-attachments/assets/804cc7c4-73e4-4a90-8ead-4f7be3792e67" />|

## 7. Vakkundig en onderzoekend ontwerpen
standaarden, performance, toegankelijkheid, coding standards , visuele hiërarchie en consistentie,, user interface principes

**Security**
Roos zorgt voor goede security bij de users.
**Linters**
Annabel heeft gebruik gemaakt van ES LINT in ons project. 



