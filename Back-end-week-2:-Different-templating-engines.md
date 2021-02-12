# Back-end week 2: Different templating engines

## PUG

PUG ziet er in eerste instantie erg simpel uit. `pug.compile()` compileert de Pug-broncode in een JavaScript-functie die een data-object (genaamd "locals") als argument gebruikt.

// Render a set of data
console.log(compiledFunction({
  name: 'Timothy'
}));
// "<p>Timothy's Pug source code!</p>"

PUG is daarentegen wel het zwaarst van de drie.

## EJS

EJS laat je eigenlijk gewoon JavaScript schrijven ipv een hele "nieuwe" taal te leren. Een voorbeeld wat ze laten zien ziet er zo uit:

`<% if (user) { %>`<br>
  `<h2><%= user.name %></h2>`<br>
`<% } %>`

Zoals je hier boven al ziet zien de tags er als volgt uit `<% %>`.

EJS maakt geen gebruik van het zogenoemde "block support" maar van layouts. Zo include je bijvoorbeeld een header en een footer.

`<%- include('header'); -%>`<br>
`<h1>`<br>
  `Title`<br>
`</h1>`<br>
`<p>`<br>
  `My page`<br>
`</p>`<br>
`<%- include('footer'); -%>`

EJS is het lichts van alle drie en vandaar dat deze ook zo snel blijkt te zijn.

## Handlebars

Het gebruikt een template en een invoerobject om HTML of andere tekstformaten te genereren. Handlebar templates zien eruit als gewone tekst met ingesloten "handlebars" oftewel {}.

Ipv dat je Handlebars installeert via de terminal doe je het deze keer door het in te laden.

`<script src="https://cdn.jsdelivr.net/npm/handlebars@latest/dist/handlebars.js"></script>`
`<script>`
  `// compile the template`
  `var template = Handlebars.compile("Handlebars <b>{{doesWhat}}</b>");`
  `// execute the compiled template and print the output to the console`
  `console.log(template({ doesWhat: "rocks!" }));`
`</script>`

### Voorbeeld

**Template**

`<p>{{firstname}} {{lastname}}</p>`

**Preparation-Script**

`Handlebars.registerHelper('loud', function(string) {`<br>
   `return string.toUpperCase()`<br>
`});`

**Input**

`{`<br>
  `firstname: "Yehuda",`<br>
  `lastname: "Katz",`<br>
`}`

**Output**

`<p>Yehuda Katz</p>`


## Conclusie

Ik heb er voor gekozen om EJS te gebruiken voor mijn project. EJS heeft een grote support pagina waar ik behoorlijk veel van kan leren, daarnaast is EJS populairder dan de andere twee templating engines en er zullen dus meerdere mensen mee werken en tegen zelfde issues als mij aanlopen. Ook vind ik het belangrijk dat alles snel werkt en dat ik mijn JavaScript kan verbeteren, zo hoef ik ook geen nieuwe taal/template language te leren.