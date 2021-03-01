# Front-end: Context

In het kort: context verwijst naar het object waartoe een functie behoort.

Context is gerelateerd aan objecten. Het verwijst naar het object waartoe een functie behoort. Wanneer je het JavaScript keyword “this” gebruikt, verwijst het naar het object waartoe de functie behoort.

```
var a = {
  name : 'a',
  sayName : function() {
    alert(this.name);
  }
}

a.sayName(); //a
```

Hierboven zie je een voorbeeld. Object a heeft een naam genaamd 'a'.
sayName runt in de context van variable a. this.name verwijst naar variable a -> name: a.

## Bronnen

What is the difference between scope and context in JavaScript. (2021, 10 februari). Kevin Chisholm - Blog. https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/