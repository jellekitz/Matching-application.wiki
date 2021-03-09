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

Closure heeft drie scope kettingen:
- het heeft toegang tot zijn eigen scope (variabelen gedefinieerd tussen de accolades)
- het heeft toegang tot de variabelen van de buitenste functie
- het heeft toegang tot de globale variabelen

```
function outer() {
   var b = 10;
   function inner() {
        
         var a = 20; 
         console.log(a+b);
    }
   return inner;
}
```

Het voorbeeld hier boven heeft twee functies. 
- Een buitenste functie genaamd **"outer"** die een variabele heeft genaamd b en hij returned inner.
- Een innerlijke functie genaamd **"inner"** waarin de variabele a wordt genoemd en toegang heeft tot de **"outer"** variabele b, binnen zijn scope.

De scope van de variabele b is beperkt tot de **"outer"** functie en het bereik van de variabele a is beperkt tot de **"inner"** functie.

Laten we nu de outer() functie aanroepen en het resultaat van de outer() functie in een variabele X opslaan. Daarna roepen we de outer() functie voor een tweede keer aan en slaan we variabele Y op.

```
function outer() {
   var b = 10;
   function inner() {
        
         var a = 20; 
         console.log(a+b);
    }
   return inner;
}
var X = outer(); //outer() eerste keer aangeroepen
var Y = outer(); //outer() tweede keer aangeroepen
```

Nu kunnen we kijken wat er gebeurt als de outer() functie voor het eerst wordt aangeroepen, namelijk:
- Variabele b wordt gemaakt, zijn scope is beperkt tot de outer() functie en de waarde is ingesteld op 10.
- De volgende regel is een functieverklaring, dus niets om uit te voeren.
- Op de laatste regel zoekt return inner naar een variabele met de naam inner, JavaScript vind dat deze variabele inner een functie is, en retourneert dus de hele body van de functie inner.
- De inhoud die door de retour instructie wordt geretourneerd, wordt opgeslagen in X. 

X zal dus het volgende opslaan:
```
function inner() {
var a=20;
console.log(a+b);
}
```
- Functie outer() voltooit de uitvoering en alle variabelen binnen de scope van outer() bestaan nu ​​niet meer.

## Bronnen

Closures - JavaScript | MDN. (2021, 19 februari). developer.mozilla.org. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures

Han, B. (2020, 27 augustus). Understanding Closures in JavaScript - Frontend Weekly. Medium. https://medium.com/front-end-weekly/javascript-closures-54edf12606c4

Contributor, T. (2011, 24 maart). lexical scoping (static scoping). WhatIs.com. https://whatis.techtarget.com/definition/lexical-scoping-static-scoping

Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. Medium. https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4