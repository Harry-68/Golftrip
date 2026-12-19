# Harry’s Golftrip V8.2 Cloud – persönlich konfiguriert

## Update
1. In der bisherigen App unter Setup ein Backup exportieren.
2. ZIP entpacken und die sieben Website-Dateien ins Hauptverzeichnis von harry-68/Golftrip hochladen (bestehende Dateien ersetzen). Das Update enthält nur die sieben Website-Dateien. Die SQL-Datei aus V8.0 muss nicht erneut ausgeführt werden.
3. In GitHub Commit changes wählen. Nach Veröffentlichung die Seite neu laden.
Der lokale Speicherschlüssel ist unverändert. Bis zur Einrichtung der Cloud funktioniert die App weiterhin lokal. Die grundlegende SQL-Einrichtung von V7.0 muss nicht wiederholt werden. Falls der Gastzugang noch nicht eingerichtet wurde, ist einmalig cloud-gastzugang.sql aus dem V8.0-Paket im bestehenden Supabase-Projekt erforderlich.

## Backup
Setup > Speichern unter … öffnet auf unterstützten Browsern einen Speicherdialog.
Auf iPhone/iPad Datei teilen und In Dateien sichern wählen, falls angeboten.
Download verwendet die Download-Einstellungen des Browsers. In Firefox auf macOS kann unter Einstellungen > Allgemein > Dateien und Anwendungen > Downloads die Nachfrage nach dem Speicherort aktiviert werden.
Alles zurücksetzen löscht nach zweimaliger Bestätigung alle App-Daten auf diesem Gerät und beginnt wieder mit einer leeren Standardreise. Exportierte Backups werden nicht gelöscht.

## Scores per Sprache (V6.6)
Unter Scores Tag und Spieler wählen. Die Übersicht oben zeigt die tatsächlich gespeicherten Lochwerte, nicht nur den Vorschlag.
1. «Automatisch» ist die Voreinstellung. Das Startloch wird automatisch vorgeschlagen und lässt sich über die 18-Loch-Übersicht oder das Auswahlfeld ändern.
2. Im Diktatfeld über die iPhone-Tastatur diktieren, z.B. «5 4 6 3 5» oder «Loch eins fünf, Loch drei vier». Die automatische Zuordnung erscheint als Vorschlag. Es ist keine feste Anzahl bzw. Endloch-Angabe erforderlich.
3. Auf «In Scorekarte eintragen» tippen. Der Button liest den aktuell sichtbaren Text selbst dann direkt aus, wenn das iPhone kein Eingabeereignis geschickt hat, ordnet ihn zu und speichert die Schläge. Die gespeicherten Lochwerte und die Stableford-Wertung aktualisieren sich. Das nächste offene Loch wird als Startloch vorgeschlagen.
Zusammenhängende Ziffern wie 5463 werden als Vorschlag 5,4,6,3 interpretiert und müssen ausdrücklich bestätigt werden. Eine gültige zweistellige Schlagzahl wie 15 wird nicht getrennt; Schlagzahlen über 12 sowie Überschreibungen bereits gespeicherter Werte müssen bestätigt werden. Ungültige, doppelte oder unvollständige explizite Lochangaben werden zurückgewiesen. Mit «Fester Bereich» kann weiterhin eine exakte Anzahl verlangt werden; mit «Ein Loch» wird das Zielloch festgehalten. Die letzte Eingabe lässt sich rückgängig machen, solange die Runde nicht zwischenzeitlich verändert wurde.
Bei «Alternativ: Browser-Mikrofon» wird ein vollständig und eindeutig erkanntes Diktat nach Ende automatisch gespeichert, sofern keine Mehrdeutigkeit, hohe Schlagzahl oder Überschreibung vorliegt. Dies kann dort ausgeschaltet werden. Ein direkter Klick auf «In Scorekarte eintragen» während eines Browser-Diktats beendet die Aufnahme und übernimmt die endgültigen Ergebnisse. Beim nativen Tastatur-Diktat ist der Klick auf «In Scorekarte eintragen» erforderlich.
Für Fotoimport eine gut lesbare, möglichst eng zugeschnittene Schlagzeile des ausgewählten Spielers verwenden. Bei mehreren Zeilen die passende auswählen. Eine 9-Loch-Zeile kann explizit den Löchern 1–9 oder 10–18 zugeordnet werden. Totale werden nur bei rechnerischer Übereinstimmung automatisch entfernt. Keine Garantie bei Handschrift, schlecht lesbaren oder leeren Feldern. Die Erkennung speichert das Foto nicht. Die OCR-Bibliothek wird online geladen. Die Spracherkennung hängt vom Browser ab; je nach Browser kann Audio über dessen Spracherkennungsdienst verarbeitet werden. Stableford brutto/netto wird wie bisher automatisch berechnet.

