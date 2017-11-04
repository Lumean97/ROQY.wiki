## Was möchte der Kunde?

Eine Weboberfläche, auf die man Bots erstellen kann.
Die Bots werden im Bereich Messaging eingesetzt.

Es ist zu beachten, dass die Konfigurationsoberfläche und die Runtimeumgebung strikt voneinander getrennt ist.
Das "fertige" Programm wird mit der API des Kunden verbunden.

## Programmiersprachen

* Frontend: Vue.js, VueMaterials (Styleguide), Axios (REST)
* Backend: Node.js, MongoDB,...
* Die Bot-Runtime ist auf einem Docker (CE) aufgesetzt, welches auf einem Linux Server betrieben wird.
* Die Datenbank welche für den Dienst benötigt wird ist eine MongoDB. 

Links zu den angegebenen Programmiersprachen finden Sie unter dem Punkt "Downloads"

## Welche Art von Bots werden wir implementieren?

* Welcome-Bot
* FAQ-Bot

### Welcome-Bot

* Bietet eine Anzahl an Antwortmöglichkeiten, aus denen man auswählen kann.
* Abhängig von der Antwort, wird an einen weiteren Bot oder einen menschlichen Agenten übergeben.
* Die Antwortmöglichkeiten sind konfigurierbar.

### FAQ-Bot

* Beantwortet häufige Fragen.
* Frage und Antwortmöglichkeiten sind konfigurierbar.

# Sichten

* Im fortlaufenden Projektgeschehnis können Änderungen an den Sichten und Diagrammen durchgeführt werden.  
Die folgenden Punkte sind also nicht als fix zu betrachten.

## Bausteinsicht  

![](https://s1.postimg.org/532fgoxpj3/Baustein.png)

## Verteilungssicht  

![](https://s1.postimg.org/5e20o0eihb/Sicht.png)

# Aufteilung der Implementierung

## Frontend

### Komponentendiagramm
![](https://s1.postimg.org/2fpqkibtm7/Komponenten.png)

### Flussdiagramm 
![](https://s1.postimg.org/1r98enmfy7/boterstellen.png)
![](https://s1.postimg.org/15zksd6s27/botl_schen.png)

## Backend

/*Diagramme hier einfügen*/
![]()

## Stakeholder
* Kunde LivePerson: LivePerson, Mannheim.  
Dr. Stefan Seedorf, Christian-André Giehl, Simon Pelczer  

* Entwicklerteam: Ravenclaw, Hochschule Mannheim.  
Manuel Schwalm, Moritz Mundhenke, Madrid Dajsinani, Sohebullah Abdi, Özkan Ünlü, David Casparby, Berna Koca, Eva-Marie Uhl, Daria Babco, Anna Deis
* Management: Hochschule Mannheim, Fakultät Informatik.  
Prof. Dr. Peter Kaiser, Prof. Dr. Sven Klaus
* Techniker:LivePerson, Mannheim.  
Mitarbeiter von LivePerson

Kontaktdaten zu den angegeben Personen finden Sie in unserem Projekthandbuch.  
Link zum GoogleDokument: https://docs.google.com/document/d/1Ul5NbZqNpzSh62oxx_xYYbuIcMbxYau4uEnrsrlK3O4/edit

