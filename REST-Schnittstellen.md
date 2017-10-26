In diesem Kapitel werden die einzelnen Rest Schnittstellen erläutert.

# /bot
In diesem Endpunkt gibt es 2 Methoden die angesprochen werden können:
* GET
* POST

Im Folgenden werden die genauen Definitionen dieser 2 Methoden erläutert:
***
## GET
### Header
Keine
### Parameter
Keine
### Erfolg
#### Response
`{
    "status": 200,
    "error": false,
    "message": "All bots has been returned.",
    "extra": []
}`

***

## POST
### Header
Keine
### Parameter
`{
  "name":"",
  "intents":[
      {
        "id":0,
        "name":"",
        "answer":"",
        "nextIntents":[],
        "questions":[]
      }
  ]
}
}`

Eine Erläuterung der einzelnen Parameter:
##### name - Der Name des Bots
##### Intents - Ein Array an Knotenpunkten, die den Gesprächsverlauf definieren
* id - Die (fortlaufende) id des Intents
* name - Der name des Intents
* answer - Eine Antwort für dieses Intent
* nextIntent - Ein Array an ID's der Itents, die auf diesen folgen können ("Childs")
* questions - Fragen, welche beispielsweise auf diesen Intent führen können (Strings)
### Erfolg
#### Response
`{
    "status": 201,
    "error": false,
    "message": "The bot has been created successfully.",
    "extra": []
}`
### Error
#### Response
`{
    "status": 404,
    "error": true,
    "message": "A bot with that name already exists!",
    "extra": []
}`

***

# /bot/:id
In diesem Endpunkt gibt es 3 Methoden die angesprochen werden können:
* GET
* DELETE
* PUT

Im Folgenden werden die genauen Definitionen dieser 3 Methoden erläutert:
***
## GET
### Header
### Parameter
### Erfolg
#### Response
``
***
## DELETE
### Header
### Parameter
### Erfolg
#### Response
``
***
## PUT
### Header
### Parameter
### Erfolg
#### Response
``
***
# Weitere Endpunkte
# /bot/:id/status
In diesem Endpunkt ist es möglich, den genauen Status des Bots abzurufen. Im folgenden die genaue Erläuterung:
## GET
### Header
### Parameter
### Erfolg
#### Response
``
***
# /bot/:id/start
In diesem Endpunkt ist es möglich, den Bot zu starten. Im folgenden die genaue Erläuterung:
## GET
### Header
### Parameter
### Erfolg
#### Response
``
***
# /bot/:id/stop
In diesem Endpunkt ist es möglich, den Bot zu stoppen. Im folgenden die genaue Erläuterung:
## GET
### Header
### Parameter
### Erfolg
#### Response
``