# Prüf dich selbst - Prototyp

Studierende prüfen, was sie ohne KI können. Es geht nicht um eine Wissensabfrage. Pro Sitzung erklären sie die Übungsaufgabe frei und aus dem Kopf, übersetzen einen Fachbegriff in Alltagssprache und bringen einen eigenen Gedanken ein. Vorher schätzen sie sich selbst ein und geben an, wie sie gelernt haben, mit oder ohne KI.

Eine KI kodiert die Antworten nach einem festen Leitfaden. Sie ist dabei nur Kodiererin: Die Inhalte kommen allein aus dem Erwartungshorizont der Lehrenden, und jedes „sitzt“ braucht ein wörtliches Zitat aus der Antwort.

Wer will, schickt die Kategorien anonym an die Lehrende. Das Dashboard zeigt dann, was in den Köpfen bleibt und ob Lernen mit KI damit zusammenhängt.

## Dateien

- `index.html` - die komplette Website in einer Datei
- `Code.gs` - der Server als Google Apps Script: Auswertung über die Claude-API, Speichern in einer Google-Tabelle, Daten für das Dashboard
- `README.md` - diese Anleitung

## Ausprobieren ohne Server

`index.html` im Browser öffnen. Ohne Server läuft die Seite im Demo-Modus:

- Ausgewertet wird per Prompt kopieren mit der eigenen KI.
- Senden verschickt nichts.
- Das Dashboard zeigt erfundene Daten. Ein Effekt von KI-Nutzung ist darin nicht eingebaut.

## Mit Server: alles auf der Website (ca. 20 Minuten, einmalig)

**1. API-Schlüssel bei Anthropic**

1. Auf platform.claude.com ein Konto anlegen und unter Billing Guthaben aufladen.
2. Unter Limits ein monatliches Ausgabenlimit setzen, z. B. 20 Euro. Dann kann nichts aus dem Ruder laufen.
3. Unter API Keys einen Schlüssel erstellen und kopieren.

**2. Google-Tabelle und Skript**

1. Eine neue Google-Tabelle anlegen, z. B. „Prüf dich selbst - P1“.
2. Erweiterungen → Apps Script. Den Inhalt von `Code.gs` einfügen und speichern.
3. Projekteinstellungen → Skripteigenschaften. Diese Eigenschaften anlegen:
   - `ANTHROPIC_API_KEY`: der Schlüssel aus Schritt 1
   - `KURSCODES`: der Code für die Studierenden, ein selbst ausgedachtes Wort, das nicht leicht zu erraten ist. Mehrere Kurse mit Komma trennen.
   - `LEHR_KEY`: ein eigener Schlüssel für das Dashboard
   - `TAGESLIMIT` (optional): höchstens so viele Auswertungen pro Tag, Standard 40
   - `MELDEN_AN` (optional): Mailadresse für eine kurze Mail bei jeder neuen Einreichung. Ohne sie geht die Mail an das Google-Konto des Skripts, mit `aus` kommen keine Mails.
4. Im Editor die Funktion `testAuswertung` auswählen und auf Ausführen klicken. Im Protokoll sollte ein JSON-Ergebnis erscheinen.
5. Bereitstellen → Neue Bereitstellung → Typ „Web-App“. Ausführen als: Ich. Zugriff: Jeder. Bereitstellen und den Zugriff erlauben.
6. Die Web-App-URL in `index.html` ganz oben bei `CONFIG.backendUrl` eintragen.

Die Studierenden geben dann einmal den Kurscode ein und bekommen die Auswertung direkt auf der Seite. Im Tab „Für Lehrende“ lädt der `LEHR_KEY` die echten Daten.

Mit `?demo` hinter der Adresse (z. B. `https://pruef-dich-selbst.github.io/?demo`) läuft die Seite trotzdem im Demo-Modus, etwa um das Dashboard mit Beispieldaten vorzuführen.

Wenn `Code.gs` geändert wird: im Apps-Script-Editor einfügen und speichern, dann Bereitstellen → Bereitstellungen verwalten → Bearbeiten → Version „Neue Version“. So bleibt die Web-App-URL gleich.

## Kosten

Ausgewertet wird mit Claude Opus 5.5. Das kostet 4 Dollar pro Million Eingabe-Tokens und 20 Dollar pro Million Ausgabe-Tokens. Eine Auswertung liegt grob bei 5 bis 10 Cent, je nachdem, wie lang die Antworten sind und wie viel das Modell nachdenkt. 1.000 Auswertungen in einem Semester kosten also etwa 50 bis 100 Dollar.

In `Code.gs` lassen sich oben `MODEL` und `EFFORT` einstellen. Mit `claude-sonnet-5-5` halbieren sich die Kosten ungefähr. Bei `EFFORT` ist `low` billiger und schneller, `high` gründlicher. Voreingestellt ist `medium`. Falls Auswertungen in eine Zeitüberschreitung laufen, `low` versuchen.

## Online stellen

Die Seite braucht keinen eigenen Server, z. B.:

- **GitHub Pages:** Repository anlegen, `index.html` hochladen, unter Settings → Pages veröffentlichen.
- **Netlify Drop:** den Ordner auf app.netlify.com/drop ziehen.

Studierende brauchen keinen KI-Account, nur den Link und den Kurscode. Der Aufnahme-Knopf funktioniert nur, wenn die Seite über https läuft, was bei beiden Diensten automatisch der Fall ist.

## Sprechen statt tippen

Auf der Seite gibt es einen Aufnahme-Knopf, der live mitschreibt.

