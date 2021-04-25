## Progressive Enhancement
> Wat is Progressive Enhancement?

Progressive enhancement is een principe in webontwikkeling dat moderne technologieën laat werken op oudere versies van websites en webapplicaties. Hierdoor kunnen technologieën van nu werken op veel oudere versies. De core hiervan is web page content first. 

Het belangrijke hiervan is dat het iedereen toegang geeft tot de basis content en functionaliteiten van een webpagina. Ongeacht welke browser of internet connectie je gebruikt. Daarnaast hoe nieuwer, beter of sneller de browser of connectie is, zorgt ervoor dat de webpagina visueler wordt. 

In een notendop, het geeft ons een basisgebruikerservaring en compatibiliteit tussen browsers om stabiliteit te garanderen.


***


# Chapter 4: Data Structures: Object and Arrays
### Arrays
Met arrays kan je meerdere waarde opslaan. Met een string kan dit niet. Door het in een array te zetten hoef je het niet te converteren. Het eerste index van een array is 0. Het is op te halen met 
```
listOfNumbers[0]
```
Zo kan een array er bijvoorbeeld uit zien
```
let listOfNumbers = [2, 3, 5, 7, 11];
console.log(listOfNumbers[2]);
// → 5
console.log(listOfNumbers[0]);
// → 2
```

### Properties
Dit zijn twee voorbeelden van properties
```
myString.length
Math.max
```
Length is voor de lengte van de value en Max staat voor maximum van de value.
Bijna alle JavaScript values hebben properties, behalve "null" en "undefined".

De twee meest voorkomende manieren om toegang tot een property te krijgen zijn value.x of value[x] (punt of bracket)

.x werkt niet op nummers en ongeldige bindingsnamen, dan moet je ze tussen brackets plaatsen.

Om de lengte van een array te vinden typ je 
```
array.length
```

### Methods
Elke string heeft een toUpperCase & toLowerCase property.

```
let sequence = [1, 2, 3];
sequence.push(4);
sequence.push(5);
console.log(sequence);
// → [1, 2, 3, 4, 5]
console.log(sequence.pop());
// → 5
console.log(sequence);
// → [1, 2, 3, 4]
```

**Push** voegt waarde toe aan het eind, **Pop** verwijderd laatste waarde zoals te zien in het voorbeeld



### Objects
Values van het type "object" zijn willekeurige collecties van properties. Een manier is om accolades te gebruiken
```
let day1 = {
  squirrel: false,
  events: ["work", "touched tree", "pizza", "running"]
  age: 43
};
```
In de accolades is er een lijst van properties die gescheiden zijn door komma's. 

Met de **delete ** operater verwijder je een property uit een object. Met de **in** operator kan je zien of het object een property heeft met die naam.

### JSON
JSON staat voor JavaScript Object Notation. Het wordt gebruikt als data storage en communicatie middel voor het heb. 
Het lijkt hetzelfde als het schrijven van arrays & objects, alleen moeten properties bij JSON met dubbele quotes.
```
{
  "squirrel": false,
  "events": ["work", "touched tree", "pizza", "running"]
}
```
met **JSON.stringify** en **JSON.parse** kan je data naar en van dit formaat converteren.
***

# Chapter 13: JavaScript and the Browser
###
Computer netwerken bestaan sinds de 1950s. Het begon allemaal met een kabel van een naar de andere computer. Maar wat als computers over de hele wereld verbonden waren? Deze visie begon rond 1980. Het resultaat heet het Internet. Een **netwerk protocol** is een stijl van communicatie over een netwerk. Er zijn protocols voor het verzenden van mails en bijvoorbeeld delen van bestanden. Zo is HTTP (Hypertext Transfer Protocol) ook een netwerk protocol. 

### TCP (Transmission Control Protocol)
Een computer moet wachten of luisteren totdat een andere computer er tegen praat. Voor verschillende communicatiemiddelen op een machine, moet elke luisteraar een verschillende port hebben. SMTP protocol is bijv. op port 25. Een andere computer kan dan connectie maken via dat specifieke poort. Het luisterende computer is de **server**. De computer die aan het connecten is, is de **client**

### Het Web
Het "WWW" is een set van protocols en formats dat ons web pagina's laat bezoeken. Om aan het web mee te doen, moet je een machine hebben die luisterd naar port 80, zodat andere computers om documenten kunnen vragen. Elk document heet een **URL** (Uniform Resource Locator). Wanneer je verbinding hebt met het internet krijg je een IP adres. Websites zijn normaal ook IP adressen, maar om het makkelijker te maken zijn het namen.

