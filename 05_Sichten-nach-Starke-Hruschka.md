Im fortlaufenden Projekt können Änderungen an den Sichten und Diagrammen durchgeführt werden. Die folgenden Punkte sind also nicht als fix zu betrachten!

## Bausteinsicht  

![](https://s1.postimg.org/532fgoxpj3/Baustein.png)

### 1.Ebene
* System kommuniziert mit der API vom Kunden
* System verwendet LUIS als Spracherkennung
* System wird von Mitarbeitern und Technikern über GUI verwendet.

### 2.Ebene
* Aufteilung des Systems in zwei Hauptmodule: Frontend und Backend

### 3.Ebene
**Backend**:  
* Zwei Hauptkomponenten: Bot-Runtime und Bot-Config
* MongoDB als Datenbank
* Datenaustausch erfolg über die Datenbank

**Frontend**:  
* [Komponentendiagramm](https://github.com/Lumean97/SEP-Ravenclaw/wiki/05_Sichten-nach-Starke-Hruschka/_edit#frontend)
* MVVM-Prinzip (Siehe auch [What is vue.js](https://vuejs.org/v2/guide/)):  


## Verteilungssicht  

![](https://s1.postimg.org/9a1c535b8v/vert.png)

Unsere Komponente laufen auf einem Docker CE

### Webserver
* Server, auf dem unsere Komponenten laufen.

### Datenbank
* MongoDB
* Kommunikation mittels JSON über TCP/IP

### Bot-Config & Bot-Runtime
* JS-Files 

## Frontend

Das Frontend wird in [Vue Js](https://vuejs.org/v2/guide/) entwickelt und nutzt NodeJS mit [webpack](https://webpack.github.io/) für den Build Prozess. Für das State Management wird [Vuex](https://vuex.vuejs.org/en/intro.html) verwendet, im folgenden als Store bezeichnet.

### Komponentendiagramm
![](https://s1.postimg.org/2fpqkibtm7/Komponenten.png)

### Bot Config Komponenten
![Komponentensicht](https://i.imgur.com/B3iUOY9.png)

#### Dateien
* Store : [Index.js](https://github.com/Lumean97/SEP-Ravenclaw/blob/master/botconfig-frontend/src/store/index.js)
* Komponenten : [Github](https://github.com/Lumean97/SEP-Ravenclaw/tree/master/botconfig-frontend/src/components)

#### Ablauf beim Erstellen von einem Bot
* Bot-Overview und Bot-Config bilden das Bindeglied für das erstellen eines Bots
* Es ist vorgesehen eine Simple und Extended Version in der Bot-Config hinzuzufügen.  
_Wie diese Option umgesetzt wird ist momentan unklar!_
* Datenabruf-/änderung erfolgt über den Store
* Store kommuniziert mit dem Backend über REST-Schnittstellen

### Flussdiagramm 

#### Bot erstellen 
Bot erstellen kann als Use-Case im [Pflichtenheft](https://docs.google.com/document/d/1Nk85c7u1VBLfIS13B5kJk4_VFZUyTqShVaU_qVJKoyc/edit#heading=h.7d33hcmxdjcs) in Kapitel 4.2.1 gefunden werden
![Bot erstellen](https://i.imgur.com/k3sjezl.png)

Dateien : [BotOverview.vue](https://github.com/Lumean97/SEP-Ravenclaw/blob/master/botconfig-frontend/src/components/BotOverview.vue) [BotCreator.vue](https://github.com/Lumean97/SEP-Ravenclaw/blob/master/botconfig-frontend/src/components/BotCreator.vue)

## Backend

![](https://s1.postimg.org/7xncb9m1gv/Whats_App_Image_2017-10-24_at_12.31.24.jpg)
Eine grobe erste Version eines Klassendiagramms für das Backend. Der configuratorService stellt hierbei den Punkt für die REST Schnittstellen dar. Die Botconfig und die Runtime kommunizieren nicht direkt; Nur über den DBConnector. Gibt es Änderungen, so soll diese in den DBConnector geschrieben werden. Durch regelmäßiges auslesen von der Datenbank soll festgestellt werden, was geändert wurde. Dies wird mit Observern für jeden Bot gelöst.

Jeder Bot hat hierbei seinen eigenen Observer, welcher den Eintrag in der Datenbank überwacht.
![](https://s1.postimg.org/154zmd2we7/Bildschirmfoto_2017-11-07_um_10.33.33.png)

#### deleteFromDB ( request ) 
Betrifft: [botconfig-backend/modules/dbconnector.js](https://github.com/Lumean97/SEP-Ravenclaw/blob/master/botconfig-backend/modules/dbconnector.js)
In dieser Funktion kann etwas gelöscht werden. Hierfür muss folgendes JSON übergeben werden:

```json
{
"botId":"",
"intentId":""
}
```
* botId - die ID des Bots auf welchem zugegriffen werden soll.
* intentId (optional) - die ID des Intents welcher gelöscht werden soll. Wird diese nicht übergeben, so soll der Bot welcher in der botId angegeben ist gelöscht werden.
![](https://s1.postimg.org/52klouymen/Bildschirmfoto_2017-11-07_um_10.33.16.png)

#### writeToDB ( request ) 
Betrifft: [botconfig-backend/modules/dbconnector.js](https://github.com/Lumean97/SEP-Ravenclaw/blob/master/botconfig-backend/modules/dbconnector.js)
In dieser Funktion können neue Daten in die DB geschrieben werden. Hierfür muss folgendes JSON übergeben werden:
```json
{
"botId":"",
"intentId":"",
"data":{} 
}
```
* botId - die ID des Bots auf welchem zugegriffen werden soll.
* intentId (optional) - die ID des Intents auf welchem zugegriffen werden soll. Wird diese nicht übergeben, so soll der Bot welcher in der botId angegeben ist überschrieben werden mit "data".
* data - Daten welche eingefügt werden sollen. Diese können entweder der eigentliche Bot sein, oder ein Intent. Will man beispielsweise den Namen eines Intents ändern, so muss der selbe Intent, mit neuem Namen in data übergeben werden.
![](https://s1.postimg.org/71gsf7i9zj/Bildschirmfoto_2017-11-07_um_10.33.25.png)

#### readFromDB ( request )
Betrifft: [botconfig-backend/modules/dbconnector.js](https://github.com/Lumean97/SEP-Ravenclaw/blob/master/botconfig-backend/modules/dbconnector.js)
In dieser Funktion können  Daten aus der DB gelesen werden. Hierfür muss folgendes JSON übergeben werden:
```json
{
"botId":"",
"intentId":""
}
```
* botId (optional) - die ID des Bots welcher zurückgegeben werden soll, oder auf den zugegriffen werden soll. Wird dieser Wert nicht übergeben, so sollen alle Bots zurückgegeben werden.
* intentId (optional) - die ID des Intents welcher zurückgegeben werden soll. Wird dieser Wert nicht übergeben, so soll der Bot welcher in botId definiert wurde übergeben werden (sofern dieser übergeben wurde, ansonsten sollen alle Bots zurückgegeben werden.)

![](http://www.sep-ravenclaw.de/pics-for-wiki/Observer_Lifecycle.png)
#### Observer Lifecycle
Hier ist der Observer Lifecycle dargestellt; Das Diagramm sollte soweit selbst erklärend sein, lediglich "Compare oldData with newData" wird im folgenden Flowchart erklärt:

![](http://www.sep-ravenclaw.de/pics-for-wiki/Compare_oldData_with_newData.png)
##### Compare oldData with newData
Betrifft: [botconfig-backend/modules/observer.js (Zu erstellen im Branch)](https://github.com/Lumean97/SEP-Ravenclaw/tree/master/botconfig-backend/modules)
Idee ist 2 Listen anzulegen. Zum einen eine Liste mit den "alten" Bots, und eine mit den "neuen" Bots. Hier wird dann zuerst verglichen, ob die Bots in newData auch in oldData vorhanden sind. Wenn ja, werden diese aus beiden Listen entfernt!
Sollte ein Eintrag in newData gefunden werden, der aber nicht in oldData gefunden werden kann, so muss dieser Eintrag der Runtime durch addBot(nextBot) hinzugefügt werden.
Sobald newData leer ist, muss noch geschaut werden, ob oldData leer ist.
Falls nein, so muss jeder Bot der nun noch in oldData ist aus der Runtime mit deleteBot(nextBot) entfernt werden.

Zuletzt wird noch oldData mit den von der Datenbank gefetchten Daten ersetzt, damit diese im nächsten Zyklus verglichen werden können.