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

## Context, hetzelfde als Scope?

Nee, niet hetzelfde maar ik begrijp de verwarring want het was het eerste waar ik aan dacht toen ik dit aan het schrijven was.
Elke functie-aanroep heeft zowel een scope als een context die eraan gekoppeld is. In wezen is scope gebaseerd op functies, terwijl context object gebaseerd is. Context is altijd de waarde van het this keyword dat een verwijzing is naar het object dat de momenteel uitgevoerde code bezit.

## This

In de artikelen wordt er vaak gesproken over **"this"** en ik heb het hierboven al een paar keer benoemd maar wat is het nou precies? Wanneer een functie wordt aangeroepen als een methode van een object, dan wordt **"this"** ingesteld op het object waarop de methode wordt aangeroepen. Hieronder een voorbeeld:

```
var obj = {
    foo: function() {
        return this;   
    }
};

obj.foo() === obj; // true
```

## Bronnen

What is the difference between scope and context in JavaScript. (2021, 10 februari). Kevin Chisholm - Blog. https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/

Morr, R. (2013, 16 augustus). Understanding Scope and Context in JavaScript | Ryan Morr. ryanmorr.com. http://ryanmorr.com/understanding-scope-and-context-in-javascript/#:%7E:text=Fundamentally%2C%20scope%20is%20function%2Dbased,owns%E2%80%9D%20the%20currently%20executing%20code.