### HTML (Hypertext Markup Language)
HTML document heeft text, tags, structuur aan text, links, paragraven en headings. Het document begin je met <!doctype html> hierdoor weet de browser dat het moderne HTML is, inplaats van verschillende dialecten van vroeger. HTML is vrij vergevend, als je bijv. de body of head vergeet, kan de browser het nog steeds lezen.

### HTML en Javscript
Met een <script> tag kan je Javascript toevoegen aan een HTML document. Inline JavaScript is niet aangeraden.

### Sandbox
Programma's downloaden kan gevaarlijk zijn. Web browsen limiteert wat JavaScript kan doen, zodat het niet naar bestanden in je computer kunt kijken of aanpassen. Het isoleren van een programming omgeving is **sandboxing**. De betekenis hierachter is het onschadelijk spelen in een zandbak. Het is moeilijk om genoeg informatie vrij te geven om zo wel goede functionaliteiten aan te bieden.

***
# Chapter 14: The Document Object Model
### Document structure
Je kan een HTML docuement zien als een set van boxes in elkaar. Voor elke box, is er een object. Alles bij elkaar heet het Document Object Model. 

### Trees
Een datastructuur is een "tree" wanneer het een takken structuur bezit en een goed gedefinieerde "root" heeft. Bomen komen vaak terug in computer science. Het structuur van een document bestaat uit HTML tags. Deze kunnen "child nodes" hebben. Een voorbeeld hiervan is docuement.body. Soms kunnen deze kinderen hebben zoals stukjes text of comment nodes. 

Elke DOM node object heeft een nodeType property. Deze heeft een code (nummer) dat aangeeft welke type node het is. Eleemnten hebben code 1 ook wel (Node.TEXT_NODE). Comments hebben code 8 ook wel (Node.COMMENT_NODE).

### Finding Elements
Het is niet handing om bijvoorbeeld te zeggen pak de second child van de 6e child van de document body. Het is handiger om te zeggen, pak de eerste link in het docuement. Dit kan bijvoorbeeld zo 
```
let link = document.body.getElementsByTagName("a")[0];
console.log(link.href);
```
Alle element nodes hebben een getElementsByTagName methodem deze haalt alle elementel op met het tag naam die hieronder staan. 

Als je een specifieke single node wilt ophalen, geef je het een ID attribute en gebruik je document.getElementById.

### Query Selectors
Met de querySelectorAll methode krijg je een NodeList terug met alle elementen die hier mee matchen. 

### Samenvatting
De amnier waarop een document wordt weergeven, kan beinvloed worden door opmaak. Zowel door stijlen aan knooppunten te koppelen en regels te definiëren. Er zijn veel verschillende style properties zoals kleur of weergave. JavaScript kan de stijl van een element rechtstreekcs manipuleren via de style property. 



***

## Scope
> Wat is Scope?

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Praesent pretium suscipit velit. Ut urna massa, sodales a sollicitudin quis, elementum vitae purus. Suspendisse ultrices ligula nunc. Nulla interdum commodo quam, vel maximus nibh placerat id. Proin a nisl


## Closure
> Wat is Closure?

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Praesent pretium suscipit velit. Ut urna massa, sodales a sollicitudin quis, elementum vitae purus. Suspendisse ultrices ligula nunc. Nulla interdum commodo quam, vel maximus nibh placerat id. Proin a nisl


## Hoisting
> Wat is Hoisting?

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Praesent pretium suscipit velit. Ut urna massa, sodales a sollicitudin quis, elementum vitae purus. Suspendisse ultrices ligula nunc. Nulla interdum commodo quam, vel maximus nibh placerat id. Proin a nisl

## APA

* Wikipedia contributors. (2021, 8 februari). Progressive enhancement. Wikipedia. https://en.wikipedia.org/wiki/Progressive_enhancement#:%7E:text=Progressive%20enhancement%20is%20a%20strategy,Internet%20connection%20of%20the%20user.

* Progressive Enhancement: What It Is, And How To Use It? (2009, 22 april). Smashing Magazine. https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/

* Ontwikkelen met progressive enhancement · Fronteers. (2015, 18 mei). Fronteers.nl. https://fronteers.nl/blog/2015/05/ontwikkelen-met-progressive-enhancement





