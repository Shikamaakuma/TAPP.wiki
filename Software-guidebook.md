# Kontext
TAPP ist eine Web-App für Trainingspersonen von Gruppen oder Clubs. Sie ermöglicht den Nutzern das Fähigkeitsniveau aller Teilnehmenen für einzelne Techniken zu sehen, welche Techniken sie gerade trainieren und welche sie schon perfekt beherrschen. Das Ziel ist es eine einfach zu nutzende Übersicht für Trainingspersonen zu erschaffen, die es ermöglicht den Fortschritt der Turnenden einfach und zuverlässig untereinander zu teilen.

Die Konzeption als Web-App ermöglicht es den Trainingspersonen sich einfach auf jedem beliebigen Gerät mit Webbrowser und Internetzugang einzuloggen. 

Auf dem Markt sind schon viele verschieden Apps verfügbar, die das Sporttraining unterstützen sollen. Die meisten von ihnen fokussieren sich jedoch nur auf Selbsttraining. Eine App, die die geforderten Eigenschaften besitzen würde, richtet an eine professionelles Umfeld und könnte von einem Amateurclub kaum finanziert werden. TAPP richtet sich an reine Amateur-/Hobby-Clubs bis zu solchen, die man als halbprofessionell bezeichnen könnte.  

TAPP kann zum Beispiel problemlos von einem Trampolinclub benutzt werden oder auch von einer Gruppe Freunde, die jede Woche klettern geht.

