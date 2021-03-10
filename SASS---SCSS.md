# SASS / SCSS

Voor dit project ga ik gebruik maken van SASS / SCSS oftewel syntactically awesome style sheets. Dit is een snellere manier van CSS'en omdat je gebruik kunt maken van onder andere nesten, variables, Mixins etc. 

Sass bestaat uit twee syntaxis. De oorspronkelijke syntaxis, "de ingesprongen syntaxis" genoemd, gebruikt een syntaxis die lijkt op Haml. Het gebruikt inspringing om codeblokken te scheiden en tekens voor nieuwe regels om regels te scheiden. De nieuwere syntaxis, "SCSS" (Sassy CSS), gebruikt blokopmaak zoals die van CSS. Het gebruikt accolades om codeblokken aan te duiden en puntkomma's om regels binnen een blok te scheiden. De ingesprongen syntaxis en SCSS-bestanden krijgen traditioneel respectievelijk de extensies .sass en .scss.

Ik maak gebruik van de nieuwere syntaxis .scss

## Variables

Hieronder zie je een voorbeeld van hoe je variabelen kunt gebruiken in SCSS.

```
$primary-color: #3bbfce;
$margin: 16px;

.content-navigation {
  border-color: $primary-color;
  color: darken($primary-color, 10%);
}

.border {
  padding: $margin / 2;
  margin: $margin / 2;
  border-color: $primary-color;
}
```

## Nesting

Hieronder zie je een voorbeeld hoe je kunt nesten in SCSS

```
table.hl {
  margin: 2em 0;
  td.ln {
    text-align: right;
  }
}

li {
  font: {
    family: serif;
    weight: bold;
    size: 1.3em;
  }
```

## Mixins

Hieronder zie je een voorbeeld hoe je gebruik kunt maken van Mixins

```
@mixin table-base {
  th {
    text-align: center;
    font-weight: bold;
  }
  td, th {
    padding: 2px;
  }
}

#data {
  @include table-base;
}
```
}

Om SCSS te kunnen gebruiken moet je het ook weer kunnen compilen naar reguliere CSS. Dit doe ik door het npm package node-sass te gebruiken. Node-sass zorgt er voor dat hij watcht (-w) naar mapjes die ik node-sass laat bekijken om deze vervolgens om te zetten in een .css file. Deze CSS file zet ik dan weer in me head van me HTML neer.

## Bronnen

Wikipedia contributors. (2020, 20 december). Sass (stylesheet language). Wikipedia. https://en.wikipedia.org/wiki/Sass_(stylesheet_language)

SASS. (z.d.). Sass: Syntactically Awesome Style Sheets. sass-lang.com. Geraadpleegd op 10 maart 2021, van https://sass-lang.com/