## Bestehende Funktionen
Alle V6.2-Funktionen bleiben enthalten, ausser der bisherigen Fotoablage für gespielte Scorekarten, die durch Score-Erkennung ersetzt wurde. Fotos des Tages unter Extras sind unverändert. Rangliste: Brutto oder Netto auswählen und ein PDF mit Gesamtwertung und allen Tageswertungen erstellen. PDF- und Fotoimport von Platzdaten unter Plätze weiterhin vorhanden.

## Ranglisten als PDF (V6.7)
Unter Rangliste Netto oder Brutto wählen. Das PDF enthält die Gesamtwertung und sämtliche einzelnen Tageswertungen mit Datum, Golfplatz, Spielern, gewerteten Löchern und Stableford-Punkten. Es wird lokal auf dem Gerät ohne Internet und ohne externen PDF-Dienst erzeugt. Das Format ist A4 quer; bei vielen Tagen wird die Gesamtwertung auf mehrere Tabellen verteilt, jeweils mit dem Gesamttotal über alle Tage.
- PDF teilen / drucken: Auf iPad/iPhone im System-Teilen-Menü Drucken (AirPrint), In Dateien sichern oder eine andere angebotene App wählen. Unterstützt der Browser das Teilen von Dateien nicht, wird stattdessen die PDF heruntergeladen.
- PDF speichern unter …: Auf unterstützten PC-Browsern Speicherort wählen; auf iPad/iPhone In Dateien sichern im Teilen-Menü wählen.
- PDF herunterladen: Alternativ die Datei herunterladen, in Dateien öffnen und über Teilen > Drucken ausgeben. Der Speicherort richtet sich nach dem Browser.
- Browser-Druck: Bisheriger direkter Druck als zusätzliche Option, vor allem für PC/Mac. Für iPad/iPhone ist der PDF-Weg empfohlen.
Die verfügbaren Teilen- und Druckoptionen hängen vom Gerät ab. Ein AirPrint-kompatibler Drucker ist für AirPrint erforderlich. Schweizer und westeuropäische Akzente werden im PDF unterstützt; nicht in der Standardschrift enthaltene Zeichen werden soweit möglich umgeschrieben.


## Cloud einrichten (bereits erledigt für Harrys Projekt)

Die Project URL und der öffentliche Publishable Key sind in der V8.0 bereits hinterlegt. Du musst auf deinen Geräten nur noch deine eigene E-Mail-Adresse und dein persönliches Passwort eingeben. Das zuvor ausgeführte SQL-Skript befindet sich im ursprünglichen V7.0-Paket. Die nachfolgenden Schritte 1–2 dokumentieren die Einrichtung zur späteren Referenz.

### 1. Eigenes Supabase-Projekt erstellen
1. https://supabase.com/dashboard öffnen, anmelden und ein neues Projekt erstellen (z.B. Harrys Golftrip). Wenn angeboten, eine europäische Datenregion wählen.
2. Im Projekt beim Erstellen ein sicheres Datenbank-Passwort setzen und privat aufbewahren. Das ist NICHT das Passwort für die Golftrip-App.
3. Im Supabase-Dashboard **SQL Editor > New query** öffnen. Den gesamten Inhalt der beiliegenden Datei cloud-setup.sql kopieren, einfügen und mit Run ausführen. Die SQL-Datei richtet die Tabelle und Zugriffsschutz so ein, dass nur der angemeldete Eigentümer seinen eigenen Datenstand lesen und ändern darf. Bestehende Golftrip-Daten werden nicht gelöscht.
4. Im Dashboard **Authentication > Users** öffnen und einen persönlichen Benutzer mit E-Mail und eigenem, sicheren Passwort erstellen (Add user / Create new user; E-Mail bei der manuellen Erstellung bestätigen, sofern die Oberfläche diese Option anbietet). Aktiviere E-Mail/Passwort-Anmeldung, falls deaktiviert. Für einen privaten Golftrip kannst du öffentliche Neuregistrierungen in den Auth-Einstellungen deaktivieren.
5. Über das Connect-Fenster bzw. Project Settings > API Keys die **Project URL** und den **Publishable key** (sb_publishable_…) kopieren. Der ältere öffentliche anon-Key wird ebenfalls unterstützt. Niemals den Secret Key, service_role-Key, das Datenbank-Passwort oder dein persönliches Passwort weitergeben oder in GitHub hochladen.

