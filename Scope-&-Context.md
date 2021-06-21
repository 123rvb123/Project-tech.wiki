## Scope
Een belangrijk idee in programming is "scope". Scope definieert waar variabelen kunnen worden geopend of waarnaar kan worden verwezen. Sommige variabelen kunnen van overal geopend worden, andere variabelen wellicht alleen in een bepaalde specifieke context. 

**Analogie**

Je kan scope zien als het uizicht dat je hebt op de hemel. Iedereen die op de aarde leeft, is in de **global scope** van de sterren. De sterren zijn globaal te zien, maar als je in een stad leeft zie je misschien de rivieren of skyline. De rivier en de skyline zijn alleen te zien in de **local scope** in je stad, maar je kan nog steeds de sterren globaal zien. 

![Nightsky](https://i.imgur.com/Foric6P.png)

Voorbeeld van global scope in code: (a is hier een globale variabel, het kan overal in het programma gebruikt worden.)
```// program to print a text 
let a = "hello";

function greet () {
    console.log(a);
}

greet(); // hello`
```
Voorbeeld van local scope in code: (a is hier een globale variabel, en b een lokale variabel. b kan alleen gebruikt worden in de functie "greet".
```
// program showing local scope of a variable
let a = "hello";

function greet() {
    let b = "World"
    console.log(a + b);
}

greet();
console.log(a + b); // error
```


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
Arrow functions  werden geïntroduceerd als een functie in ES6. Ze kunnen worden beschouwd als een zeer handig hulpmiddel. U moet echter weten dat pijlfuncties qua context anders werken dan reguliere functies. Laten we kijken.

### Bronnen
Scope. (z.d.). Codeacedemy. Geraadpleegd op 18 mei 2021, van https://www.codecademy.com/courses/introduction-to-javascript/lessons/scope/exercises/scope

JavaScript Variable Scope (with Examples). (z.d.). Programiz. Geraadpleegd op 18 mei 2021, van https://www.programiz.com/javascript/variable-scope

Context. (z.d.). https://dl.acm.org/. Geraadpleegd op 18 mei 2021, van https://dl.acm.org/doi/10.1145/3195836.3195861
