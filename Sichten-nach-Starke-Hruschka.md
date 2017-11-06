Im fortlaufenden Projektgeschehnis können Änderungen an den Sichten und Diagrammen durchgeführt werden. Die folgenden Punkte sind also nicht als fix zu betrachten!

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
* MVVM-Prinzip:  
![](https://s1.postimg.org/6w5d23hjun/mvvm.png)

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

### Komponentendiagramm
![](https://s1.postimg.org/2fpqkibtm7/Komponenten.png)

### Flussdiagramm 

#### Bot erstellen 
![](https://s1.postimg.org/1r98enmfy7/boterstellen.png)

#### Bot löschen
![](https://s1.postimg.org/15zksd6s27/botl_schen.png)

## Backend

![](https://s1.postimg.org/7xncb9m1gv/Whats_App_Image_2017-10-24_at_12.31.24.jpg)
![](https://s1.postimg.org/9lwp8glbpr/Whats_App_Image_2017-11-03_at_11.39.15.jpg)
![](https://s1.postimg.org/28erdv0bdb/Whats_App_Image_2017-11-03_at_11.39.16_1.jpg)
![](https://s1.postimg.org/2bydbl4r1b/Whats_App_Image_2017-11-03_at_11.39.16.jpg)