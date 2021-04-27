# Chapter 15: Handling Events

### Event handlers
**Polling** is een proces waarbij de computer of apparaat wacht voor een externe apparaat, om te zien of het klaar voor gebruik is. Een voorbeeld hiervan is wanneer een printer geconnect is met een port, de computer wacht tot dat het kan printen. De meeste programmers wilen polling vermijden.
Een goed systeem hiervoor is dat het systeem de code op de hoogte houdt, als er iets gebeurd. 

### Events and DOM nodes
Event listeners worden alleen opgeroepen als het event gebeurd in de context van het object waar ze op geregistreerd zijn.

_Voorbeeld_
```
<button>Click me</button>
<p>No handler here.</p>
<script>
  let button = document.querySelector("button");
  button.addEventListener("click", () => {
    console.log("Button clicked.");
  });
</script>
```
Met de **removeEventListener** methode, haal je een handler weg.

### Event Object
De **Event object** houdt meer informatie over een event. Zo kan je bijvoorbeeld zien met welke muisknop een gebruiker op een button klikt.  
```
 else if (event.button == 1) {
      console.log("Middle button");
```



https://en.wikipedia.org/wiki/Polling_(computer_science)


***


# Chapter 18: HTTPL and Forms