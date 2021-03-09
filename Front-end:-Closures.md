# Front-end: Closures

Een closure is de combinatie van een functie gebundeld (omsloten) met verwijzingen naar de omringende toestand (de lexicale omgeving). Met andere woorden, een closure geeft je toegang tot de scope van een globale functie vanuit een locale functie.

## Lexical scoping

Lexical scoping (ook wel statische scoping genoemd) is een conventie die in veel programmeertalen wordt gebruikt en die de scope van een variabele zo instelt dat deze alleen mag worden aangeroepen vanuit het codeblok waarin deze is gedefinieerd. De scope wordt bepaald bij het compileren van de code. Een variabele die op deze manier verklaard wordt, word ook wel een private variabele genoemd.

```
function init() {
  var name = 'Mozilla'; // name is een locale variabele gemaakt door init
  function displayName() { // displayName() is de binnenste functie, een closure
    alert(name); // gebruik gemaakt van een variabele gedeclareerd in de parent function
  }
  displayName();
}
init();
```