## Rapport, post-mortem
Rapporten för det här arbetet ska vara i en post-mortem form. Fokus ligger på att identifiera dina erfarenheter av arbetet, de kan vara positiva eller negativa men du ska analysera hur du arbetar med dessa så att de kan undvikas eller upprepas. Du behöver alltså skriva mer än att X gick bra och Y gick dåligt. Rapporten ska innehålla följande delar.

### Titel
### Inledning
Här beskriver du kortfattat arbetets syfte/mål, arbetssätt, genomförande.
Vad är det för något du ska utveckla, berätta om din inspiration och ideer.
### Bakgrund
Här beskriver du den teknik du har använt och motiverar detta.
Berätta om ditt planeringsarbete.
Redovisa din planering och dess delar.
Tester och feedback arbete.
### Positiva erfarenheter
Här beskriver du vad som har gått bra i ditt projekt och analyserar varför.
### Negativa erfarenheter
Här beskriver du det som du anser har gått mindre bra med ditt projekt och analyserar hur du kan undvika detta i framtida projekt.
### Sammanfattning
Här redovisar du dina slutsatser, erfarenheter och lärdomar. Reflektera över din produkt och dess/dina utvecklingsmöjligheter.
Vad kan vidareutvecklas och finns det utrymme att bygga vidare på projektet.



## Post mortem

Syftet med denna uppgift var att skapa ett java program som kunde vissa upp en databas med ett grafiskt gränssnitt. Projektet skulle innehålla planering, objektorienterad kod, ett grafiskt gränssnitt med databas och denna post mortem. Min kod är skapade för att komma åt en lokal databas med PHP och java, denna information ska sedans presenteras via ett GUI som skapas med MVC metoden. 

Koden är skriven i Java och använder Java SQL för att komma åt databasen, koden hämtar den första story_id:n och använder sedan de target_id som finns för den id:n. Programmet ger tar sedan namnen för dessa target_id:n och presenterar de som val för användaren. Koden i sin bas använder sig av terminalen för att visa alternativ och själva historian. Koden använder sig av MVC principen som delar upp koden i 4 olika klasser. Detta görs för att enklare kunna testa och skapa nya metoder och funktioner då alla delar kan testas individuellt. Mitt planeringsarbete var väldigt kort då jag inte riktig visste hur MVC komponenten skulle skapas. Det som behövdes göras var själva GUI:et och en förbättrad databas med mer val. Därför ingick en undersökning om hur MVC fungerar och hur det tillämpas. Efter detta skrev jag en kort planering i Readme.md. Koden fungerar helt okej utan MVC komponenterna men uppdrawget blev att få de att fungera.

Det som har gått bra i arbetet är att skapa och förstå MVC kopplingar i relation till ett förexisterande program. Koden behövs anpassas till ett annat sätt att programmera vilket i slutändan hjälper till att skapa en kod som enklare uppfyller samma mål. Att skapa denna kod gjorde det enklare att navigera koden dessutom blev det enklare att lära sig.

Det som har gått mindre bra är att skapa den koden jag hade i huvudet, koden blev inte riktigt klar då jag fastnade med MVC detta ledde också till att databasen inte blev något mer utvecklad då det var det sista som skulle göras. Jag fastnade på att skapa själva GUI:et och det som blev klart fungerade inte utan andra delar av koden. 

Slutgiltig så är koden inte klar men de lärdomar som har lagts hos mig till är mycket välkomna. Det finns många utvecklingsmöjligheter speciellt då koden är så modulär och kan enkelt rymma mer kod. Huvudfokus borde ligga på att fixa gui och MVC så att koden då finns uppdelad och i en status där den fungerar. Även om det var klart så kan koden förbättras via förenklade/förbättrade sql kommandon och en större databas. Jag har lärt mig att organisera och skriva kod i en mer objekt orienterad miljö och hur olika delar hänger ihop när de befinner sig i olika metoder. 