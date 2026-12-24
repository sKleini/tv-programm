# TV-Programm

Fernsehprogramm für Android: Sender untereinander, Zeitleiste oben,
Strich bei „jetzt“, eigene Senderliste – ohne Werbung. Die Programmdaten
kommen von einem externen Anbieter; mit einem Konto dort gilt dessen
Senderliste.

Verteilpunkt der App. Hier liegt immer nur die aktuelle Fassung – die App
lädt sie für ihr Selbst-Update von `tv-programm.apk` und fragt vorher
`tv-programm-version.txt` ab.

**Herunterladen:** [tv-programm.apk](https://github.com/sKleini/tv-programm/raw/main/tv-programm.apk)

Dieses Repo wird bei jedem Release automatisch neu aufgesetzt; bitte
nichts von Hand ändern.

## Datenschutzerklärung

Diese Datenschutzerklärung gilt für die Android-App „TV-Programm“ (Paket `de.skleini.tv`). Stand: 24. Dezember 2026.

Die App hat keinen eigenen Server. Es gibt keine Werbung, keine Nutzungsstatistik und keine
Absturzberichte – der Entwickler bekommt keine Daten.

**Was das Gerät verlässt:**

| Gegenstelle | Was | Wann |
|---|---|---|
| Server des Anbieters der Programmdaten (externer Dienst) | eine Gerätekennung (auch ohne Anmeldung) und die Abfrage des Programms je Sender; angemeldet zusätzlich E-Mail und Passwort-Prüfsumme, beim Ändern von „Meine Sender“ die Senderliste | beim Laden des Programms, bei Anmeldung und beim Speichern der Senderliste |
| Server der hinterlegten Livestream-Adresse (z. B. öffentlich-rechtliche Sender und ihre Auslieferungsdienste wie Akamai) | die Anfrage selbst (IP-Adresse, Zeitpunkt, gewählter Sender, technische Angaben zu Gerät und Player) | nur solange ein Livestream läuft, nach Tipp auf ein Senderlogo oder „Testen“ |
| Server der importierten M3U-Liste (beim Vorschlag der App: GitHub) | nur die Anfrage selbst (IP-Adresse, Zeitpunkt) | beim Tipp auf *Importieren* |
| GitHub (öffentliches Repo `sKleini/tv-programm`) | nur die Anfrage selbst (IP-Adresse, Zeitpunkt) | Update-Prüfung beim Start und über *Nach Update suchen* |

**Auf dem Gerät** liegen E-Mail, Gerätekennung, Senderliste, Livestream-Adressen,
Programm-Zwischenspeicher und Erinnerungen. Das Passwort wird nicht gespeichert, nur seine Prüfsumme, verschlüsselt mit einem
Schlüssel aus dem Android-Keystore. Die Android-Sicherung ist abgeschaltet; *Abmelden* löscht die
Prüfsumme.

Beim Livestream schickt die App weder das Konto beim Programmanbieter noch die Gerätekennung mit und speichert
nicht, was gesehen wurde. Was dort mit den Zugriffsdaten geschieht, regelt die Datenschutzerklärung des
jeweiligen Anbieters. Das gilt auch für die offiziellen Livestream-Seiten, die im Browser oder in der
App des Senders aufgehen.

Der Export der Livestream-Adressen landet dort, wo man ihn speichert, etwa bei Google Drive. Die Datei
ist unverschlüsselt; enthält eine Adresse Zugangsdaten, stehen sie darin.

Die IMDb-Suche öffnet `imdb.com` im Browser mit dem Titel der Sendung; der Kalendereintrag geht an
die Kalender-App. Was dort geschieht, regelt jene App.

### Speicherdauer und Löschung

- **Auf dem Gerät:** E-Mail, Gerätekennung, Senderliste, Livestream-Adressen,
  Programm-Zwischenspeicher und Erinnerungen bis zur Deinstallation; *Abmelden* löscht die Passwort-Prüfsumme sofort. Den
  Programm-Zwischenspeicher überschreibt die App laufend.
- **Beim Anbieter der Programmdaten:** Konto und Senderliste liegen dort und bleiben dort. Die App
  kann kein Konto anlegen oder löschen; das geht nur über den Anbieter.

### Verantwortlicher

Stefan Kleini\
E-Mail: [kleini@gfbbb.de](mailto:kleini@gfbbb.de)

An diese Adresse gehen auch alle Fragen zum Datenschutz und Anträge zu den unten genannten
Rechten.

### Grundsätze

- Die App braucht **kein Konto beim Entwickler**, und der Entwickler betreibt für sie **keinen
  Server**. Daten, die die App verarbeitet, erreichen ihn nicht.
- Es gibt **keine Werbung**, **keine Nutzungsstatistik**, **kein Tracking** und **keine
  Absturzberichte**. Daten werden nicht verkauft.
- Die App schickt Daten nur an die oben in der Tabelle genannten Gegenstellen und nur für die dort
  genannten Zwecke.

### Rechtsgrundlagen

Soweit dabei personenbezogene Daten verarbeitet werden, geschieht das

- zur Bereitstellung der Funktion, die Sie in der App aufrufen (Art. 6 Abs. 1 lit. b DSGVO),
- für die Update-Prüfung auf Grundlage des berechtigten Interesses, Sicherheitskorrekturen schnell
  auszuliefern (Art. 6 Abs. 1 lit. f DSGVO),
- bei Diensten, die Sie selbst einschalten oder einrichten, auf Grundlage Ihrer Einwilligung
  (Art. 6 Abs. 1 lit. a DSGVO); sie lässt sich jederzeit durch Abschalten widerrufen.

Wo die App Daten über andere Personen verarbeitet – etwa Kontakte aus Ihrem Telefonbuch –,
entscheiden Sie, was Sie eintragen und welche Dienste Sie dafür nutzen.

### Datensicherheit

- Verbindungen ins Internet laufen verschlüsselt (HTTPS bzw. beim VPN IPsec).
- Zugangsdaten speichert die App, wo oben angegeben, verschlüsselt mit einem Schlüssel aus dem
  Android-Keystore, der das Gerät nicht verlässt.
- Was auf dem Gerät liegt, schützt Android vor anderen Apps. Eine Bildschirmsperre schützt es vor
  fremdem Zugriff und verschlüsselt außerdem die Android-Sicherung Ende-zu-Ende.

### Dienste anderer Anbieter

Für die oben genannten Gegenstellen gelten deren eigene Datenschutzbestimmungen. Einige Anbieter
sitzen außerhalb der EU, etwa GitHub und Google in den USA; dorthin gelangen bei ihrer Nutzung
mindestens IP-Adresse und Zeitpunkt der Anfrage.

### Speicherdauer und Löschung – allgemein

Was die App auf dem Gerät speichert, bleibt dort, bis Sie es in der App löschen, die App-Daten in
den Android-Einstellungen löschen oder die App deinstallieren. Was bei einem anderen Anbieter
liegt (etwa im Google-Konto), löschen Sie dort; die Einzelheiten je App stehen oben.

### Ihre Rechte

Sie haben das Recht auf Auskunft (Art. 15 DSGVO), Berichtigung (Art. 16), Löschung (Art. 17),
Einschränkung der Verarbeitung (Art. 18), Datenübertragbarkeit (Art. 20) und Widerspruch
(Art. 21) sowie das Recht, eine Einwilligung jederzeit zu widerrufen (Art. 7 Abs. 3). Weil der
Entwickler keine Daten aus der App erhält, liegen sie in aller Regel nur auf Ihrem Gerät oder bei
den genannten Anbietern; dort üben Sie diese Rechte am einfachsten selbst aus.

Sie können sich außerdem bei einer Datenschutz-Aufsichtsbehörde beschweren (Art. 77 DSGVO),
etwa bei der Behörde Ihres Bundeslandes.

### Änderungen

Diese Erklärung wird mit der App gepflegt. Die jeweils gültige Fassung steht in diesem Repo; das
Datum „Stand“ oben nennt die letzte Änderung.
