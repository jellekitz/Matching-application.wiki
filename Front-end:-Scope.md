# Front-end: Scope

Scope in JavaScript verwijst naar de huidige context van code, die de toegankelijkheid van variabelen voor JavaScript bepaalt. De twee soorten zijn local en global:

- **Global variables**: zijn variabelen die buiten een blok worden gedeclareerd.

- **Local variables**: zijn variabelen die binnen een blok worden gedeclareerd.

**Voorbeeld:**

`// Initialize a global variable`<br>
`var species = "human";`

`function transform() {`<br>
  `// Initialize a local, function-scoped variable`<br>
  `var species = "werewolf";`<br>
  `console.log(species);`<br>
`}`

`// Log the global and local variable`<br>
`console.log(species);`<br>
`transform();`<br>
`console.log(species);`

Wat hier opvalt in het voorbeeld is dat je **global variables** kunt loggen door `console.log(species);` & de functie te loggen `transform();`
Maar je kan de local variable niet loggen dmv console.log, dit moet via de functie.

In dit voorbeeld is de local variable function-scoped. Variabelen die met het var sleutelwoord zijn gedeclareerd, zijn altijd function-scoped, wat betekent dat ze functies herkennen als een afzonderlijke scope. Deze variabele met een **local scope** is daarom niet toegankelijk vanuit de **global scope**.

De nieuwe key-words **let** en **const** zijn block-scoped. Dit betekent dat er een nieuwe, local scope wordt gemaakt van elk type block, inclusief function blocks, if statements, for en while loops.

Om een goed overzicht te geven tussen function- and block-scoped variables zijn hier twee verschillende voorbeelden:

## if block using let

`var fullMoon = true;`<br>

`// Initialize a global variable`<br>
`let species = "human";`

`if (fullMoon) {`<br>
  `// Initialize a block-scoped variable`<br>
  `let species = "werewolf";`<br>
  `console.log(`It is a full moon. Lupin is currently a ${species}.`);`<br>
`}`

`console.log(`It is not a full moon. Lupin is currently a ${species}.`);`

### Output

`It is a full moon. Lupin is currently a werewolf.`<br>
`It is not a full moon. Lupin is currently a human.`

## Global & local var

`// Use var to initialize a variable`<br>
`var species = "human";`

`if (fullMoon) {`<br>
  `// Attempt to create a new variable in a block`<br>
  `var species = "werewolf";`<br>
  `console.log(`It is a full moon. Lupin is currently a ${species}.`);`<br>
`}`

`console.log(`It is not a full moon. Lupin is currently a ${species}.`);`

### Output

`It is a full moon. Lupin is currently a werewolf.`<br>
`It is not a full moon. Lupin is currently a werewolf.`

Je ziet dat bij het tweede voorbeeld de output hetzelfde blijft wanneer het niet volle maan is. Dat komt omdat var if niet herkent als een deel van een andere, nieuwe scope.

Het wordt over het algemeen aanbevolen om variabelen te declareren die block-scoped zijn, aangezien ze code produceren die minder snel onbedoeld de waarden van variabelen overschrijft.

## Bron

Rascia, T. (2021, 20 februari). Understanding Variables, Scope, and Hoisting in JavaScript. DigitalOcean. https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript#:%7E:text=Scope%20in%20JavaScript%20refers%20to,declared%20inside%20of%20a%20block