Offizielle Hilfe: https://supabase.com/docs/guides/getting-started/api-keys und https://supabase.com/docs/guides/auth/passwords

### 2. App aktualisieren
Auf allen Geräten vorher ein lokales Backup der jeweiligen Reise erstellen (Setup > Speichern unter).
Die sieben Website-Dateien (index.html, manifest.json, sw.js, icon.png, icon192.png, icon512.png, README.md) wie gewohnt im GitHub-Hauptverzeichnis ersetzen. Die SQL-Datei nur im Supabase SQL Editor verwenden. Nach GitHub-Veröffentlichung die App vollständig schliessen und öffnen; prüfen, ob der Header V8.2 CLOUD anzeigt. Die frühere Version 6.7 speichert nur lokal.

### 3. Erstes Gerät (mit dem richtigen, aktuellsten Datenstand)
Cloud-Status im App-Kopf oder Setup öffnen. Project URL und Publishable key sind bereits vorkonfiguriert. Mit dem in Schritt 1 erstellten Benutzer anmelden. Die App zeigt beim ersten Abgleich eine Auswahl an: Wenn noch kein Cloud-Datenstand existiert, «Dieses Gerät übernehmen» wählen. Damit wird die vorhandene Reise in deinem privaten Cloud-Konto gespeichert.
Wenn bereits Daten in der Cloud liegen, vor der Wahl beide Versionen prüfen und bei Bedarf sichern.

### 4. Weitere Geräte
Auf iPhone und iPad ebenfalls V8.0 öffnen und dich mit derselben E-Mail und demselben Passwort anmelden. Die Project URL und der Publishable Key sind bereits hinterlegt. Bei der ersten Verbindung mit vorhandenen Cloud-Daten und abweichendem lokalem Stand «Cloud-Stand laden» wählen (vorher lokale Daten bei Bedarf sichern). Kein neues Benutzerkonto anlegen, denn jeder Benutzer hat seinen eigenen geschützten Datenstand.

Auf Wunsch kann der öffentliche Project-URL/Publishable-Key in der Zeile CLOUD_DEFAULT im index.html vorkonfiguriert werden, damit auf weiteren Geräten nur noch die Anmeldung nötig ist. Kein Passwort oder Secret Key in diese Datei schreiben.

### Im Alltag
- Bei geöffnetem Bildschirm werden Änderungen kurz nach dem lokalen Speichern in die Cloud geschrieben. Ein Abgleich findet auch beim Öffnen, beim Wechsel zurück zur App, bei erneuter Internetverbindung und etwa alle 15 Sekunden im Vordergrund statt.
- Offline werden Änderungen weiterhin lokal gespeichert. Der Abgleich erfolgt beim nächsten Öffnen bzw. sobald die App wieder aktiv und online ist. iOS kann Web-Apps im Hintergrund anhalten; vor Gerätewechsel auf «Cloud synchronisiert» achten.
- Bei abweichenden gleichzeitigen Änderungen, einer erstmaligen Verbindung oder fehlender Cloud-Reise entscheidet der Benutzer ausdrücklich, welcher gesamte Stand behalten wird. Ein Versionsvergleich auf dem Server verhindert, dass eine inzwischen aktualisierte Version still überschrieben wird. Es gibt keine automatische Feld-für-Feld-Zusammenführung. Die Konfliktansicht bietet Exporte für den lokalen und den Cloud-Datenstand.
- Nur ein aktives Golftrip-Fenster je Browser verwenden. Änderungen aus einem anderen Fenster können einen Neustart der App erfordern.
- Alles zurücksetzen (inklusive Reise-Archiv und Platzbibliothek), Backup importieren und Änderungen an Spielern/Plätzen werden als Datenänderungen synchronisiert. Normale Backups umfassen aktive Reise, Reise-Archiv und Platzbibliothek, aber keine aktive Gastfreigabe. Abmelden löscht die auf deinem Gerät gespeicherte Reise nicht.
- Keine automatische Übertragung an andere Benutzernamen. Die neue optionale Live-Rangliste für Gäste ist nur lesbar und benötigt einen aktiven Leselink. Eigene Score-Eingabe durch Mitspieler mit separaten Konten ist noch nicht enthalten. PDF-Export und Backups funktionieren lokal wie bisher. Verbindungsdaten und Anmeldetokens sind nicht Teil des JSON-Backups. Die Cloud synchronisiert die bisherigen Reisedaten inkl. Fotos, soweit Geräte- und Cloud-Speicher ausreichen; bei sehr vielen Fotos können Speicher- oder Übertragungsgrenzen erreicht werden. Das Passwort wird von der App nicht gespeichert; die Anmeldung wird anhand lokaler Sitzungstokens erhalten. Wie bei anderen Web-Apps nur vertrauenswürdige Geräte und Browser verwenden.
- Supabase-Plan, Speicher, Transfer-Limits und allfällige Kosten im eigenen Dashboard überprüfen. Eine inaktive oder pausierte Datenbank kann nicht synchronisieren; lokale Daten verbleiben auf dem Gerät.

