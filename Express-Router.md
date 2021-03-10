# Express Router

Je definieert routering met behulp van methoden van het Express- app object die overeenkomen met HTTP-methoden; bijvoorbeeld app.get()om GET- en POST-verzoeken af ​​te handelen.

Deze routerings methoden specificeren een callback-functie (handlerfuncties) die wordt aangeroepen wanneer de toepassing een verzoek ontvangt naar de opgegeven route (eindpunt) en HTTP-methode. Met andere woorden, de toepassing “luistert” naar verzoeken die overeenkomen met de gespecificeerde route(s) en methode(n), en wanneer het een overeenkomst detecteert, roept het de gespecificeerde callback-functie aan.

Bij normale routes zou je dit in je index.js kunnen zien

```
var express = require('express')
var app = express()

app.get('/', function (req, res) {
  res.send('hello world')
})
```

Door middel van de router extensie kun je meerdere modules aanmaken zodat ook je routes iets dynamischer worden, neem bijvoorbeeld een mapje homeRoutes of registerRoutes. Het word dan een stuk overzichtelijker.

Hier is een voorbeeld hoe het er in mijn code uit ziet.

Server.js

```
const express = require('express')
const router = require('./routes/routes.js')

app.use('/', router)
```

Routes.js

```
const express = require('express')
const router = express.Router()

router.get('/', function (req, res) {

    const db = client.db(dbName)

    // het vinden van alle gebruikers in de collectie users, deze worden op de homepagina gerenderd
    db.collection('users').find().toArray(function (err, users) {
        res.render('pages/index', { users: users })
    })
})
```

## Bronnen

expressjs. (z.d.). Express routing. expressjs.com. Geraadpleegd op 10 maart 2021, van https://expressjs.com/en/guide/routing.html