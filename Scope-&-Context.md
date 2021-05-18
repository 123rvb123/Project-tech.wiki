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



### Bronnen
Scope. (z.d.). Codeacedemy. Geraadpleegd op 18 mei 2021, van https://www.codecademy.com/courses/introduction-to-javascript/lessons/scope/exercises/scope

JavaScript Variable Scope (with Examples). (z.d.). Programiz. Geraadpleegd op 18 mei 2021, van https://www.programiz.com/javascript/variable-scope

Context. (z.d.). https://dl.acm.org/. Geraadpleegd op 18 mei 2021, van https://dl.acm.org/doi/10.1145/3195836.3195861