Die Version wurde mit simuliertem Supabase-API-Server in mehreren getrennten Geräte-Speichern getestet. Ein echter Supabase-Account und physische iOS-Geräte wurden noch nicht getestet.

## HS-Golf-Logo (V7.3)
Das persönliche Logo erscheint als App-Symbol und im App-Kopf. Die Cloud-Verbindung und die bestehenden Daten bleiben unverändert.
Alle sieben Dateien wie gewohnt über GitHub aktualisieren. Das vorhandene Symbol auf dem iPhone- oder iPad-Home-Bildschirm wird möglicherweise von iOS zwischengespeichert. Falls es nach dem Update noch alt aussieht, zuerst die Golftrip-Daten sichern und die Cloud-Synchronisation überprüfen. Erst danach bei Bedarf das alte Home-Bildschirm-Symbol entfernen und die aktualisierte App in Safari erneut zum Home-Bildschirm hinzufügen. Die neue Installationskennung und der Versionscache sind aktualisiert. Das PDF-Layout ist unverändert.

## Sonderwertungen (V7.3)
Unter Extras den gewünschten Golftag auswählen und Nearest to Pin sowie Longest Drive einzeln mit Ein/Aus aktivieren. Pro Spieler die gültige Distanz in Metern eintragen. Ein leerer Wert bedeutet keine gültige Messung. Dezimalpunkt und Dezimalkomma mit bis zu drei Nachkommastellen werden akzeptiert; bei Nearest to Pin ist auch 0 m erlaubt. Longest Drive braucht eine positive Distanz. Die kürzeste bzw. längste Distanz gewinnt. Gleichstände werden mit allen Gewinnern angezeigt. Bei deaktiviertem Wettbewerb bleiben die gespeicherten Messungen erhalten, werden aber in der Rangliste und im PDF nicht angezeigt.
Die Sonderwertungen stehen in der Tageswertung des jeweiligen Tags, beim Browser-Druck und im PDF (alle Tage). Aktivierte Wettbewerbe ohne gültige Messung werden als offen angezeigt. Frühere manuell erfasste Gewinner und Distanzen werden übernommen, sofern sie einem Spieler zugeordnet werden können. Sie verändern die Stableford-Punkte nicht. Cloud und Backup enthalten auch die neuen Wettbewerbe; aktualisiere deshalb alle Geräte auf V7.3.


## Neue Funktionen in V8.0

### Reise-Archiv
Setup > Meine Reisen, oder im Spielplan auf Meine Reisen tippen. Die bisherige Reise bleibt unverändert und ist zunächst die aktive Reise. Gib ihr einen aussagekräftigen Namen. Bei «Neue Reise beginnen» Name und Anzahl Golftage eingeben; auf Wunsch die Spieler und Handicaps übernehmen. Die bisherige Reise wird mit allen Daten automatisch archiviert, und die neue startet mit leeren Scores. Einen Archiv-Eintrag öffnen, als eigenes JSON-Backup exportieren oder löschen. Beim Öffnen eines Archiv-Eintrags wird die bisherige aktive Reise wiederum gespeichert. Es ist immer nur eine Reise aktiv. Bei Speicherfehlern bleibt der bisherige Stand erhalten. Da auch archivierte Fotos den lokalen Web-App-Speicher belegen, empfiehlt sich bei vielen Reisen oder Fotos ein zusätzliches Backup. «Alles zurücksetzen» löscht bewusst auch das Archiv und die Platzbibliothek.

### Meine Golfplätze
Unter Plätze den Tagesplatz und seine Abschläge (Course Rating, Slope, Par, Stroke Index) erfassen. Anschliessend «Aktuellen Platz speichern» wählen. Ein Golfplatz aus der Bibliothek kann für einen beliebigen Tag und für spätere Reisen wieder übernommen werden. Beim Laden werden nur der Platzname und die Abschlag-Ratings ersetzt; Datum, Spielplan, Schläge und Sonderwertungen bleiben erhalten. Die Abschläge müssen pro Spieler kontrolliert werden. Bei bereits erfassten Schlägen kann eine Änderung der Ratings Stableford-Punkte neu berechnen. Die Platzbibliothek ist unabhängig von der aktiven Reise und wird mit der Cloud synchronisiert.