**Mit Server und ElevenLabs (empfohlen):** Der Knopf schreibt mit ElevenLabs Scribe (`scribe_v3_live`) mit. Pro Sitzung steht in `index.html` eine Liste `begriffe`, die als Keyterms mitgeht, damit Fachwörter und Namen richtig erkannt werden. Einrichtung:

1. Auf elevenlabs.io einen API-Schlüssel anlegen: eingeschränkt auf „Speech to Text“, alles andere „No Access“, mit Ablaufdatum und Credit-Limit.
2. In den Skripteigenschaften `ELEVENLABS_API_KEY` eintragen und Code.gs neu bereitstellen.

Das Apps Script holt pro Aufnahme ein Einmal-Ticket (15 Minuten gültig, nur mit gültigem Kurscode), der Schlüssel bleibt auf dem Server. Kosten: etwa 0,22 Dollar pro Stunde Audio plus Aufschlag für die Keyterms, eine Antwort von fünf Minuten also rund 2 Cent.

Im Test mit einem Text zu Mead (130 Wörter) lag die Wortfehlerquote bei ElevenLabs bei 9 % (alle 18 Fachbegriffe richtig, Versprecher werden wörtlich mitgeschrieben), bei der Spracherkennung von Chrome bei 45 % (7 von 18 Fachbegriffen richtig, aus „Mead“ wurde etwa „Miete“).

**Ohne ElevenLabs:** Der Knopf nutzt die Spracherkennung des Browsers, das klappt in Chrome, Edge und Safari. Je nach Browser läuft die Erkennung über Server von Google oder Apple. Wo der Knopf nicht geht, zeigt die Seite stattdessen, wie man auf iPhone, Android, Mac oder Windows die Diktierfunktion des Geräts nutzt. Wenn ElevenLabs nicht erreichbar ist, wechselt die Seite von selbst auf diesen Weg.

## Schriften

Die Schriften (Schibsted Grotesk und Kalam, beide frei lizenziert) sind direkt in `index.html` eingebettet. Die Seite lädt also nichts von Google Fonts nach, was datenschutzrechtlich die sauberere Lösung ist.

## Neue Sitzung oder neuer Kurs

Die Sitzungen (Übungsaufgaben und Erwartungshorizonte) stehen nicht im Klartext in `index.html`, sondern verschlüsselt. Lesbar werden sie erst mit dem Kurscode, damit die Vorlesungsinhalte in der Erprobungsphase nicht öffentlich einsehbar sind. Der Klartext liegt nur lokal in `kurse.json`, zusammen mit dem Werkzeug `verschluesseln.js` (beide nicht im Repository). Nach jeder Änderung an `kurse.json`: `node verschluesseln.js <Kurscode>`. Wird der Kurscode geändert, muss neu verschlüsselt werden.

Pro Sitzung braucht es:

- `frage`: die Übungsaufgabe
- `probe`: einen Begriff für die Übersetzung
- `kern`: vier bis sechs Kernaussagen, jeweils mit `soll`, einem Ankerbeispiel für „sitzt“ und für „wackelt“ und einer typischen Fehlvorstellung

Das funktioniert in jedem Fach. Der Kodierleitfaden selbst steht zweimal im Code, als `SYSTEM_PROMPT` in `index.html` und als `SYSTEM` in `Code.gs`. Bei Änderungen beide anpassen.

## Was gemessen wird

- **Verstehen:** Jede Kernaussage wird als sitzt, wackelt, falsch oder fehlt kodiert. Das Ergebnis in Prozent zählt sitzt voll und wackelt halb.
- **Übersetzen:** Lässt sich der Kernbegriff ohne Fachsprache erklären?
- **Eigenständig denken:** Gibt es einen eigenen Einwand, ein Beispiel, eine Frage oder eine Verbindung, nachvollziehbar begründet?
- **Leere Sätze:** Sätze, die fachlich klingen, aber nichts erklären.
- **Selbsteinschätzung:** Die Schätzung vor der Aufgabe steht neben dem Ergebnis.
- **Lernweg:** Mit oder ohne KI nachbereitet. Das Dashboard vergleicht beide Gruppen.

## Grenzen

- Der Vergleich zwischen Lernen mit und ohne KI ist eine Beobachtung, kein Experiment. Wer mit KI lernt, unterscheidet sich vielleicht auch sonst. Für eine belastbare Aussage braucht es ein Design, in dem dieselben Personen abwechselnd mit und ohne KI nachbereiten.
- Eine KI kodiert nicht fehlerfrei. Bevor man echte Daten auswertet, sollte man 10 bis 20 Antworten auch von Hand kodieren und die Übereinstimmung prüfen.
- Die Erwartungshorizonte für die Sitzungen vom 19.10. bis 30.11. sind Entwürfe aus den Vorlesungsfolien. Sie müssen von der Lehrenden geprüft werden.

## Datenschutz

- Für die Auswertung gehen die Texte über das Google-Skript an die Claude-API. Gespeichert werden sie dabei nicht.
- Beim Aufnahme-Knopf geht die Aufnahme mit ElevenLabs an ElevenLabs. Dort wird sie standardmäßig in den USA verarbeitet und gespeichert. Sofortiges Löschen (Zero Retention) und Speicherung in der EU gibt es nur im Enterprise-Tarif. Ohne ElevenLabs verarbeitet die Spracherkennung des Browsers die Sprache, je nach Browser bei Google oder Apple.
- In der Tabelle landen nur Kategorien, und nur nach Einwilligung auf der Seite. Standard ist anonym, Codename oder Name sind freiwillig.
- Vor einem echten Einsatz mit der Datenschutzstelle der LMU klären, ob Google und Anthropic als Dienste in Ordnung sind, und den Einwilligungstext bei Bedarf anpassen.