# Ziele and Funktionsübersicht
TAPP bietet ein Web-Interface für die Trainingspersonen einer Gruppe. Es bietet eine Übersicht über alle Mitglieder, eine Übersicht über alle Techniken (Skills), eine Detail-Ansicht für jedes Mitglied und Technik und ein Trainingsmodus. 
In der Mitgliederübersicht werden nur die wichtigsten Details jedes Mitgliedes angezeigt und Mitglieder können hinzugefüght und entfernet werden. Geht man auf die Mitglieder-Detailansicht, sieht die Trainingsperson welche Skills das Mitglied schon beherrscht, momentan lernt und welche in den nächsten Wochen/Monaten erlernt werden sollen. In ähnlicher Weise ist gibt es für die Skills eine Übersicht [View Skills](https://github.com/Shikamaakuma/TAPP/wiki/Project-definition#uc03-view-skills) und eine Detail-Ansicht. In der Übersicht können neue Skills hinzugefügt werden oder alte bearbeitet werden. 
In der Detailansicht, kann der Trainer eine bessere Beschreibung des Skills sehen, welcher Skill als Grundlage für den gerade geöffneten Skill dient und welche auf diesem Skill aufbauenden Skills verfügbar sind. 
An einem einfachen Beispiel erklärt: Um einen gebückten Rückwärtssalto zu beherrschen, sollte der Trampolinspringer zuerst einen gebückten Sprung beherrschen. Sobald er den gebückten Rückwärtssalto beherrscht, könnte er sich dann dem Training des doppelten gebückten Rückwärtssaltos widmen. 

Um den Trainern mehr Einblick zu gewähren, sind für jeden Skill, wenn er von der Athletenansicht aufgerufen wird, mehr
Informationen verfügbar.
Jedes Mitglied hat für jeden Skill einen erreichten Level (0-9) und allenfalls auch einen Kommentar. Der Level kann
mit der Zeit angepasst werden und hilft dem Trainer zu sehen, wo das Mitglied noch Trainingsbedarf hat.


Der Trainings-Mode in TAPP erlaubt es dem Trainer bestimmte Mitglieder für eine Trainingssession (siehe auch [Training-Session](https://github.com/Shikamaakuma/TAPP/wiki/Project-definition#uc01-run-training-session)) auszuwählen. 
In einer solchen Session wird die Detailansicht eine Teammitglieds gezeigt. Per Tastendruck kann leicht zum nächsten Mitglied
gewechselt werden. Der Trainer kann hier direkt auf die Skills zugreifen, Kommentare erfassen und den Skilllevel für das
entsprechende Teammitglied anpassen.

TAPP ist ein Erfolg, falls der Trainer mehr Über- und Einblick über bzw. in die Gruppe erlangt und die Trainingszeit
optimal gestalten kann. TAPP müsste von vielen Gruppen und Vereinen verwendet werden und entsprechend monetarisiert werden (Abo oder Werbung), damit sich die Entwicklung und Betrieb finanziell lohnen würde. Dies ist momentan nicht geplant. 
Die App wurde jedoch so aufgebaut, dass neue Skills einfach hinzugefügt werden können, so dass verschiedenste Sportarten
unterstützt werden können.


# Qualitätsattribute
## Performanz
Mit 50 gleichzeitigen Benutzern sollten Seiten und Requests innerhalb von einer Sekunde geladen und behandelt werden.
##  Skalierbarkeit
TAPP sollte mindestens folgende Datenmengen handhaben können:
>- 100 gleichzeitigen Benutzer
>- 1000 Benutzer Total
>- 100 Sportarten
>- 200'000 Techniken
## Verfügbarkeit
TAPP sollte eine 95% Verfügbarkeit haben.
## Security
TAPP muss mindestens einen Role-Based Access für verschiedene Organisationen zur Verfügung stellen.  
## Erweiterbarkeit
Es muss möglich sein in TAPP innerhalb von 2 Minuten neue Sportarten, Benutzer oder Techniken zu erfassen.
Für ein detaillierteres RBAC / mehr Sprachen sollte geplant werden.
## Zuverlässigkeit
Die Daten, die TAPP zur Verfügung stellt, müssen alle dem Entsprechen, wie sie eingespiesen wurden. Wir können aber die Korrektheit der Daten nicht garantieren, da viele Daten von Benutzern eingegeben werden.
## Failover/Disaster Recovery Ziele
TAPP sollte immer ein Backup auf einem separatem physischen Gerät haben, dass höchstens 24 Stunden alt ist.
## Internationalisierung
TAPP wird zu Beginn nur auf Englisch angeboten. 
## Zugänglichkeit
TAPP muss als Web-App auf Workstations, Laptops, Handys und Tablets dargestellt werden können und über das Internet erreichbar sein. Folgende Browser sollen in Betracht gezogen werden:
>- Chrome
>- Firefox
>- Edge

# Bekannte Beschränkungen
## Zeit
Ein Prototyp der Webapp sollte bis 28.05. stehen.
## Grösse des Entwicklungsteams
Es arbeiten zur Zeit 6 Entwickler am Projekt.
## Finanzielle Einschränkungen:
Es wird grundsätzlich mit Opensource/Free/von der ZHAW zur Verfügung gestellten Resourcen gearbeitet. Ansonsten brigen wir keine eigenen finanziellen Mittel ein.

# Verwendete Prinzipien
Folgende Prinzipien werden in unserer App verwendet:
* Single responsibility principle
* Code-Wiederholungen vermeiden (DRY principle)
* Hohe Kohäsion, minimale Kopplung
* Keine Businesslogik in den Views
* Kein Datenbankzugriff aus Views, Object-Relational Mapping wird über Jakarta Persistence API (JPA)/Hibernate gehandhabt.
* Ein Schichtmodell, das aus Model, Repository (von Model zu DB), Controller (von Repository zu View) und Views besteht

# Architektur

## System
![structurizr-1-Diagram1(2)](https://github.com/Shikamaakuma/TAPP/assets/80001705/6e6a1913-aabe-4d7f-a50f-c35c3db99bbb)
> **_NOTE:_**  Rote Komponenten sind geplante Elemente für weitere Phasen.



## Container
![structurizr-1-Containers_All(2)](https://github.com/Shikamaakuma/TAPP/assets/80001705/cc70e425-5cff-4a90-8902-3912163b0170)
> **_NOTE:_**  Rote Komponenten sind geplante Elemente für weitere Phasen.

Die Applikation besteht aus drei Hauptkomponenten, dem Frontend, dem Backend und der Datenbank.  
 

## Component

### Frontend
![structurizr-1-Components(2)](https://github.com/Shikamaakuma/TAPP/assets/80001705/01fe269d-e772-44ef-bd12-be051aaf6995)
> **_NOTE:_**  Rote Komponenten sind geplante Elemente für weitere Entwicklungsphasen.

Das Frontend ist gemäss den Standards von Flutter aufgebaut. Die Komponenten der UI sind die Views, welche das Ausehen der UI beschreiben. Jede View hat einen Controller und eine View hört auf Änderungen der Daten in diesem. Ein Controller lädt die benötigten Daten aus einem Service und hört auf Änderungen in diesem. Müssen diese Daten durch eine Aktion geändert werden, geschieht dies über ein Feature. Dieses lädt oder sendet die Daten durch einen API Provider an das Backend, speichert sie mit einem LocalStorageProvider lokal und ändert die Daten im Service.

### Backend
![structurizr-1-Api](https://github.com/Shikamaakuma/TAPP/assets/80001705/ae610b85-37da-42cc-9f0e-b6b52904e5dc)

Das Backend ist gemäss den Standards von Spring Boot aufgebaut. Das Schema der Datenbank wird durch die Models mittels Jakarta Persistence API (JPA) definiert und durch Hibernate automatisch in der PostgreSQL-Datenbank erstellt. Repositories stellen ein Interface für die Datenbankabfrage mittels JPA bereit. Jedes Model besitzt einen Controller, in dem die REST-Endpoints mittels Spring Boot Framework definiert sind.


# Externe Schnittstellen

Zur Kommunkation zwischen Backend und Frontend wird eine REST-Schnittstelle bereitgestellt.  
Dies ermöglich es, das Frontend beliebig zu wählen, ohne dass Anpassungen am Backend notwendig wären.   
Einzige Voraussetzung ist dabei natürlich, dass das Frontend auch über eine REST-Schnittstelle kommunizieren kann.   
Die Kommunikation erfolgt synchron.    
Die Daten werden als JSON Objekte ausgetauscht. Auch Bilder können so übertragen werden.
  
Der Aufbau der URL folgt dem Prinzip:   
> https://{Server-IP}/api/v{versionsnummer}/konkrete_anfrage  
  
Bei den meisten Anfragen muss die zugehörige tenant ID (Club ID) mitgeschickt werden, also z.B.   
> POST   https://{Server-IP}/api/v1/{tenant_id}/add_athlete
 
für das Hinzufügen eines neuen Athleten.  
Dies darum, da nach dem Implementieren einer Benutzerverwaltung den Nutzern der App nur der Zugriff auf die eigenen Athleten erlaubt sein soll.   
Würde die Eigentschaften des eben hinzugefügte Athlet geändert werden, so wäre der Befehl:

> POST https://{Server-IP}/api/v1/{tenantID}/athletes/{athleteID}

Die http-Methoden werden dabei wie folgt eingesetzt:  

* GET: Für datenabrufende Anfragen  
* POST: Für Anfragen, die Modelle neu hinzufügen oder bestehende Modelle modifizieren
* DELETE: Für Anfragen, die Daten (Modelle) löschen 

Die POST-Methoden sind, im Gegensatz zu GET und DELETE, nicht idempotent.
 
Bei einer Weiterentwicklung wäre es konsequenter UPDATE für das modifizieren von Modellen zu verwenden. Ausserdem müssten die Pfade konsequenter umgesetzt werden. Zum momentanen Zeitpunkt wird bei einigen Abfragen /{tenantID}/athlete/{athleteID} eingesetzt bei anderen jedoch 
/{tenantID}/athletes/{athleteID}. Der Grundgedanke athlete einzusetzen, wenn es nur einen Athleten betrifft und athletes, falls mehrere betroffen sind/sein können, wurde nicht konsequent umgesetzt, darum wäre es besser auf nur eine Form zu setzen. Dies würde die Benutzung  der API intuitiver gestalten. Zusätzlich wäre es sinnvoll, die Modellnamen konsequent zu verwenden, also z.B. immer 
> https://{Server-IP}/api/v1/{tenantID}/**athlete**/....   

für Abfragen, die das Model Athlete betreffen.  

Änderungen am Interface müssen mit den Frontend-Entwicklern abgesprochen werden. Bei einem produktiven Betrieb mit externen Frontendbetreibern könnten Änderungen der Abfrage-URL parallel mittels neuen Versionsnummern erfolgen. Ein API-Nutzer müsste so nicht sofort umstellen, sondern hätte Zeit allfällige Anpassungen am Frontend vorzunehmen. Der Betrieb der REST-Schnittstelle erfolgt nach dem Best-Effort-Prinzip und hat kein SLA.

REST-Zugriffe erfolgen momentan unauthentifiziert. Eine Benutzerauthentifzierung, mit der die API-Zugriffe beschränkt werden könnten, ist für einen nächsten Entwicklungsschritt geplant.


# Data
Das Datenmodel ist relativ simpel:
![DB_Diagramm drawio](https://github.com/Shikamaakuma/TAPP/assets/43117363/bcf4eeef-2a66-4cf2-b9a5-555313812dfd)


Gespeichert werden die Daten auf unserem Server an der ZHAW.
Da wir zur Zeit nur mit Testdaten arbeiten, haben wir Data Ownership noch nicht definiert.
Auch Archivierungs- und Backup-Strategie gibt es noch keine.

# Infrastrukturarchitektur
Für die Infrastruktur wurde ein virtueller Server mit Ubuntu 22.04 verwendet. Dieser wird bei der ZHAW mittels *OpenStack* gehostet.

Die virtuelle Maschine besteht aus folgenden Hardware-Komponenten:
 - 2 virtuelle Prozessoren
 - 1 virtuelle Disk mit 160GB
 - 4GB Arbeitsspeicher

Im Umfang dieses Projektes wurde auf eine Umsetzung von Backuplösungen des Servers verzichtet, da es den Rahmen gesprengt hätte.

Mögliche Ansätze für eine Backuplösung auf dem Server wäre das Verwenden von LVM. Hiermit gäbe es möglich, für die Applikation einen eigenen "Diskpool" zu erstellen und davon regelmässig Snapshots generieren.
Mit LVM gäbe es auch die Möglichkeit Datenreplizierung mittels verschiedenen RAID-Leveln zu verwirklichen, um keine Datenverluste bei Defekten von Festplatten sicherzustellen.
Für den Fall, dass der gesamte Server nicht mehr funktioniert, hätte an eine Backuplösung wie zum Beispiel mittels Tivoli Storage Manager (TSM) verwirklicht werden können. Damit liessen sich periodisch gesamte Server sichern und wiederherstellen.

Auf Seite des Projektteams sind Matthias Koch und Oliver Wiedler für den Server verantwortlich. Für Änderungen an der (virtuellen) Hardware müsste Gerald Perellano kontaktiert werden.

Um den Server nach aussen möglichst abzusichern, sind lediglich die Ports 22 (SSH), 8080 (Applikation Tapp) und 9000 (Jenkins) offen.

Die Applikation läuft mit einem eigenen User, so dass dieser lediglich auf die für die Applikation vorgesehenen Dateien zugreifen kann.
Das Starten und Stoppen der Java-Applikation *Tapp* verläuft mittels systemd.

# Installation
Die Java-Applikation läuft mittels Spring Boot und somit wird zum Start der Applikation ein Tomcat-Server gestartet.
Die dazugehörige Datenbank wird im Umfang dieses Projektes auf demselben Server installiert.

Die genauen Installations- und Konfigurationsdetails können der [Installationsanleitung](https://github.com/Shikamaakuma/TAPP/blob/documentation/doc/installation-guide.md) entnommen werden.

Das Deployment funktioniert automatisiert. GitHub-Actions wird hauptsächlich für die Durchführung der automatisierten Tests verwendet.
Dank eines Push-Triggers wird dann automatisch auf dem Server mittels Jenkins ein Gradle Build durchgeführt und auf dem Server deployed. Im Umfang dieses Projektes wird der Dev-Branch als Trigger angezogen, dies würde natürlich bei Weiterführung des Projektes auf den Main-Branch geändert werden, um lediglich diese Änderungen zu deployen.

Durch das, dass alle zuvor generierten Versionen von *TAPP* auf dem Server kopiert und abgespeichert werden, kann bei einem Fehlerhaften Release mit nur wenig Aufwand eine vorherige Version aufgeschaltet werden.

Um den Ablauf des automatischen Deployments etwas zu visualisieren, unten ein Ablaufdiagramm.

![deployment](https://raw.githubusercontent.com/Shikamaakuma/TAPP/documentation/doc/deployment.png)

# Testing
Die API wird Mittels POSTMAN getested. Grundsätzlich werden bei allen Schnittstellen der API die Grundfunktionalität (Positive tests/ gibt ein korrektes Request die erwartete antwort) getested. Bei Feldern mit Validierungsbedarf (Wie z.b. E-Mail adressen) wird ausserdem noch getested ob falsche requests abgelehnt werden.

# Operation und Support
Da *TAPP* mittels Systemd läuft, werden automatisch alle geloggten meldungen mittels *journalctl* auffindbar sein.

Überwachungen über das System sind aktuell keine Implementiert. Aktuell sind unsere Kunden die Informationsquelle, ob das System funktioniert oder nicht, muss aber natürlich durch das weiterführen des Projekts dringend erledigt werden.

Manuelle Administrationsaufgaben treten vor allem für regelmässige Systemupdates des Servers auf. Falls konfigurationen von *TAPP* verändert werden, muss es mittels ```systemctl restart tapp``` neu gestartet werden.
Bei einem Serverneustart wird durch systemd automatisch dafür gesorgt, dass auch die Applikation wieder hochfährt.


# Decision Log

Für das automatische Deployment setzen wir auf eine Kombination von Github Actions und Jenkins. Die Verwendung von Github Actions dient des Testings und somit der Kontrolle, bevor Branches gemerged werden. Zusätzlich wird Github Actions auch für die [statische Code-Analyse](https://sonarcloud.io/project/overview?id=Shikamaakuma_TAPP) eingesetzt, was nicht so leicht mit Jenkins gemacht werden konnte.
Der Einsatz von Jenkins war nicht unumstritten, da viele, oder eventuell sogar alle, der Funktionalitäten auch mit Github Actions möglich wären. Da schon Erfahrung mit Jenkins im Team vorhanden ist, haben wir uns entschieden, auch Jenkins einzusetzen. Da das automatische Deployment so funktioniert, sahen wir keinen Grund mehr nur noch auf Github Actions zu setzen.

Als Frontend setzen wir Flutter ein. Ursprünglich wollten wir Node.js einsetzen, waren dann aber unsicher, ob wir überhaupt ein zusätzliches Frontend benötigen. Es ist ja auch möglich die View direkt mit Spring Boot zu erstellen, was wir für einen ersten Test auch gemacht haben. Da ein Teammitglied sich für Flutter als Frontend eingesetzt hat, und auch entsprechende Erfahrung damit besitzt, haben wir uns schliesslich dafür entschieden, nachdem ein Test damit erfolgreich verlaufen ist. Vorteil dabei ist, dass die Bedienoberfläche ohne grossen zusätzlichen Aufwand gut aussieht.    

Für die Kommunikation zwischen zwischen Frontend und Backend setzen wir auf eine REST Schnittstelle. Sie ermöglicht den flexiblen Einsatz von anderen Frontends, lässt sich gut testen ohne Frontend z.B. über Postman. Dokumentation ist einfach möglich (IntelliJ -> Actions for URL -> show of all endpoints of module)
  
Für die Datenbank wird PostgreSQL verwendet. Alle Teammitglieder haben Erfahung damit, es skaliert gut und arbeitet problemlos mit Hibernate und damit Spring Boot zusammen.
  
Spring Boot wird als Framework verwendet. Es ist gut dokumentiert, wird sehr häufig eingesetzt (viele Tutorials etc.) und erleichtert das Erstellen einer REST-Schnittstelle und die Kommunikation mit der Datenbank.
   
Als Backend-Programmiersprache wird Java 17 verwendet. Alle Teammitglieder sind vertraut damit und es gibt gute Frameworks dafür.  

Unsere App soll als Web-App entwickelt werden. Dies ermöglicht einen unkomplizierten Einsatz auf allen Geräten, die über einen Browser und eine Internetverbindung verfügen.



 
