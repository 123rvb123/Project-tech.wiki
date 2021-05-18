## Closure
Closure betekent dat je global scopes kunt bereiken vanaf een local scope. Normaal kun je vanaf een local scope, variabelen niet uit de global scope halen. 

Hieronder wordt een voorbeeld gegeven. Wat interessant is, is dat displayName() inner functie, wordt teruggehaald door de outerfunctie voordat die uitgevoerd wordt.
```
function makeFunc() {
  var name = 'Mozilla';
  function displayName() {
    alert(name);
  }
  return displayName;
}

var myFunc = makeFunc();
myFunc();
```

Een ander voorbeeld: (De functies toegewezen aan document.onclick en displayValOfBlack zijn closures. Ze refereren beide naar "black", maar de variable is buiten de functie. Dit komt doordat "black" lokaal is naar de scope waar de functie was gedefinieerd. Daardoor is deze behouden.)
```
var setKeyPress = function(callback) {
    document.onkeypress = callback;
};

var initialize = function() {
    var black = false;

    document.onclick = function() {
        black = !black;
        document.body.style.backgroundColor = black ? "#000000" : "transparent";
    }

    var displayValOfBlack = function() {
        alert(black);
    }

    setKeyPress(displayValOfBlack);
};

initialize();
```


## Hoisting
Hoisting is een JavaScript mechanise waar variabele declaraties, aan de top de code wordt geplaatst. In een local scope wordt het aan begin van de functie geplaatst, bij een global scope aan het begin van de code. Dit wordt gedaan als JavaScript je code "compiled". **Hoisting** verplaatst alleen de declaraties. var, let, const, function en class declaraties worden gehoist.

Voorbeeld in code: 
```
function catName(name) {
  console.log("My cat's name is " + name);
}

catName("Tiger");

/*
The result of the code above is: "My cat's name is Tiger"
*/
```

```
catName("Chloe");

function catName(name) {
  console.log("My cat's name is " + name);
}
/*
The result of the code above is: "My cat's name is Chloe"
*/
```

### Bronnen
The Magic of Hoisting - Better Programming. (z.d.). Medium. Geraadpleegd op 18 mei 2021, van https://betterprogramming.pub/magic-of-hoisting-3fec34978fd8

Hoisting - MDN Web Docs Glossary: Definitions of Web-related terms | MDN. (z.d.). Https://Betterprogramming.Pub/. Geraadpleegd op 18 mei 2021, van https://developer.mozilla.org/en-US/docs/Glossary/Hoisting?retiredLocale=nl

Closures - JavaScript | MDN. (z.d.). Https://Developer.Mozilla.Org/. Geraadpleegd op 18 mei 2021, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures