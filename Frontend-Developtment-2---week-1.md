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