### Gastzugang (einmalige zusätzliche SQL-Einrichtung)
1. Im bestehenden Supabase-Projekt SQL Editor > New query wählen.
2. Inhalt der Datei cloud-gastzugang.sql einfügen und Run ausführen. Das Skript verändert keine bisherigen Daten oder Zugriffsregeln der privaten Tabelle. Es fügt ausschliesslich eine Lesefunktion hinzu, die bei gültigem zufälligem Freigabetoken den dafür veröffentlichten Ranglisten-Ausschnitt zurückgibt.
3. Die sieben Website-Dateien nach GitHub hochladen und auf allen Geräten V8.0 öffnen. Persönlich in der Cloud angemeldet bleiben.
4. In Rangliste unten «Live-Rangliste für Golfkollegen» öffnen. «Gastlink aktivieren» und die Freigabe bewusst bestätigen. Die URL enthält einen kryptografisch zufälligen 256-Bit-Token. Zuerst auf «Cloud synchronisiert» warten, danach «Link prüfen». Falls der Test erfolgreich ist, «Link teilen» wählen.
5. Gäste öffnen den Link im Browser, ohne Konto. Sie können Gesamt- und Tageswertungen netto oder brutto und Sonderwertungen lesen. Die Seite aktualisiert sich im Vordergrund automatisch. Keine Score-Eingabe, keine Handicaps, keine Rohschläge, keine privaten Fotos, keine anderen Reisen oder Einstellungen.
6. Jeder, der den Link besitzt, kann ihn weiterleiten und die freigegebenen Ergebnisse sehen. Der Gastlink kann deaktiviert werden. Beim Wechsel bzw. Archivieren einer Reise oder beim Backup-Import wird die Freigabe ebenfalls beendet. Die Sperrung wird erst mit einer erfolgreichen Cloud-Synchronisation wirksam. Eine erneute Aktivierung erzeugt einen neuen Link. Der Gastzugang funktioniert nur mit dem für diese Ausgabe vorkonfigurierten Projekt.

Der Gastlink dient zum Lesen der aktuellen Reise; eine separate Anmeldung und eigene Score-Eingabe für Mitspieler bleibt ein späterer Ausbauschritt. Gäste bekommen keine persönlichen Anmeldedaten des Eigentümers. Die Gastfunktion, Archivierung, Platzübernahme und die Synchronisation wurden mit simuliertem Supabase-Server getestet. Die SQL-Ausführung in Harrys tatsächlichem Projekt und die Geräteprüfung müssen nach der Installation erfolgen. Vor dem Aktualisieren bitte Backup auf allen Geräten erstellen und anschliessend alle Geräte auf V8.0 bringen.


## Lochresultate im Ausdruck (V8.1)
Der PDF-Ausdruck und Browser-Druck aus Rangliste enthalten nach der bisherigen Gesamt- und Tageswertung für jeden Golftag zusätzlich zwei Score-Tabellen: Stableford Netto und Stableford Brutto mit den Punkten für Loch 1 bis 18 und der jeweiligen Summe. Beide Tabellen sind immer enthalten, unabhängig vom gewählten Ranglistenmodus. Fehlende oder nicht berechenbare Lochpunkte erscheinen als «–», tatsächlich gewertete Löcher mit null Punkten als «0». Bei alten manuellen Netto-Punkten ohne Schläge können Brutto-Werte nicht automatisch errechnet werden. Bei fehlenden Abschlag- oder Handicap-Daten bleiben nicht berechenbare Werte ebenfalls offen. Keine neue SQL-Einrichtung nötig, sofern der V8.0-Gastzugang bereits eingerichtet wurde.


## Schläge pro Loch (V8.2)
Die private Tagesrangliste zeigt nun aufklappbare Lochresultate mit drei Tabellen: tatsächliche Schläge, Stableford Netto und Stableford Brutto. Alle drei werden im PDF und Browser-Druck für alle Golftage ausgegeben, unabhängig vom ausgewählten Ranglistenmodus. X bedeutet gestrichenes Loch; «–» bedeutet nicht erfasst bzw. nicht berechenbar. Das Total der Schläge wird nur ausgewiesen, wenn alle 18 Löcher mit einer numerischen Schlagzahl erfasst wurden. Bei alten reinen Stableford-Punkten ohne Schlagzahlen bleiben die Schläge offen. Die Gastansicht zeigt wie bisher nur die freigegebenen Ranglistenpunkte, keine privaten Rohschläge. Keine Änderung an Supabase notwendig.
