## Passport
![Passport logo](https://i.imgur.com/8q6Q8iD.png)

Passport is authenticatie-middleware voor Node.js. Passport is flexibel en modulair en kan worden toegevoegd aan elke op Express gebaseerde web toepassing. Een uitgebreide set strategieën ondersteunt authenticatie met een gebruikersnaam en wachtwoord, Facebook, Twitter en meerdere social media platforms. Er zijn in totaal 520 strategieën waar gebruik van gemaakt kan worden. [Hier](http://www.passportjs.org/packages/) zijn al deze strategieën te vinden. 

## Flash
De flash module node node.js geven developers toestemming een bericht te sturen wanneer een gebruiker "geredirect" wordt naar een gespecificeerde webpagina. Een voorbeeld hiervan is wanneer een gebruiker in of uitlogt op haar account, er een bericht "geflashed" wordt, dat aangeeft of de authenticatie succesvol gelukt is. 

## Session
Wanneer je de gegevens van een gebruiker beheert, wil je zijn gegevens behouden, zodat elke gebruiker een unieke ervaring kan krijgen. Sessions slaan data van de gebruiker op bij het openen en browsen in applicaties. Een voorbeeld hiervan is wanneer je ingelogd bent op een website, hoe wordt deze data dan opgeslagen? dat kan door express-session. 

Data wordt opgeslagen via een cookies. Cookies zijn ongeveer 4KB in data, en daarom is het geen goed idee om veel data op te slaan via express-session doordat de applicatie erg sloom kan worden, en als de encryptie gevonden wordt door een gebruiker, heeft deze gebruiker toegang tot alle data.

Wanneer u de gegevens van een gebruiker beheert, wilt u zijn gegevens behouden, zodat u elke gebruiker een unieke ervaring kunt geven. Dit is een van de laatste concepten die u zou moeten begrijpen voordat u een volledige applicatie bouwt.

## Bronnen
Passport. (z.d.). Passport. Geraadpleegd op 18 mei 2021, van http://www.passportjs.org/

How to Display Flash Messages using connect-flash Module in Node.js ? (z.d.). GeeksforGeeks. Geraadpleegd op 18 mei 2021, van https://www.geeksforgeeks.org/how-to-display-flash-messages-using-connect-flash-module-in-node-js/

The Basics of Express Sessions and Why To Use it. - Ali Alhaddad. (z.d.). Medium. Geraadpleegd op 19 mei 2021, van https://alialhaddad.medium.com/the-basics-of-express-sessions-and-why-to-use-it-4acf0b0cbaf1