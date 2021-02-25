# Front-end: Context

In het kort: context verwijst naar het object waartoe een functie behoort.

Context is gerelateerd aan objecten. Het verwijst naar het object waartoe een functie behoort. Wanneer je het JavaScript keyword “this” gebruikt, verwijst het naar het object waartoe de functie behoort.

`var a = {`<br>
`name : 'a',`<br>
`sayName : function() {`<br>
`alert(this.name);`<br>
`}`<br>
`}`

`a.sayName(); //a`

`var b = {`<br>
`name : 'b',`<br>
`sayName : function() {`<br>
`alert(this.name);`<br>
`}`<br>
`}`

`b.sayName(); //b`

Hierboven zie je twee voorbeelden. De eerste geeft een alert "a" en de tweede "b". 
sayName runt in de context van variable a/b. this.name verwijst naar variable a -> name: a.

## Bronnen

What is the difference between scope and context in JavaScript. (2021, 10 februari). Kevin Chisholm - Blog. https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/