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
Jedes Mitglied hat für jeden Skill einen erreichten Level (1-5) und allenfalls auch einen Kommentar. Der Level kann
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
TAPP muss als WebApp auf Workstations, Laptops, Handys und Tablets dargestellt werden können und über das Internet erreichbar sein. Folgende Browser sollen in betracht gezogen werden:
>- Chrome
>- Firefox
>- Opera
>- Edge
>- Safari

# Constraints
## Zeit
Ein Prototyp der Webapp sollte bis 28.05. stehen.
## Grösse des Entwicklungsteams
Es arbeiten zur Zeit 6 Entwickler am Projekt.
## Finanzielle Einschränkungen:
Es wird grundsätzlich mit Opensource/Free/von der ZHAW zur Verfügung gestellten Resourcen gearbeitet. Ansonsten haben wir keine finanziellen Mittel.

# Principles
>Dieses Kapitel beinhaltet eine Liste von Softwareentwickungsprinzipien, die in diesem Projekt
angewendet werden. Hier sollen die wichtigen Prinzipien nochmals explizit und allen Teilneh-
mern bewusst gemacht werden. Wenn es bestehende übergreifende Policies gibt, kann man
darauf verweisen.  
>
>Typische Beispiele für SWE-Prinzipien sind:
>- Verwendung von SOLID (Single responsiblity principle, Open/Closed principle, Liskov substi-
tutions principle, Interface segregation principle, Dependency Inversion principle)
>- DRY (don't repeat yourself)
>- Hohe Kohäsion und minimale Koppelung
>- Verwendung von Schichtmodellen
>- Keine Business Logik im Views
>- kein Datenbankzugriff aus Views, Verwendung von ORM
>- Hollywood-Prinzip (don't call us, we call you)
>- Alle Komponenten sind stateless,
>- Ansatz für Fehlerbehandlung,
>- etc.
>
>Dieses Kapitel muss in jedem Software-Guidebook mehr oder weniger ausführlich enthalten sein.

# Architecture
>Hier soll eine Übersicht ("Big Picture") über die Struktur der Software bzw. des Systems gegeben
werden. Traditionelle Architekturansätze sprechen von "konzeptioneller Ansicht" oder "logischer 
Struktur", was oft zu Verwirrungen führt, z.B. ob auch Implementationsdetails wie die verwende-
ten Technologien enthalten sein sollen oder nicht.
Für eine sinnvolle Gliederung in verschiedene Ebenen empfehlen wir den C4 Ansatz:
>- Context/System-Diagramm  
Ein Übersichtsdiagramm, welches das System und seine Abhängigkeiten und Aktoren zeigt.
>- Container-Diagramm  
Zeigt eine Übersicht der verwendeten Technologien. Ein Container repräsentiert eine Lauf-
zeitumgebung (z.B. Java App-Server, .NET, Ruby-Prozess, ...) in dem ein Teil ihres Pro-
grammes läuft oder einen Datenspeicher (Datenbank, Filesystem, ...). Für die Kommunikation
zwischen Containern wird normalerweise ein definiertes API verwendet (z.B. REST, RMI,
JDBC, Messaging-Service, ...)
>- Component-Diagramm  
Für jeden Container kann ein Komponenten-Diagramm gezeichnet werden, in welchem die
Schlüsselkomponenten und ihre Beziehung untereinander dargestellt sind. Componenten de-
finieren logische Kombination von Klassen, die zusammen eine bestimmte logische Funktio-
nalität anbieten (z.B. Logging, Security, ...). Die Schnittstelle zwischen Componenten ist typi-
scherweise ein Interface (Interface-Klasse).
>- Class-Diagramm (Klassendiagramm) - optional  
Dies ist die tiefste Ebene, in welcher das Zusammenspiel von Klassen innerhalb einer Com-
ponente visualisiert wird. Dies ist eine optionale Ebene, die nur verwendet wird um ganz spe-
zifische Spezialitäten zu dokumentieren.  
>
>Die ausführliche Idee und Beschreibung finden sie im Referenzbuch "Software-Architecture for
Developers" [Simon Brown, Leanpub, 2015], Kapitel "C4: context, containers, components and
classes".  
Dieser Ansatz stellt sicher, dass jeweils nur Elemente auf der konzeptionell gleichen Ebene mit-
einander interagieren, sowie eine klare Trennung der Verantwortlichkeit und die Verwendung
definierte Schnittstellen sichergestellt werden. Zudem kann man zwischen den verschiedenen
Ebenen wechseln, um entweder mehr Details oder eine bessere Übersicht zu erhalten.
Die Diagramme sollten durch eine kurze Erläuterung des gezeigten und einer kurzen Zusam-
menfassung für jeden Container/Componenten ergänzt werden.
>
>In diesem Kapitel soll die Architektur so zusammengefasst werden, dass folgende Fragen be-
antwortet werden:
>- Wie sieht die Übersicht (10km Vogelperspektive) aus?
>- Ist die Struktur klar?
>- Zeigt sie die wesentlichen Container und Technologien?
>- Zeigt sie die wesentlichen Komponenten und deren Interaktion?
>- Was sind die Schlüsselschnittstellen (API)? Nach aussen und zwischen den Komponenten.
>
>Dieses Kapitel muss in jedem Software-Guidebook enthalten sein.


## System
![systemcontext](https://user-images.githubusercontent.com/80001705/229345805-a12a6a4e-5861-46d5-aa13-6a1b3f68d0eb.png)

## Container
![container](https://user-images.githubusercontent.com/80001705/229345938-71b744f5-4bc3-46cb-97fa-ad0aab00adb4.png)


# External Interfaces
>Schnittstelle, insbesondere externe, sind oft die risikoreichsten Elemente einer Software. Es ist
deshalb oft sinnvoll zusammenzufassen, welche Interfaces wie verwendet werden.  
Folgende Fragen sollte diese Sektion beantworten:
>- Was sind die externen Schlüssel-Schnittstellen?
>- Externe Schnittstellen, die Sie konsumieren
>- APIs die Sie für externe Systeme anbieten
>- Dateien, die sie exportieren/importieren
>- Wurde die Schnittstelle aus technischer Sicht durchdacht?
>- Technische Definition
>- Kommunikationsparadigma (REST, RPC, Pub/Sub)
>- Nachrichtenformat
>- Synchron/asynchron
>- Sind asynchrone Nachrichten garantiert?
>- Ist das Interface Idempotent?
>- Wurde die Schnittstelle aus nicht technischer Sicht durchdacht?
>- Wer ist zuständig (Ownership)
>- Wie werden Änderungen am Interface gehandhabt?
>- Sind SLAs vorhanden?
>
>Dieses Kapitel muss enthalten sein, sofern externe Schnittstellen konsumiert oder angeboten
werden.


# Code
>Obwohl andere Sektionen die Softwarearchitektur beschreiben, will man manchmal ein paar
wichtige oder komplexe Implementationsdetails erläutern. Dafür ist diese Sektion gedacht.
Die Beschreibung der Details soll kurz und knapp gehalten werden. Lieber ein paar Minuten ein-
setzen um ein vereinfachtes Ablauf oder Sequenzdiagramm zu zeichnen anstelle von aufwändi-
ge Beschreibungen.
Beispiele:
>- Kurzbeschreibung eines in House Framework
>- Data-Binding Ansatz
>- Wichtige Elemente des Domänen-Models
>- Konfigurationsmechanismus
>- Exception-Handling und Logging-Ansatz
>- etc.
>
>Dies ist ein optionales Kapitel, das nur verwendet wird, wenn notwendig. Bei komplexeren Sys-
teme jedoch sehr häufig der Fall.


# Data
>In den bisherigen Sektionen war der Fokus nicht primär auf die Daten gerichtet, obwohl diese in
modernen Systemen eine essenzielle Rolle spielen. Ziel dieser Sektion ist die Informationen zu
dokumentieren, die aus Datenperspektive wichtig sind.
Auch hier soll jede Sektion kurzgehalten werden. Eventuell ein Entity-Relationship Diagramm,
wenn es dem Leser hilft.
>- Wie sieht das Datenmodell aus?
>- Wo sind die Daten gespeichert?
>- Wer ist verantwortlich für die Daten (Ownership)?
>- Was ist das Mengengerüst? Wie viel welcher Daten fallen an?
>- Archivierung und Backup Strategien
>
>Dies ist ein optionales Kapitel, das nur verwendet wird, wenn notwendig. Bei Daten-getriebenen
Systemen jedoch sehr häufig der Fall.

# Infrastructure Architecture
>Während der grösste Teil des Guidebooks sich mit der Software selber beschäftigt, wird hier die
physikalische/virtuelle Infrastruktur, in welche die Software installiert und betrieben wird be-
schrieben.
Folgende Fragen sollten hier behandelt werden:
>- Ist eine klare Infrastruktur Architektur vorhanden?
>- Welche Hardware (virtuell oder physikalisch) wird dazu verwendet?
>- Ist Redundanz, Failover und Disaster-Recovery vorgesehen?
>- Ist die Skalierung der Infrastruktur bekannt?
>- Wer ist zuständig für Support und Unterhalt der Infrastruktur?
>- Wer ist verantwortlich für die Ressourcen (Ownership)?
>- etc.
>
>Sehr oft enthält dieses Kapitel ein Infrastruktur/Netzwerk-Diagramm, welches die verschiedenen
Hardware/Softwarekomponenten beschreibt und aufzeigt wie diese zusammenhängen.
Dieses Kapitel sollte in jedem Software-Guidebook enthalten sein.

# Deployment
>In diesem Teil wird das Mapping zwischen Software (e.g. Containern aus Software-Architektur
Sektion) und der Infrastruktur beschrieben.
Folgende Fragen soll hier beantwortet werden:
>- Wie und wo wird die Software installiert und konfiguriert?
>- Was ist die Deployment / Rollback Strategie?
>- Ist das Deployment automatisiert?
>- Sind die Anleitungen für die Installation vorhanden und aktuell?
>- Welche Optionen müssen konfiguriert werden und was ist deren Bedeutung?
>
>Varianten:
>- Tabelle welche das Mapping zwischen Software-Container und Infrastruktur zeigt
>- Deployment-Diagramm (modifiziertes Diagramm aus der Infrastruktur-Architektur, das 
aufzeigt, wo welche Komponente installiert wird)
>
>Hier sollte alle Information oder Referenzen vorhanden sein die dem Operations-Team Installati-
on und Upgrade des Systems ermöglichen.
Die Installations/Deployment-Sektion sollte in jedem Fall im Guidebook enthalten sein.

# Operation und Support
>Nahezu alle Systeme müssen betrieben und gewartet werden. Deshalb sollte auch eine dedizier-
te Sektion dazu im Guidebook enthalten sein die explizit beschreibt, wie die Systeme überwacht,
betrieben und administriert werden müssen.
Folgende Fragen sollten in diesem Teil angesprochen werden:
>- Ist definiert, welche Überwachungs- und Support-Funktionen die Software unterstützt?
>- Wie wird das auf allen Schichten der Anwendung sichergestellt?
>- Wo werden Fehler und Statusinformationen gelogged?
>- Wie werden die Daten/Logs ausgewertet/aufbewahrt?
>- Gibt es manuelle Administrationsaufgaben?
>- Muss bei einer Konfigurationsänderung das System neu gestartet werden?
>- etc.
>
>Der Operation und Support Teil sollte im Guidebook auf jeden Fall enthalten sein.


# Decision Log
>Schlussendlich sollten wichtige Entscheidungen betreffend Technologie (z.B. Produkte, Frame-
works, etc.) und Architektur (z.B. Softwarestruktur, Still, Patterns, etc.), die während der Entwick-
lung getroffen wurden, festgehalten werden. Dies ermöglicht später im Betrieb oder bei der Wei-
terentwicklung nachzuvollziehen warum diese Entscheidung getroffen wurde.
Beispiele für Inhalte:
>- Warum wurde Technologie / Framework X gegenüber Y vorgezogen?
>- Wie wurde die Entscheidung untermauert? (evaluation, proof of concept, performance test-
ing, ...)
>- Warum wurde die betreffende Softwarearchitektur gewählt? Welche anderen Optionen wur-
den geprüft?
>
>Die Beschreibung soll kurzgehalten werden (1 Abschnitt pro Entscheidung)

Für das automatische Deployment setzen wir auf eine Kombination von Github Actions und Jenkins. Die Verwendung von Github Actions dient des Testings und somit der Kontrolle, bevor Branches gemerged werden. Zusätzlich wird Github Actions auch für die [statische Code-Analyse](https://sonarcloud.io/project/overview?id=Shikamaakuma_TAPP) eingesetzt, was nicht so leicht mit Jenkins gemacht werden konnte.
Der Einsatz von Jenkins war nicht unumstritten, da viele, oder eventuell sogar alle der Funktionalitäten auch mit Github Actions möglich wären. Da schon Erfahrung mit Jenkins im Team vorhanden ist, haben wir uns entschieden, auch Jenkins einzusetzen. Da das automatische Deployment so funktioniert, sahen wir keinen Grund mehr nur noch auf Github Actions zu setzen. Die Verwendung von Github Actions dient des Testings und somit der Kontrolle

Als Frontend setzen wir Flutter ein. Ursprünglich wollten wir Node.js einsetzen, waren dann aber unsicher, ob wir überhaupt ein zusätzliches Frontend benötigen. Es ist ja auch möglich die View direkt mit Spring Boot zu erstellen, was wir für einen ersten Test auch gemacht haben. Da ein Teammitglied sich für Flutter als Frontend eingesetzt hat, und auch entsprechende Erfahrung damit besitzt, haben wir uns schliesslich dafür entschieden, nachdem ein Test damit erfolgreich verlaufen ist. Vorteil dabei ist, dass die Bedienoberfläche ohne grossen zusätzlichen Aufwand gut aussieht.    

Für die Kommunikation zwischen zwischen Frontend und Backend setzen wir auf eine REST Schnittstelle. Sie ermöglicht den flexiblen Einsatz von anderen Frontends, lässt sich gut testen ohne Frontend z.B. über Postman. Dokumentation ist einfach möglich (IntelliJ -> Actions for URL -> show of all endpoints of module)
  
Für die Datenbank wird PostgreSQL verwendet. Alle Teammitglieder haben Erfahung damit, es skaliert gut und arbeitet problemlos mit Hibernate und damit Spring Boot zusammen.
  
Spring Boot wird als Framework verwendet. Es ist gut dokumentiert, wird sehr häufig eingesetzt (viele Tutorials etc.) und erleichtert das Erstellen einer REST-Schnittstelle und die Kommunikation mit der Datenbank.
   
Als Backend-Programmiersprache wird Java 17 verwendet. Alle Teammitglieder sind vertraut damit und es gibt gute Frameworks dafür.  

Unsere App soll als Web-App entwickelt werden. Dies ermöglicht einen unkomplizierten Einsatz auf allen Geräten, die über einen Browser und eine Internetverbindung verfügen.



 
