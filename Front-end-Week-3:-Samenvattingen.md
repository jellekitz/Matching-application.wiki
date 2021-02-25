# Bevindingen artikel 1 (Higher-Order Functions)

Er zijn twee manieren om een software design te maken. Je kan het klein en simpel houden met mogelijke tekortkomingen of juist een heel uitgebreid en groot programma maken waarbij je de tekortkomingen niet eens kunt vinden.

## Abstraction

**Abstractions** verbergen details en geven ons de mogelijkheid om op een hoger (of abstracter) niveau over problemen te praten. Bij programmeren werken we de precieze stappen uit die de computer één voor één moet uitvoeren.

## Higher-order functions

Functies die over andere functies heen werken, door ze als argumenten te beschouwen of door ze terug te geven, worden Higher-order functions genoemd. Je kan bijvoorbeeld functies hebben die nieuwe functies creëren. En we kunnen functies hebben die andere functies veranderen. We kunnen zelfs functies schrijven die zorgen voor nieuwe soorten control flows.

## Script data set

Een gebied waar higher-order functions op hun best zijn is data processing. Om deze data te processen heb je data nodig?

## Filtering arrays

Om de scripts in de dataset te vinden die nog in gebruik zijn, kan de volgende functie nuttig zijn. Het filtert de elementen in een array eruit die niet door een test slagen.

`function filter(array, test) {`<br>
  `let passed = [];`<br>
  `for (let element of array) {`<br>
    `if (test(element)) {`<br>
      `passed.push(element);`<br>
    `}`<br>
  `}`<br>
  `return passed;`<br>
`}`

`console.log(filter(SCRIPTS, script => script.living));`
`// → [{name: "Adlam", …}, …]`

### Uitkomst

`[{name: "Adlam", …}, {name: "Arabic", …}, {…}, {…}, {…}, …]`

## Transforming with map

De map method transformeert een array door een functie toe te passen op al zijn elementen en een nieuwe array te bouwen op basis van de geretourneerde waarden.

eloquentjavascript.net. (z.d.). Higher-Order Functions :: Eloquent JavaScript. Geraadpleegd op 25 februari 2021, van https://eloquentjavascript.net/05_higher_order.html