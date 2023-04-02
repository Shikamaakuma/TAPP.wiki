# Context
>Dieser erste Teil des Dokuments beschreibt grob die Idee des Produktes und das Umfeld des
Produktes. Dieses Kapitel muss nicht lang sein (halbe bis max. 2 Seiten) und sollte folgende
Fragen beantworten:  
>- Um was geht es bei der Software, dem Produkt, dem System?
>- Was wird produziert?
>- Wie passt es ins bestehende Umfeld?
>- Wer verwendet die Software? (Aktoren, Anwender, Rollen, ...)  
>
>Dieses Kapitel muss in jedem Software-Guidebook enthalten sein.

# Objectives and functional overview
>Auch wenn es nicht das Ziel des Guidebooks ist, die Funktionalität im Detail zu beschreiben, ist
es sinnvoll die Hauptziele und Hauptfunktionen kurz zu benennen. Die Details werden dann in
den User-Stories beschrieben. Referenzen auf bestehende Dokumentation sollen verwendet
werden (Link zu User Stories).  
Dieses Kapitel sollte folgende Fragen beantworten:
>- Ist allen Teilnehmern klar, was das System, die Software macht?
>- Welche Funktionen sind essentiell für den Erfolg des Produkts
>- Wann ist es ein Erfolg? Welche Ziele müssen erreicht werden? (quantitative technische,
wirtschaftliche oder organisatorische Ziele)  
>
>Dieses Kapitel muss in jedem Software-Guidebook enthalten sein.

# Quality Attributes (non-functional requirements)
>In dieser Sektion sollen die qualitativen Attribute und nicht funktionalen Anforderungen definiert
werden. Folgende Fragen sollten beantwortet werden:
>- Welche Qualitätsattribute sollen die Software/das System erfüllen?
>- Sind die Qualitätsattribute SMART (specific, measurable, achievable, relevant, timely)?
>- Gibt es Attribute, die üblicherweise als gegeben betrachtet werden explizit ausgenommen
sind?
>- Sind alle Attribute und Anforderungen realistisch?
>
>Hier einige typische Qualitätsattribute/Anforderungen, die definiert werden sollten (nicht immer
alle erforderlich):
>- Performance (Latenz, Durchsatz),
>- Skalierbarkeit (Daten-, Umsatz-Volumen),
>- Verfügbarkeit (erforderliche Uptime, erlaubte Downtime, maintenance windows,...),
>- Security (authentication, authorization, confidentiality, ...),
>- Erweiterbarkeit,
>- Flexibilität,
>- Nachverfolgbarkeit (Auditing),
>- Monitoring & Management,
>- Zuverlässigkeit,
>- Failover/Disaster Recovery Ziele,
>- Interoperabilität,
>- rechtliche und regulatorische Anforderungen,
>- Internationalisierung,
>- Zugänglichkeit,
>- Benutzerfreundlichkeit,
>- ...
>
>Eine einfache Auflistung mit präziser Definition, die keinen Spielraum für Interpretation lässt, soll-
te ausreichen. Es sind nicht immer alle Anforderungen sinnvoll bzw. erforderlich.
Dieses Kapitel muss in jedem Software-Guidebook enthalten sein.

# Constraints
>Software wird in der realen Welt eingesetzt, in welcher sie oft gewisse Beschränkungen ausge-
setzt ist. Diese sind typischerweise von aussen vorgegeben und definieren den Rahmen in wel-
chem das Projekt sich bewegen kann. Auch hier sollte eine einfache Auflistung reichen.  
>
>Beispiele für Einschränkungen sind:
>- Zeit,
>- Budget und Ressourcen
>- Technologievorgaben
>- Ziel-Plattform
>- Bestehende Systeme und Integrationsstandards
>- lokale Standards
>- öffentliche Standards (HTTP, REST, WSDL, ...)
>- Standardprotokolle
>- Standard Nachrichtenformate
>- Grösse des Entwicklungsteams
>- Kompetenzprofil des Entwicklungsteams
>- taktische oder strategische Produkte
>- politische Einschränkungen
>- etc.
>
>Dieses Kapitel muss in jedem Software-Guidebook enthalten sein.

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


