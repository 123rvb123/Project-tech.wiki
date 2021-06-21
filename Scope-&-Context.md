## Scope
Een belangrijk idee in programming is "scope". Scope definieert waar variabelen kunnen worden geopend of waarnaar kan worden verwezen. Sommige variabelen kunnen van overal geopend worden, andere variabelen wellicht alleen in een bepaalde specifieke context. 

**Analogie**

Je kan scope zien als het uizicht dat je hebt op de hemel. Iedereen die op de aarde leeft, is in de **global scope** van de sterren. De sterren zijn globaal te zien, maar als je in een stad leeft zie je misschien de rivieren of skyline. De rivier en de skyline zijn alleen te zien in de **local scope** in je stad, maar je kan nog steeds de sterren globaal zien. 

![Nightsky](https://i.imgur.com/Foric6P.png)

Er zijn 2 type scopes:
* _Global variables_ zijn die gedeclareerd buiten een blok
* _Local variables_ zijn die gedeclareerd in een blok

In het voorbeeld hieronder, maken we een global variable.
```
// Initialize a global variable
var creature = "wolf";
```

Variabelen kunnen opnieuw worden toegewezen. Met behulp van een local scope kunnen we nieuwe variabelen maken met dezelfde naam als een variabele in een buitenste bereik zonder de oorspronkelijke waarde te wijzigen of opnieuw toe te wijzen.

In het onderstaande voorbeeld maken we een global species variable. Binnen de functie is een local variable met dezelfde naam. Door ze naar de console te sturen, kunnen we zien hoe de waarde van de variabele verschilt, afhankelijk van het bereik, en de oorspronkelijke waarde wordt niet gewijzigd.

```
// Initialize a global variable
var species = "human";

function transform() {
  // Initialize a local, function-scoped variable
  var species = "werewolf";
  console.log(species);
}

// Log the global and local variable
console.log(species);
transform();
console.log(species);
```
```
**Output**
human
werewolf
human
```
In dit voorbeeld is de local variable functiegericht. Variabelen die zijn gedeclareerd met het var-sleutelwoord, zijn altijd function-scoped, wat betekent dat ze functies herkennen als een afzonderlijk bereik. Deze variabele met een lokaal bereik is daarom niet toegankelijk vanuit de global scope.

De nieuwe let en const zijn echter block-scoped. Dit betekent dat er een nieuwe, local scope wordt gemaakt van elk soort blok, inclusief functieblokken, if-instructies en for- en while-loops.

Hieronder is het verschil te zien tussen function en block-scoped variabelen. Hieronder wordt een nieuwe variabele in een if-block toegewezen met let.

```
var fullMoon = true;

// Initialize a global variable
let species = "human";

if (fullMoon) {
  // Initialize a block-scoped variable
  let species = "werewolf";
  console.log(`It is a full moon. Lupin is currently a ${species}.`);
}

console.log(`It is not a full moon. Lupin is currently a ${species}.`);
```
```
**Output**
It is a full moon. Lupin is currently a werewolf.
It is not a full moon. Lupin is currently a human.
```

In dit voorbeeld heeft de variabele species een waarde globally (human) en een andere waarde locally (werewolf). Als we var zouden gebruiken, zou er een ander resultaat zijn.
```
// Use var to initialize a variable
var species = "human";

if (fullMoon) {
  // Attempt to create a new variable in a block
  var species = "werewolf";
  console.log(`It is a full moon. Lupin is currently a ${species}.`);
}

console.log(`It is not a full moon. Lupin is currently a ${species}.`);
```
```
**Output**
It is a full moon. Lupin is currently a werewolf.
It is not a full moon. Lupin is currently a werewolf.
```

In het resultaat van dit voorbeeld eindigen zowel de global variable als de variabele met het bereik van het blok met dezelfde waarde, werewolf. Dit komt omdat in plaats van een nieuwe local variable te maken met var, je dezelfde variabele opnieuw toewijst in hetzelfde bereik. var herkent niet of het deel uitmaakt van een ander, nieuw bereik. Het wordt over het algemeen aanbevolen dat u variabelen declareert die een block-scoped hebben, omdat ze code produceren die minder waarschijnlijk onbedoeld variabele waarden overschrijft.









***



## Context
Context kan worden gedefinieerd als alle relevante informatie die een ontwikkelaar nodig heeft om een taak te voltooien. Context bevat informatie uit verschillende bronnen. Programmeurs kunnen deze informatie interpreteren op verschillende manieren, dit wordt allemaal gebaseerd op hun programmeerdoelen. 

**This** is erg contextueel. Wat denk je als iemand zegt "This is very worrying"? Aan het begin van het gesprek, zonder context heb je geen idee waar het over gaat. Waarschijnlijk ga je dit in verbrand brengen met iets in de buurt. 

### Globale context

Dit gebeurd erg veel in de browser. Onze browser doet zijn best om te begrijpen wat "this" inhoudt. In dit voorbeeld hieronder doet de browser zijn best om "this" te begrijpen op een global object, window. Buiten een functie in een globale context, verwijst "this" naar de globale context (window object).

```
var a = 15;
console.log(this.a);
// => 15
console.log(window.a);
// => 15
```

### Functie context
Een ander voorbeeld is wanneer je zegt "My mom turned blue, this is very worrying". We hebben "this" in de zin gebruikt, dus we weten wat dit betekent, maar we kunnen het ook in verschillende zinnen gebruiken. Bijvoorbeeld: "A hurricane is coming, this is very worrying." Hetzelfde "this", maar een andere context en een heel andere betekenis.

Context in javascript is gerelateerd naar objecten. "This" verwijst naar het object binnen de functie die uitgevoerd wordt. Hieronder een voorbeeld 
```
var a = 20;

function gx () {
    return this;
}

function fx () {
    return this.a;
}

function fy () {
    return window.a;
}

console.log(gx() === window);
// => True
console.log(fx());
// => 20
console.log(fy());
// => 20
```
"this" wordt bepaald door hoe een functie wordt aangeroepen. Zoals je kunt zien, zijn alle bovenstaande functies in een globale context aangeroepen.

### Call, apply, bind
Deze methoden stellen ons in staat om elke functie in elke gewenste context uit te voeren. Hieronder een voorbeeld hiervan in werking:

```
var bar = "xo xo";

var foo = {
    bar: "lorem ipsum"
};

function test () {
    return this.bar;
}

console.log(test());
// => xo xo
console.log(test.call(foo)); 
// => lorem ipsum
console.log(test.apply(foo));
// => lorem ipsum
```
* _xo xo_  — We called test in a global context.
* _lorem ipsum_ — By using call, we call the test in context of foo.
* _lorem ipsum_ — By using apply, we call the test in context of foo.

Met deze twee methoden kun je de functie in elke gewenste context uitvoeren.

* Apply laat je de functie aanroepen met argumenten als een array, terwijl call vereist dat de parameters expliciet worden vermeld.

### Arrow functions (ES6)
Arrow functions  werden geïntroduceerd als een functie in ES6. Ze kunnen worden beschouwd als een zeer handig hulpmiddel. Je moet echter weten dat arrow functions context anders werken dan reguliere functies. Hieronder een voorbeeld
```
var foo = (() => this);
console.log(foo() === window); 
// => True
```

Wanneer we arrow functions gebruiken, behoudt dit de waarde van de omsluitende lexicale context.

```

var obj = {method: () => this};

var sec_obj = {
  method: function() {
    return this;
  }
};

console.log(obj.method() === obj);
// => False
console.log(obj.method() === window);
// => True
console.log(sec_obj.method() === sec_obj);
// => True
```
Let op het verschil tussen de pijl en de reguliere functie. Met een pijlfunctie bevinden we ons in een venstercontext.
We kunnen stellen dat:
```
x => this.y equals function (x) { return this.y }.bind(this)
```
De pijlfunctie heeft altijd "this" en kan dus niet als constructor worden gebruikt. Dit laatste voorbeeld laat het verschil zien
```
var a = "global";

var obj = {
 method: function () {
   return {
     a: "inside method",
     normal: function() {
       return this.a;
     },
     arrowFunction: () => this.a
   };
 },
 a: "inside obj"
};

console.log(obj.method().normal());
// => inside method
console.log(obj.method().arrowFunction());
// => inside obj
```
Als je eenmaal het verschil weet tussen de functie dynamisch en de lexicale "this", denk dan twee keer na voordat je een nieuwe functie declareert. Als het wordt aangeroepen als een methode, gebruik dan de dynamische "this". Als het wordt aangeroepen als een subroutine, gebruik dan de lexicale "this".






### Bronnen
Scope. (z.d.). Codeacedemy. Geraadpleegd op 18 mei 2021, van https://www.codecademy.com/courses/introduction-to-javascript/lessons/scope/exercises/scope

JavaScript Variable Scope (with Examples). (z.d.). Programiz. Geraadpleegd op 18 mei 2021, van https://www.programiz.com/javascript/variable-scope

Context. (z.d.). https://dl.acm.org/. Geraadpleegd op 18 mei 2021, van https://dl.acm.org/doi/10.1145/3195836.3195861

Witkowski, M. (2017, 6 oktober). The many faces of `this` in javascript - Pragmatists. Medium. https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e

Understanding Variables, Scope, and Hoisting in JavaScript. (2021, 8 juni). DigitalOcean. https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript


