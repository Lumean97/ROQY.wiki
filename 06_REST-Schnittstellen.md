In diesem Kapitel werden die einzelnen Rest Schnittstellen erläutert.
# /auth
In diesem Endpunkt gibt es 1 Methode die angesprochen werden kann:
* GET

Im Folgenden wird die genaue Definition dieser Methode erläutert:
***
## GET
GET /bot
### Header
Keiner
### Parameter
username - Nutzer name
password - Passwort
### Erfolg
#### Response
```json
{
	"status": 200,
	"error": false,
	"message": "Authorization was successfull!",
	"extra": {
		"Authorization": 0
	}
}
```
Authorization - Authorization token zu übergeben in allen anderen Endpunkten! (LiveEngage AccountID)

### Fehlschlag
#### Response
```json
{
	"status": 401,
	"error": false,
	"message": "Sorry, you are not authorized for this action!",
	"extra": {}
}
```
***

# /bot
In diesem Endpunkt gibt es 2 Methoden die angesprochen werden können:
* GET
* POST

Im Folgenden werden die genauen Definitionen dieser 2 Methoden erläutert:
***
## GET
GET /bot
### Header
* Authentification - Account ID von LiveEngage
### Parameter
Keine
### Erfolg
#### Response
```json
{
    "status": 200,
    "error": false,
    "message": "All bots has been returned.",
    "extra": {}
}
```
***

## POST
POST /bot
### Header
* Authentification - Account ID von LiveEngage
### Parameter
```json
{
  "name":"",
  "description":"",
  "privacy": "",
  "botType": "",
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
```

Eine Erläuterung der einzelnen Parameter:
##### name - Der Name des Bots
##### description - Die Beschreibung des Bots
##### privacy - public oder private, je nach dem ob der Bot öffentlich im Marktplatz sein soll
##### botType - faq oder welcome, je nach Bot art
##### Intents - Ein Array an Knotenpunkten, die den Gesprächsverlauf definieren
* id - Die (fortlaufende) id des Intents
* name - Der name des Intents
* answer - Eine Antwort für dieses Intent
* nextIntent - Ein Array an ID's der Itents, die auf diesen folgen können ("Childs")
* questions - Fragen, welche beispielsweise auf diesen Intent führen können (Strings)
### Erfolg
#### Response
```json
{
    "status": 201,
    "error": false,
    "message": "The bot has been created successfully.",
    "extra": {}
}
```
### Fehlschlag
#### Response
```json
{
    "status": 404,
    "error": true,
    "message": "A bot with that name already exists!",
    "extra": {}
}
```
Wird zurückgegeben, wenn ein Bot mit dem übergebenen Namen bereits existiert.

***
# /bot/public
In diesem Endpunkt gibt es 1 Methode die angesprochen werden kann:
* GET

Im Folgenden wird die genaue Definition dieser Methode erläutert:
***
## GET
GET /bot/public
### Header
Keiner
### Parameter
Keine
### Erfolg
#### Response
```json
{
	"status": 200,
	"error": false,
	"message": "The bot has been Found!",
	"extra": {
		"name": "",
		"description": "",
		"id": "",
		"privacy": "",
		"botType": "",
		"intents": [{
			"id": 0,
			"name": "",
			"answer": "",
			"nextIntents": [],
			"questions": []
		}]
	}
}
```
In extra würde der eigentliche Bot stehen. Eine Erläuterung der einzelnen Parameter des Responses in extra, ist in POST /bot unter dem Punkt "Parameter" zu finden.
***

# /bot/:id
In diesem Endpunkt gibt es 3 Methoden die angesprochen werden können:
* GET
* DELETE
* PUT

Im Folgenden werden die genauen Definitionen dieser 3 Methoden erläutert:
***
## GET
GET /bot/:id
### Header
* Authentification - Account ID von LiveEngage
### Parameter
* :id - Die ID des Bots
### Erfolg
#### Response
```json
{
	"status": 200,
	"error": false,
	"message": "The bot has been Found!",
	"extra": {
		"name": "",
		"description": "",
		"id": "",
		"privacy": "",
		"botType": "",
		"intents": [{
			"id": 0,
			"name": "",
			"answer": "",
			"nextIntents": [],
			"questions": []
		}]
	}
}
```

In extra würde der eigentliche Bot stehen. Eine Erläuterung der einzelnen Parameter des Responses in extra, ist in POST /bot unter dem Punkt "Parameter" zu finden.
### Fehlschlag
#### Response
```json
{
    "status": 404,
    "error": true,
    "message": "The bot could not be found!",
    "extra": {}
}
```
Wird zurückgegeben, wenn der Bot mit dieser ID nicht existiert.
***
## DELETE
DELETE /bot/:id
### Header
* Authentification - Account ID von LiveEngage
### Parameter
* :id - Die ID des Bots
### Erfolg
#### Response
```json
{
    "status": 200,
    "error": true,
    "message": "The Bot has been deleted successfully!",
    "extra": {}
}
```
### Fehlschlag
#### Response
```json
{
    "status": 404,
    "error": true,
    "message": "The bot could not be found!",
    "extra": {}
}
```
Wird zurückgegeben, wenn der Bot mit dieser ID nicht existiert.
***
## PUT
PUT /bot/:id
### Header
* Authentification - Account ID von LiveEngage
### Parameter
* :id - ID des Bots
* JSON Body:
```json
{
	"status": 200,
	"error": false,
	"message": "The bot has been Found!",
	"extra": {
		"name": "",
		"description": "",
		"id": "",
		"privacy": "",
		"botType": "",
		"intents": []
	}
}
```
Eine genaue Beschreibung der Parameter ist unter POST /bot Parameter zu finden.
### Erfolg
#### Response
```json
{
    "status": 200,
    "error": false,
    "message": "The has been updated Successfully!",
    "extra": {}
}
```
***
# Weitere Endpunkte
# /bot/:id/status
In diesem Endpunkt ist es möglich, den genauen Status des Bots abzurufen. Im folgenden die genaue Erläuterung:
## GET
GET /bot/:id/status
### Header
* Authentification - Account ID von LiveEngage
### Parameter
* :id - Die ID des Bots
### Erfolg
#### Response
```json
{
	"status": 200,
	"error": false,
	"message": "Bot status has been returned.",
	"extra": {
		"status": ""
	}
}
```
"status" kann hierbei: "running", "stopped", "testmode" oder "error" sein.
***
# /bot/:id/start
In diesem Endpunkt ist es möglich, den Bot zu starten. Im folgenden die genaue Erläuterung:
## PUT
PUT /bot/:id/start
### Header
* Authentification - Account ID von LiveEngage
### Parameter
* :id - Die ID des Bots
### Erfolg
#### Response
```json
{
	"status": 200,
	"error": false,
	"message": "The bot has been successfully started!",
	"extra": {}
}
```
***
# /bot/:id/stop
In diesem Endpunkt ist es möglich, den Bot zu stoppen. Im folgenden die genaue Erläuterung:
## PUT
PUT /bot/:id/stop
### Header
* Authentification - Account ID von LiveEngage
### Parameter
* :id - Die ID des Bots
### Erfolg
#### Response
```json
{
	"status": 200,
	"error": false,
	"message": "The bot has been successfully stopped!",
	"extra": {}
}
```
***
# /bot/:id/stop
In diesem Endpunkt ist es möglich, die privacy des Bots einzustellen. Im folgenden die genaue Erläuterung:
## PUT
PUT /bot/:id/privacy
### Header
* Authentification - Account ID von LiveEngage
### Parameter
* :id - Die ID des Bots
* JSON Body
```json
{
	"privacy":""
}
```
privacy - die neue Privacy für den Bot. Zulässig sind: private und public
### Erfolg
#### Response
```json
{
	"status": 200,
	"error": false,
	"message": "The bot has been successfully stopped!",
	"extra": {}
}
```
### Fehlschlag
#### Response
```json
{
	"status": 406,
	"error": true,
	"message": "Privacy type is not acceptable!",
	"extra": {}
}
```