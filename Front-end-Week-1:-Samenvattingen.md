**Bevindingen artikel 1**

## Data sets

Javascript heeft een oplossing voor het opslaan van reeksen waarden, ook wel een **array** genoemd. Een **array** bestaat uit twee blok haken en waardes gescheiden door een komma.

De eerste index van een array is nul, niet één. Zero-based counting genaamd.

## Properties

Bijna alle JavaScript waarden hebben eigenschappen. De uitzonderingen zijn nullen undefined.

De twee belangrijkste manieren om toegang te krijgen tot eigenschappen in JavaScript zijn:

1. Door middel van een .
2. Door middel van een []

De elementen van een array worden als "property" weergeven.

De "length" property geeft aan hoeveel elementen er in de array zitten.

## Methods

Properties die functies bevatten, worden over het algemeen methods genoemd met de waarde waartoe ze behoren.

Een "stack", in programmeren, is een data structuur dat je waardes in en uit een array kan laten pushen.

## Objects

Een manier om een ​​object te maken, is door accolades als uitdrukking te gebruiken. Tussen de accolades staat een lijst met eigenschappen, gescheiden door komma's. Elke eigenschap heeft een naam gevolgd door een dubbele punt en een waarde.

Om erachter te komen welke eigenschappen een object heeft, kan je de Object.keysfunctie gebruiken. Je geeft het een object en het retourneert een reeks strings oftewel de eigenschapsnamen van het object.

Er is een Object.assign functie die alle eigenschappen van het ene object naar het andere kopieert.

Arrays zijn dus gewoon een soort object dat gespecialiseerd is in het opslaan van reeksen dingen.

## Veranderlijkheid

getallen, tekenreeksen en Booleans, zijn allemaal onveranderlijk - het is onmogelijk om waarden van die typen te wijzigen.

Je gebruikt een **let** binding om een ​​veranderend getal bij te houden. Een **const** binding kan zelf niet worden gewijzigd, deze is constant.

Wanneer je objecten vergelijkt met de JavaScript == operator, vergelijkt het op identiteit: het zal alleen **true** produceren als beide objecten precies dezelfde waarde hebben.

