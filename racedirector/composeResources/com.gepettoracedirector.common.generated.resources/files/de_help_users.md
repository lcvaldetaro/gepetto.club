# 🛡️ Benutzer-Setup (`Setup -> Benutzer`)

Der Bildschirm **Benutzer-Setup** dient zur Verwaltung von Benutzerkonten, Anmeldedaten und Zugriffsrollen in der aktiven Datenbank.

## Benutzerrollen / Typen
* **Admin**: Vollständiger Systemzugriff, administrative Kontrollen und Benutzerverwaltung.
* **Rennleiter (Director)**: Rennleiterfunktionen zur Verwaltung von Rennen, Veranstaltungen, Durchgängen und Telemetrie.
* **Keine (None)**: Standard-Zuschauerzugriff.

## Kontofelder & Regeln
* **Benutzer-ID**: Eindeutige Kennung (3 bis 32 Zeichen, alphanumerisch sowie `.`, `_`, `-`, keine Leerzeichen).
* **Passwort**: Kontopasswort (mindestens 4 Zeichen, maximal 64 Zeichen).
* **Name**: Anzeigename des Benutzers (1 bis 64 Zeichen).
* **Beschreibung**: Optionale Notizen zur Rolle oder zum Benutzer.
* **Telefon**: Optionale Kontakttelefonnummer.
* **E-Mail**: Optionale Kontakt-E-Mail-Adresse.
* **Sitzungs-Timeout**: Dauer in Stunden, bevor Anmeldedaten auf Remote-Clients ablaufen (Standard: 24 Stunden). Unterstützt Voreinstellungen (24 Std., 7 Tage, 30 Tage, 1 Jahr und Sehr lang / 100 Jahre).

## Funktionen
* **+ Benutzer hinzufügen**: Neues Benutzerkonto mit Rollenauswahl, Sitzungs-Timeout und Eingabevalidierung anlegen.
* **Benutzer bearbeiten**: Anzeigename, Passwort, Telefon, E-Mail, Beschreibung, Rolle oder Sitzungs-Timeout eines vorhandenen Benutzers anpassen.
* **Benutzer löschen**: Benutzerkonto dauerhaft aus der Datenbank entfernen.

---

## 🔒 Verbindungs- & Sicherheitsregeln
* **Lokaler Server (Gleiches Gerät)**:
  - Läuft die Anwendung auf demselben Gerät wie der Server (Desktop oder Android mit aktivem lokalem Server), erhält der Benutzer automatisch die **Admin**-Rolle.
  - Die Anmeldeoption wird ausgeblendet, da Administrationsrechte bereits aktiv sind.
* **Remote-Clients (Web, Remote-Android, Remote-Desktop)**:
  - Bei Verbindung zu einem Remote-Server startet der Client mit der Rolle **Keine** (Gast), sofern keine gültigen zwischengespeicherten Anmeldedaten vorliegen.
  - Eine Schaltfläche **Anmelden** wird in der Menüleiste bzw. Navigationsleiste angezeigt.
  - Eine erfolgreiche Anmeldung schaltet die Rolle auf **Admin** oder **Rennleiter** frei und speichert die Sitzung für die in der Datenbank hinterlegte Timeout-Dauer lokal (Standard: 24 Stunden).
  - Nach Ablauf des Sitzungs-Timeouts werden die Daten automatisch gelöscht und der Client kehrt zu **Keine** (Gast) zurück.
  - Nach der Anmeldung wechselt die Option zu **Abmelden**, um die Sitzung jederzeit manuell zu beenden.
* **Serverwechsel**:
  - Beim Wechsel zu einem anderen Server wird die vorherige Sitzung automatisch zurückgesetzt.

---

## 📋 Menüzugriff nach Rollen
* **Admin**: Vollständiger Zugriff auf alle Menüs, Einstellungen, Benutzer-Setup, Rennen laden und Suche.
* **Rennleiter (Director)**: Zugriff auf alle Funktionen, Einstellungen, Rennen laden und Suche (Benutzer-Setup ist ausgeblendet).
* **Keine (None / Gast)**: Zugriff auf Rennsteuerung, Telemetrie und Rennverlauf. Alle Einstellungsmenüs, Rennen laden, Suche und Benutzer-Setup sind ausgeblendet.

---

## 🖥️ Zugriffskontrolle auf Bildschirmebene
* **Rennsteuerung (Kein aktives Rennen)**:
  - **Admin**: Vollständige Setup-Optionen inklusive Datenbank-Umschalter.
  - **Rennleiter (Director)**: Vollständige Setup-Optionen (Datenbank-Umschalter ist ausgeblendet).
  - **Keine (None / Gast)**: Zeigt nur den Hinweis "Kein aktives Rennen" an.
* **Rennsteuerung (Aktives Rennen läuft)**:
  - **Admin & Rennleiter**: Vollständige interaktive Steuerung (Pause, Weiter, Nächster Durchgang, Rennen beenden, 3-Punkte-Menü für Export/Speichern).
  - **Keine (None / Gast)**: Passiver Telemetrie- und Ranglistenmodus (alle Aktionsschaltflächen und das 3-Punkte-Menü sind ausgeblendet).
* **Einstellungen**:
  - **Admin**: Gefahrenbereich (Datenbank exportieren, importieren, zurücksetzen) ist sichtbar.
  - **Rennleiter & Keine**: Gefahrenbereich ist ausgeblendet.
