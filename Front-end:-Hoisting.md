# Front-end: Hoisting

Hoisting is een JavaScript-mechanisme waarbij variabelen en functieverklaringen naar de top van hun bereik worden verplaatst voordat de code wordt uitgevoerd. Als we proberen een variabele te gebruiken voordat deze is gedeclareerd en geïnitialiseerd, dan zal deze als output undefined geven.

```
// variabele voor dat het is gedeclareerd
console.log(x);

// Variabele toegewezen
var x = 100;
```

```
Output
undefined
```

Als je het var keyword weglaat dan declareer je de variabele niet langer, maar initialiseren je deze alleen nog. Je krijgt dan Reference Error terug als output en de uitvoering van het script stopt.

```
// variabele voor dat het is gedeclareerd
console.log(x);

// Variabele zonder var aangeroepen
x = 100;
```

```
Output
ReferenceError: x is not defined
```

De reden hiervoor is te wijten aan hoisting, dit is een gedrag van JavaScript waarin variabele en functie-declaraties naar de top van hun scope worden verplaatst (gehesen). Omdat alleen de daadwerkelijke aangifte wordt gehesen, niet de initialisatie, keert de waarde in het eerste voorbeeld terug als undefined.

De code hier onder geeft goed weer hoe JavaScript denkt:

```
// Code die is geschreven
console.log(x);
var x = 100;

// Hoe JavaScript het ziet
var x;
console.log(x);
x = 100;
```

## Let, Const & Var

Er zitten ook verschillen in de verschillende variabelen. Let en Const zijn block-scoped en hebben niet de mogelijkheid tot hoisting, var is daarentegen function-scoped en heeft wel de mogelijkheid tot hoisting.

```
// Initialiseer x in de global scope
let x = true;

function hoist() {
  // Initialiseer x in de function scope
  if (3 === 4) {
    let x = false;
  }
  console.log(x);
}

hoist();
```

```
Output
true
```

Een dubbele declaratie van variabelen, wat mogelijk is met var, zal een fout opleveren met let en const.

```
var x = 1;
var x = 2;

console.log(x);
```

```
Output
2
```

```
let y = 1;
let y = 2;

console.log(y);
```

```
Output
Uncaught SyntaxError: Identifier 'y' has already been declared
```

## Bronnen

Rascia, T. (2021b, maart 3). Understanding Variables, Scope, and Hoisting in JavaScript. DigitalOcean. https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript

Wakio, M. (2021, 25 februari). Understanding Hoisting in JavaScript. DigitalOcean. https://www.digitalocean.com/community/tutorials/understanding-hoisting-in-javascript

Hoisting - MDN Web Docs Glossary: Definitions of Web-related terms | MDN. (2021, 19 februari). developer.mozilla.org. https://developer.mozilla.org/en-US/docs/Glossary/Hoisting