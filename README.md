# Moodle-Adventskalender

Ein animierter Adventskalender für Moodle: ein verschneites Dorf, in dem vom 1. bis 24. Dezember jeden Tag ein neues Fenster zu leuchten beginnt. Hinter jedem Fenster steckt ein Rätsel, eine kleine Aufgabe, eine Geschichte, ein Tipp oder – an Heiligabend – ein Weihnachtsgruß.

Der Kalender besteht aus einer einzigen Datei ([`Skript - Moodle Adventskalender`](Skript%20-%20Moodle%20Adventskalender)) mit HTML und JavaScript. Er braucht keine Plugins, keine externen Bilder und keine Internetverbindung zu anderen Servern.

![Das Dorf am Abend des 12. Dezember](Screenshots/01-dorf-abends.png)

## Inhalt

- [Was der Kalender kann](#was-der-kalender-kann)
- [Einsetzen in Moodle](#einsetzen-in-moodle)
- [Variante: als eigene Textseite](#variante-als-eigene-textseite)
- [Einstellungen anpassen](#einstellungen-anpassen)
- [Eigene Inhalte eintragen](#eigene-inhalte-eintragen)
- [Testen vor dem 1. Dezember](#testen-vor-dem-1-dezember)
- [Wenn etwas nicht funktioniert](#wenn-etwas-nicht-funktioniert)
- [Lizenz](#lizenz)

## Was der Kalender kann

- **Ein Fenster pro Tag:** Am 1. Dezember leuchtet das erste Fenster, am 24. Dezember das ganze Dorf mit Stern über dem Kirchturm. Das jeweils neueste Fenster ist besonders hervorgehoben.
- **Inhalte hinter den Fenstern:** Ein Klick auf ein leuchtendes Fenster öffnet eine Karte. Bei Rätseln gibt es einen Knopf „Lösung zeigen“, sodass die Schüler erst selbst nachdenken können.

  ![Geöffnetes Fenster mit aufgedeckter Lösung](Screenshots/02-fenster-geoeffnet.png)

- **Kein Vorspulen:** Wer auf ein Fenster klickt, das noch nicht dran ist, bekommt nur einen Hinweis, wann es sich öffnet.

  ![Hinweis bei einem noch geschlossenen Fenster](Screenshots/03-fenster-geschlossen.png)

- **Heiligabend:** Am 24. Dezember leuchten alle Fenster, auch die der Kirche, und über dem Turm erscheint der Stern.

  ![Das Dorf an Heiligabend](Screenshots/04-heiligabend.png)

- **Tageslauf:** Himmel, Sonne und Mond richten sich nach der Uhrzeit des Betrachters. Tagsüber spielen Kinder eine Schneeballschlacht, abends tanzen Weihnachtselfen um den Schneemann. Alle paar Minuten taucht eine kleine Überraschung auf (zum Beispiel eine Paketdrohne). Auch ein Klick auf den Schneemann lohnt sich.

  ![Das Dorf am Tag mit Paketdrohne](Screenshots/06-tagsueber-mit-ueberraschung.png)

- **Automatischer Zeitraum:** Ab dem 15. November ist das noch dunkle Dorf zu sehen, nach dem 6. Januar blendet sich der Block von selbst aus. Er kann also im Kurs bleiben und erscheint im nächsten Jahr wieder.

  ![Das dunkle Dorf vor dem 1. Dezember](Screenshots/05-vor-dem-ersten-dezember.png)

- **Merkt sich geöffnete Fenster** im Browser des jeweiligen Schülers (lokal, ohne Datenübertragung an Moodle).

## Einsetzen in Moodle

Der Kalender wird am einfachsten als **Text- und Medienfeld** (in älteren Moodle-Versionen „Textfeld“) direkt auf die Kursseite gesetzt.

> **Empfehlung vorab: Editor auf „Einfacher Textbereich“ umstellen**
>
> Am zuverlässigsten klappt das Einfügen, wenn du vorher den Editor umstellst. Dann landet der Code genau so in Moodle, wie er in der Datei steht.
>
> 1. Oben rechts auf dein Profilbild klicken → **„Einstellungen“** → **„Texteditor“**.
> 2. **„Einfacher Textbereich“** auswählen und **„Änderungen speichern“**.
>
> Nach dem Einfügen des Kalenders kannst du den Editor auf dieselbe Weise wieder auf **TinyMCE** (bzw. „Standardeditor“) zurückstellen. Die Einstellung gilt nur für dein eigenes Konto.

1. **Datei öffnen und Inhalt kopieren**
   Öffne die Datei `Skript - Moodle Adventskalender` mit einem einfachen Texteditor (z. B. Notepad++, TextEdit im Modus „Reiner Text“ oder Visual Studio Code) und kopiere den **gesamten** Inhalt – von `<meta charset="utf-8">` in der ersten Zeile bis zum abschließenden `</script>`.
   Auf GitHub geht das auch über die Schaltfläche „Copy raw file“ in der Dateiansicht.

2. **Bearbeiten einschalten**
   Öffne den Kurs in Moodle und schalte oben rechts **„Bearbeiten“** ein.

3. **Text- und Medienfeld anlegen**
   Klicke im gewünschten Abschnitt auf **„Aktivität oder Material anlegen“** und wähle **„Text- und Medienfeld“**.

4. **Code einfügen**
   Füge den kopierten Code in das Textfeld ein.
   Darunter steht ein Auswahlfeld für das Textformat: Stelle es auf **„HTML-Format“**. Bei anderen Formaten wird der Code als Text angezeigt oder verändert.

5. **Speichern**
   Unten auf **„Speichern und zum Kurs“** klicken. Das Dorf erscheint nun direkt auf der Kursseite.

6. **Kontrolle**
   Schalte „Bearbeiten“ wieder aus und prüfe die Ansicht. Am besten zusätzlich über **„Rolle wechseln“ → „Schüler“** bzw. „Teilnehmer“, damit du siehst, was die Schüler sehen.

7. **Editor zurückstellen (optional)**
   Wenn du möchtest, stellst du den Editor jetzt wieder auf TinyMCE um. Öffne das Text- und Medienfeld danach möglichst nicht mehr mit TinyMCE zum Bearbeiten, sondern stelle für spätere Änderungen wieder auf „Einfacher Textbereich“ um.

### Einfügen direkt mit TinyMCE

Grundsätzlich sollte der Kalender auch direkt mit dem TinyMCE-Editor funktionieren. Dabei kann es aber Probleme geben: TinyMCE ist ein Editor für formatierten Text und „räumt“ eingefügten HTML-Code teilweise auf. Je nach Moodle-Version und Einstellungen der Moodle-Installation kann dabei das `<script>` entfernt oder der Code verändert werden. Dann erscheint nur die Überschrift ohne Dorf. Das kann auch erst passieren, wenn ein bereits funktionierendes Textfeld später noch einmal mit TinyMCE bearbeitet und gespeichert wird.

Wer es trotzdem mit TinyMCE versuchen möchte:

- Den Code **nicht** in die normale Textansicht einfügen, sondern über **„Werkzeuge“ → „Quellcode“** (Schaltfläche `</>`). Sonst erscheint er als Text auf der Seite.
- Im Quellcode-Fenster eventuell vorhandenen Inhalt löschen, Code einfügen, auf **„Speichern“** und danach auf **„Speichern und zum Kurs“** klicken.
- Anschließend prüfen, ob das Dorf erscheint. Falls nicht, den Weg über „Einfacher Textbereich“ wählen.

Im älteren **Atto-Editor** funktioniert es entsprechend über die HTML-Ansicht (Schaltfläche `</>`), mit denselben möglichen Problemen.

> **Wichtig:** Pro Seite darf der Kalender nur **einmal** eingebunden werden, weil er über eine feste ID (`advent-dorf`) angesprochen wird.

> **Hinweis zur Moodle-App:** In der Moodle-App werden Skripte in Textfeldern in der Regel nicht ausgeführt. Der Kalender ist für die Ansicht im Browser gedacht.

## Variante: als eigene Textseite

Statt auf der Kursseite kann der Kalender auch als Material **„Textseite“** angelegt werden. Dann füge den Code im Feld **„Seiteninhalt“** ein – am besten ebenfalls mit „Einfacher Textbereich“ und „HTML-Format“.

Damit die Schüler von dort bequem zurückfinden, setze unter den Kalender einen Button **„Zurück zum Kurs“**. Ersetze dazu `KURS-LINK` durch die Adresse deines Kurses (z. B. `https://deine-moodle-adresse/course/view.php?id=123`):

```html
<p style="text-align: center; margin-top: 16px;">
  <a href="KURS-LINK" style="display: inline-block; padding: 10px 20px; background-color: #2e6fb8; color: #ffffff; border-radius: 6px; text-decoration: none; font-weight: bold;">Zurück zum Kurs</a>
</p>
```

## Einstellungen anpassen

Ganz oben im Skript steht ein Block `EINSTELLUNGEN`. Dort lässt sich alles Wichtige ändern, ohne den restlichen Code anzufassen:

```js
const TESTTAG = null;        // zum Testen: 0 = vor dem 1.12., 1–24 = Dezembertag, 25 = nach Weihnachten
const START_NOVEMBER = 15;   // ab diesem Novembertag ist das (noch dunkle) Dorf sichtbar
const ENDE_JANUAR = 6;       // bis zu diesem Januartag bleibt das Dorf sichtbar

const TESTSTUNDE = null;     // zum Testen eine Uhrzeit, z. B. 8.25 (= 8:15 Uhr) oder 16.5 (= 16:30 Uhr)
const ZEITRAFFER = 0;        // zum Testen: Stunden pro Sekunde (1 = ein Tag in 24 Sekunden)
const SONNENAUFGANG = 8.25;  // 8:15 Uhr
const SONNENUNTERGANG = 16.33; // 16:20 Uhr
const KINDER_VON = 8;        // ab dann Schneeballschlacht
const KINDER_BIS = 17;
const ELFEN_VON = 19;        // ab dann tanzen die Elfen
const ELFEN_BIS = 7;
const POP_ERSTE = 1;         // nach so vielen Minuten die erste Überraschung
const POP_ABSTAND = 5;       // danach alle so viele Minuten eine weitere
const POP_TEST = null;       // zum Testen: 'grummel', 'gauner', 'fahrrad', 'zug', 'floss' oder 'drohne'
```

Nach dem Testen müssen `TESTTAG`, `TESTSTUNDE`, `ZEITRAFFER` und `POP_TEST` wieder auf `null` bzw. `0` stehen, sonst sehen die Schüler den Testzustand.

## Eigene Inhalte eintragen

Die 24 Fensterinhalte stehen im Skript in der Liste `INHALTE` (Abschnitt „Fenster-Inhalte (Tag 1 bis 24)“). Der erste Eintrag gehört zum 1. Dezember, der letzte zum 24. Dezember. Ein Eintrag sieht so aus:

```js
{ typ: 'Rätsel', titel: 'Wer bin ich?',
  text: 'Ich werde jeden Tag kleiner, je länger ich leuchte.\n\nWas bin ich?',
  loesung: 'Eine Kerze.' },
```

- **`typ`** bestimmt die Farbe des Etiketts. Möglich sind `'Rätsel'`, `'Aufgabe'`, `'Geschichte'`, `'Tipp'` und `'Gruß'`.
- **`titel`** ist die Überschrift der Karte.
- **`text`** ist der eigentliche Inhalt. `\n` erzeugt einen Zeilenumbruch, `\n\n` eine Leerzeile.
- **`loesung`** ist optional. Nur wenn sie vorhanden ist, erscheint der Knopf „Lösung zeigen“.

Beim Bearbeiten beachten:

- Texte stehen in einfachen Anführungszeichen `'…'`. Soll ein Apostroph im Text vorkommen, schreibe `\'` (z. B. `'Geht\'s los?'`).
- Für deutsche Anführungszeichen „…“ die typografischen Zeichen verwenden, nicht `"`.
- Nach jedem Eintrag außer dem letzten steht ein Komma.
- Die Datei immer im Format **UTF-8** speichern, damit Umlaute korrekt erscheinen.

## Testen vor dem 1. Dezember

1. Im Einstellungsblock z. B. `const TESTTAG = 12;` und `const TESTSTUNDE = 18;` eintragen.
2. Code in Moodle einfügen bzw. aktualisieren und die Kursseite neu laden.
3. Fenster durchklicken und Inhalte prüfen.
4. Anschließend wieder `null` eintragen und erneut speichern.

Alternativ lässt sich der Kalender auch ohne Moodle testen: Den Inhalt in eine Datei `test.html` kopieren und diese im Browser öffnen.

## Wenn etwas nicht funktioniert

| Problem | Ursache und Lösung |
|---|---|
| Der Code erscheint als Text auf der Seite. | Mit TinyMCE wurde der Code in die normale Textansicht statt in die Quellcode-Ansicht eingefügt, oder beim „Einfachen Textbereich“ ist nicht „HTML-Format“ ausgewählt. Inhalt löschen und erneut einfügen. |
| Es erscheint nur die Überschrift, aber kein Dorf. | Der Editor hat das `<script>` entfernt. Das passiert vor allem mit TinyMCE. Editor auf **„Einfacher Textbereich“** umstellen (siehe oben), Inhalt des Textfelds löschen, Code erneut einfügen, „HTML-Format“ wählen und speichern. Hilft auch das nicht, verhindert eine Einstellung der Moodle-Installation das Speichern von Skripten – dann den Moodle-Administrator fragen. |
| Umlaute werden falsch dargestellt (z. B. „Ã¶“ statt „ö“). | Die erste Zeile `<meta charset="utf-8">` fehlt oder die Datei wurde nicht als UTF-8 gespeichert. |
| Das Dorf ist gar nicht zu sehen. | Außerhalb des Zeitraums 15. November bis 6. Januar blendet sich der Kalender absichtlich aus. Zum Prüfen `TESTTAG` setzen. |
| Alle Fenster leuchten bzw. keines leuchtet. | `TESTTAG` steht noch auf einem Testwert. Wieder auf `null` setzen. |
| Nach dem Ändern der Inhalte funktioniert nichts mehr. | Meist ein Tippfehler in der Liste `INHALTE` (fehlendes Komma, fehlendes `'`). Die letzte Änderung genau prüfen. |

## Lizenz

Dieses Projekt steht unter der [MIT-Lizenz](LICENSE). Der Kalender darf frei verwendet, verändert und weitergegeben werden, solange der Lizenzhinweis erhalten bleibt.
