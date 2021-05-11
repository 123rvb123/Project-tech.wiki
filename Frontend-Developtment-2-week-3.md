### Chapter 5
Lange codes brengen meestal altijd complexiteit, en complexiteit verwarren de programmeurs. Verwarde programmeurs introduceren bugs in programma's. In erg veel code, is een bug moeilijk te vinden. 

### Abstraction
Een analogie voor het uitleggen van abstraction in programming is bijvoorbeeld een recept. Een recept kan erg lang en uitgebreid uitgelegd worden, of kort en efficiënt. Het korte en efficiënte recept is kleiner en makkelijker te interpreteren. Maar je moet meer kook jargon kennen, om het korte en efficiënte recept te kunnen maken.  

### Higher-order functions
Functies die op andere functies werken, ofwel door ze als argumenten te beschouwen of door ze terug te geven, worden ***Higher-Order functions*** genoemd. Hieronder is een voorbeeld van een functie die nieuwe functies maakt. 

```
function greaterThan(n) {
  return m => m > n;
}
let greaterThan10 = greaterThan(10);
console.log(greaterThan10(11));
// → true
```

### Filtering arrays
Om te zien welke scripts in de data set in gebruik zijn, is de volgende code handig. Het filtert de elementen in een array die geen test passeren. 
```
function filter(array, test) {
  let passed = [];
  for (let element of array) {
    if (test(element)) {
      passed.push(element);
    }
  }
  return passed;
}

console.log(filter(SCRIPTS, script => script.living));
// → [{name: "Adlam", …}, …]
```
Deze filter functie, verwijdert niet elementen van de array maar maakt nieuwe arrays alleen met de elementen die door de test heenkomen. Deze functie is ***pure*** wat betekent dat het niet de array aangepast die toegewezen is.
