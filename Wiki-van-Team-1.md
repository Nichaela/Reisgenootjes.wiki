# Welkom op onze Wiki!

We hebben in totaal 9 weken om een werkende website te bouwen die echt te gebruiken is. Op deze pagina staat een samenvatting van wat iedereen deze weken heeft gedaan.

## Week 1

De eerste week van het project heeft de hele klas les gekregen over de back-end wereld en hebben we nog geen groepjes gevormd.

## Week 2

In week twee hebben we nog meer geleerd over de back-end. Aan het einde van de week mochten we groepjes vormen en ideeën bedenken voor ons project. We hebben verschillende ideeën bedacht die je kan terugvinden bij 'het concept'. Uiteindelijk hebben we gekozen voor het concept 'Reisgenootjes'. 

## Week 3

We konden in week drie verder gaan met ons concept, en ook tegelijkertijd nog meer leren over back-end development. We hebben goed nagedacht over:
- voor wie we deze website maken;
- wat de gebruikers nodig hebben en willen;
- aan welke standaarden we moeten denken (zoals veiligheid);
- wie wat gaat doen.

We hebben ook een planning gemaakt in de planner van Github. 

## Week 4 

In week vier begonnen we langzaam met code schrijven, sommigen al wat eerder dan anderen. De ene maakte een set-up voor de server en de ander was bezig met het uitvogelen hoe de database werkte. Iedereen was aan het einde van de week druk bezig met hun eigen taak, zoals: het registreer en inlogsysteem, de matchingpagina, de chatroom, de ontdekpagina en de filters.

## Week 5
Wachwoord vergeten Roos
## Week 6
Standup 16 maart:
| Annabel | Laura | Roos | Stiene | Nicha |To-do|
|---------|-------|------|--------|-------|-----|
|Filter op Discover page|Aan kunnen melden bij een andere user's reis|Dingetjes fixen|Match functie server side|Users dynamisch maken en gebruikers klikbaar maken in chatroom|

### Feedbacksessie 2 met Ivo 19/03/2026
* Wiki ziet er goed uit
* Ziet dat het bijgehouden wordt.
* Met screenshots werken om bewijslast te tonen.
* Meer onderbouwen, voor een hoger cijfer meer technische analyse.

Voorbeeld: "Ik heb dit gedaan. > ik heb drie tools formulieren vergeleken. Zo kwam ik eruit dat Multer de beste match was. Vervolgens heb ik deze tutorial gevolgd. etc."
* Onderzoek doen naar wat je doet, vertel over socket bv. Als je een filmpje hebt gekeken vertel dan erover. 
* Op het einde duiken in o.a. coding standards toegankelijkheid etc. op basis van competentie 7.
* Bv. professioneel ontwerpen competentie moet je in de wiki laten zien dat je samen bent gekomen, bv de issues in projects
* Voortaan elkaars pull requests reviewen!

## Week 7
Standup 24 maart:
| Annabel | Laura | Roos | Stiene | Nicha |To-do|
|---------|-------|------|--------|-------|-----|
|Filter van match pagina|De reis joinen optimaliseren --> meer naar de eisen kijken en afbeeldingen|Wachtwoorden moeten nog overeen komen|De afbeeldingen van de mensen erin zetten|Matches zie in je chatroom|Log-out knop toevoegen op profiel|
| | |Style nog bijwerken|Knoppen uit elkaar halen|Styling van de chat| |

Roos en Nicha door de code gaan om te evalueren wat er nog gedaan moet worden, kleine puntjes die missen.

- **Welkom page:** motiverende tekst, bottom-nav uithalen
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

Coding standards nagaan:
We doen alles in het Engels
Namen van variabelen en functies camel case - ditIsCamelCase
CSS classes kebab case - dit-is-kebab-case
File namen met kebab case - dit-is-kebab-case???
Commentaar: boven is algemenere uitleg over het stukje code, ernaast is een genuanceerde uitleg over het stukje code.
Arrow functions waar kan
Geen puntkomma's ;
1 witregel tussen de code, 5 witregels als het ergens anders over gaat
Minimaal 2 reviews voor merging
Hoe gitmessages opstellen? komt later
Hoe heten de branchnames: letterlijk wat je aan het doen bent (login of zoeken)
Bij reviewen van merge requests:


en:

Beroepstaken: Ontwerpt volgens professionele standaarden zoals WCAG-richtlijnen, technische specificaties en visuele hiërarchie en consistentie, en integreert deze correct in het eindproduct.
Bewijslast: Performance, security, toegankelijkheid, coding standards, linters, visuele hiërarchie en consistentie, user interface principe


