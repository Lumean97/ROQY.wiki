# Die Wahl der MongoDB
Die Wahl ist auf MongoDB deshalb gefallen, weil MongoDB eine einfache Skalierbarkeit hat, hohe Flexibilität und Dokumentenorientiert ist. Tabellen haben ausgedient, MongoDB speichert Datensätze im JSON Format, welches bei diesem Projekt zum Einsatz kommt.

[Tutorial](https://www.tutorialspoint.com/mongodb/)
# Datenbank Modell
Datenbank Modell des Objektes Bot
![Datenbankmodell Bot](https://s1.postimg.org/4yetscja0f/db-modell-bot2.png)

* Bot - Gesamteintrag eines Bots in der Datenbank;
    * name - String - Der Name des Bots.
    * description - String - Die Beschreibung des Bots.
    * img - String - Das Bild des Bots, encodiert in base64.
    * id - String, Primary Key - Die eindeutige ID des Bots; vergeben von LUIS.
    * Intents - Array, Intent - Ein Array an Intents.

* Intent - Eine Absicht die ein User haben kann, Beispiel "password_recovery".
    * id - Number - Die ID des Intents; Vergeben durch das Frontend.
    * name - String - Der Name des Intents.
    * answer - String - Die Antwort die gegeben werden soll, wird dieser Intent erkannt.
    * nextIntents - Array, Numbers - Ein Array an Zahlen, welche jeweils die ID eines möglichen Folgeintents angeben.
    * questions - Array, Strings - Mögliche Fragen mit denen nach diesem Intent gefragt werden kann.