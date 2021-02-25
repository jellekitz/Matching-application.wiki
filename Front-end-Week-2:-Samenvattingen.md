# Bevindingen artikel 1 (Handling Events)

## Event handlers

Het luisteren naar specifieke commando's die een gebruiker invoerd, muis, toetsenbord interactie. 

Polling is het proces waarbij de computer of het besturingsapparaat wacht tot een extern apparaat de gereedheid of status controleert. De meeste programmeurs ontwijken dit liever.

Wikipedia contributors. (2020b, november 7). Polling (computer science). Wikipedia. https://en.wikipedia.org/wiki/Polling_(computer_science)

Een betere benadering zou zijn als het systeem onze code actief op de hoogte stelt wanneer zich een gebeurtenis voordoet. Browsers doen dit door ons functies te laten maken met een specifieke handeling (eventlisteners).

## Events and DOM nodes

Event listeners worden alleen aangeroepen als de gebeurtenis plaatsvindt in de context van het object waarop ze zijn geregistreerd (bijvoorbeeld een button en niet het document).

Een knooppunt kan maar één onclick attribuut hebben. Met de addEventListener methode kan je een willekeurig aantal handlers toevoegen, zodat het veilig is om handlers toe te voegen, zelfs als er al een andere handler op het element is.

De removeEventListener methode, wordt aangeroepen met argumenten die vergelijkbaar zijn met addEventListener, het verwijdert een handler.

## Event objects

Dit object (het event object) bevat aanvullende informatie over de gebeurtenis. Als we bijvoorbeeld willen weten welke muisknop is ingedrukt, dan kunnen we kijken naar de button eigenschap van het event object.

## Propagation

Voor de meeste "event types" ontvangen handlers die op knooppunten met "children" zijn geregistreerd, ook gebeurtenissen die bij de "children" plaatsvinden. Als er op een knop in een alinea wordt geklikt, zullen eventhandlers op de alinea ook de "klik" gebeurtenis zien.

## Default actions

Voor de meeste soorten gebeurtenissen worden de JavaScript-gebeurtenis handlers aangeroepen voordat het standaardgedrag plaatsvindt. Als de handler niet wil dat dit normale gedrag zich voordoet, meestal omdat hij de gebeurtenis al heeft afgehandeld, kan hij de preventDefaultmethode voor het gebeurtenis object aanroepen.

eloquentjavascript.net. (z.d.-a). Handling Events :: Eloquent JavaScript. Geraadpleegd op 25 februari 2021, van https://eloquentjavascript.net/15_event.html

# Bevindingen artikel 2 (HTTP and Forms)

Het Hypertext Transfer Protocol is het mechanisme waarmee gegevens worden opgevraagd en verstrekt op het World Wide Web.

## The protocol

De standaardpoort voor HTTP-verkeer = poort 80. 

De informatie die door de klant wordt verzonden, wordt het verzoek genoemd. Het begint met deze regel:

GET /18_http.html HTTP / 1.1

Het eerste woord is de methode van het verzoek. GET betekent dat we de opgegeven bron willen krijgen.

**Status codes**

1. 2(00) Gelukt, oke!
2. 4(00) Niet gelukt, niet kunnen vinden.
3. 5(00) Error op de server

## Browsers and HTTP

HTML-pagina's kunnen formulieren bevatten waarmee de gebruiker informatie kan invullen en naar de server kan sturen.

Wanneer het kenmerk van het <form> element de method GET is, wordt de informatie in het formulier toegevoegd aan het einde van de action URL als een queryreeks. De browser kan een verzoek indienen bij deze URL:

GET /example/message.html?name=Jean&message=Yes%3F HTTP / 1.1

GET verzoeken moeten worden gebruikt voor verzoeken die geen bijwerkingen hebben, maar gewoon om informatie vragen.

Verzoeken die iets op de server veranderen, bijvoorbeeld het aanmaken van een nieuw account of het plaatsen van een bericht, dienen via andere methoden te worden uitgedrukt, zoals POST.

## Fetch

De interface waarmee JavaScript-browser HTTP-verzoeken kan doen, wordt fetch genoemd.

## Form fields

Formulieren zijn oorspronkelijk ontworpen voor het pre-JavaScript-web om websites in staat te stellen door gebruikers ingediende informatie in een HTTP-verzoek te verzenden. Dit ontwerp gaat ervan uit dat interactie met de server altijd plaatsvindt door naar een nieuwe pagina te navigeren.

Een formulier heeft meerdere tags tot zijn beschikking. Zoals:

1. Inputs (text, password etc.)
2. select
3. textarea

eloquentjavascript.net. (z.d.-c). HTTP and Forms :: Eloquent JavaScript. Geraadpleegd op 25 februari 2021, van https://eloquentjavascript.net/18_http.html