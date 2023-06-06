# Test Case Template

## Frontend


### 1 Login

#### 1.1 Login - Unnültige Emailadresse
Ausgangslage: Nicht angemeldet, auf Login Seite der Applikation.
Schritte:
- Emailadresse ohne @ eingeben.
- Passwort eingeben
- Login drücken

Erwartetes Ergebins:
Feld E-Mail wird rot umranded, Nachricht erscheint unterhalb des Feldes.

#### 1.2 Login - Valid
Ausgangslage: Nicht angemeldet, auf Login Seite der Applikation.
Schritte:
- Korrekte Emailadresse eingeben.
- Passwort eingeben
- Login drücken

Erwartetes Ergebins:
User wird eingeloggt, Bildschirm zum Auswählen der Gruppe ist sichtbar.


### 2 Athlete

#### 2.1 Athlete hinzufügen - Ungültig
Ausgangslage: Angemeldet, Gruppe ausgewählt, Tap Group ausgewählt.
Schritte:
- Unten rechts auf den FloatingActionButton klicken.
- Auf den Save Button klicken

Erwartetes Ergebnis:
Felder Vor- und Nachname werden rot umrandet, Fehlermeldung erscheint unterhalb

#### 2.2 Athlete hinzufügen
Ausgangslage: Angemeldet, Gruppe ausgewählt, Tap Group ausgewählt.
Schritte:
- Unten rechts auf den FloatingActionButton klicken.
- Ein .png Bild hinzufügen
- Vor- und Nachname eingeben
- Auf den Save Button klicken

Erwartetes Ergebnis:
Applikation kehrt auf vorherigen Bildschirm zurück, grüne Snackbar mit Erfolgsmeldung erscheint
und der neue Benutzer ist in der Liste mit allen Benutzern

#### 2.3 Athlete löschen - abgebrochen
Ausgangslage: Angemeldet, Gruppe ausgewählt, Tap Group ausgewählt.
Schritte:
- Swipe nach rechts auf einem Benutzer
- Knopf "Cancel" in dem Dialog drücken

Erwartetes Ergebnis:
Benutzer ist nicht gelöscht

#### 2.4 Athlete löschen - abgebrochen
Ausgangslage: Angemeldet, Gruppe ausgewählt, Tap Group ausgewählt.
Schritte:
- Swipe nach rechts auf einem Benutzer
- Im Dialog das Löschen bestätigen

Erwartetes Ergebnis:
Grüne Snackbar mit Bestätigung erscheint, Benutzer ist gelöscht

### 3 Skills

#### 3.1 Skill hinzufügen - Ungültig
Ausgangslage: Angemeldet, Gruppe ausgewählt, Tap Skills ausgewählt.
Schritte:
- Unten rechts auf den FloatingActionButton klicken.
- Auf den Save Button klicken

Erwartetes Ergebnis:
Felder Name werden wird umrandet, Fehlermeldung erscheint unterhalb

#### 3.2 Skill hinzufügen
Ausgangslage: Angemeldet, Gruppe ausgewählt, Tap Skills ausgewählt.
Schritte:
- Unten rechts auf den FloatingActionButton klicken.
- Ein .png Bild hinzufügen
- Name, Beschreibung und Level eingeben
- Auf den Save Button klicken

Erwartetes Ergebnis:
Applikation kehrt auf vorherigen Bildschirm zurück, grüne Snackbar mit Erfolgsmeldung erscheint
und der neue Skill ist in der Liste mit allen Skills

#### 3.3 Skill löschen - abgebrochen
Ausgangslage: Angemeldet, Gruppe ausgewählt, Tap Skills ausgewählt.
Schritte:
- Swipe nach rechts auf einem Skill
- Knopf "Cancel" in dem Dialog drücken

Erwartetes Ergebnis:
Skill ist nicht gelöscht

#### 3.4 Skill löschen - abgebrochen
Ausgangslage: Angemeldet, Gruppe ausgewählt, Tap Skills ausgewählt.
Schritte:
- Swipe nach rechts auf einem Skill
- Im Dialog das Löschen bestätigen

Erwartetes Ergebnis:
Grüne Snackbar mit Bestätigung erscheint, Skill ist gelöscht

### 4 Progress

#### 4.1 Progress hinzufügen
Ausgangslage: Angemeldet, Gruppe ausgewählt, Tap Group ausgewählt, einer Athlete ausgewählt.
Schritte:
- Auf einen Skill klicken
- Level und Beschreibung hinzufügen
- Mit "Add" Bestätigen

Erwartetes Ergebnis:
Grüne Snackbar mit Bestätigung erscheint, neues Level vom Skill ist sichtbar

## Backend

Das Testing zum Backend wird im [Software-Guidebook](https://github.com/Shikamaakuma/TAPP/wiki/Software-guidebook#testing) beschrieben.


