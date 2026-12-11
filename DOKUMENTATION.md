# Lern-Periode-2

# 06.11.2026 | Projekt: Morse-Übersetzer

## Heute

Ich habe den Morse-Übersetzer fertig gemacht. Er übersetzt Text in Morsecode und zurück und kann den Code als Ton abspielen. Mit der Leertaste kann ich selbst morsen: kurz ist ein Punkt, lang ein Strich. Im Lern-Modus übe ich die Buchstaben. Dabei hatte ich grosse Hilfe von KI.

Ich hatte einige Fehler: Die Codetabelle stand in der falschen Datei, und die Umlaute waren kaputt.

Gelernt habe ich:
- Ein Strich ist 3-mal so lang wie ein Punkt.
- Mit einer `Stopwatch` messe ich, wie lange die Leertaste gedrückt ist.

**Status:** fertig – den Ton und die Leertaste muss ich noch testen.

**Wichtig:** Weil es viele Dateien sind, habe ich sie auf Branches hochgeladen.

![Screenshot vom Morse-Übersetzer](screenshot.png)

## Nächstes Mal

- [x] Den Ton und die Leertaste testen
- [x] Mit Hilfe der KI den Code besser verstehen
- [x] Den Punktestand im Lern-Modus speichern
- [ ] Einen kleinen Teil des Codes selbst ohne KI ändern

Danach will ich im Lern-Modus ganze Wörter üben.

# 06.11.2026 (Nachmittag) | Projekt: Morse-Übersetzer

## Heute

Ich habe die Ziele von heute Morgen bearbeitet. Ich habe den Ton und die Leertaste getestet, und der Lern-Modus speichert jetzt meinen Punktestand. Auch die neue Erklärung zum Code habe ich gelesen. Dabei hatte ich wieder grosse Hilfe von KI.

Ich hatte einen grossen Fehler: Die Leertaste hat nicht funktioniert. Das Feld blieb gelb, und es kam kein Buchstabe. Der Grund war, dass das Stoppen des Tons fast 1 Sekunde gedauert hat und das Programm so lange eingefroren war.

Gelernt habe ich:
- `SoundPlayer.Stop()` ist zu langsam. Mit `waveOut` von Windows stoppt der Ton sofort.
- Mit JSON kann ich den Punktestand in einer Datei speichern und beim Start wieder laden.

**Status:** fertig – die Leertaste erkennt jetzt „SOS SOS“ richtig.

![Screenshot von der Leertasten-Eingabe](screenshot-leertaste.png)

## Nächstes Mal

- [ ] Einen kleinen Teil des Codes selbst ohne KI ändern
- [ ] Mit Hilfe der KI die Datei `MorseAudio.cs` besser verstehen
- [ ] Den Ton selbst anhören und die beste Tonhöhe finden
- [ ] Im Lern-Modus alle 5 Stufen ausprobieren

Danach will ich im Lern-Modus ganze Wörter üben.

# 20.11.2026 | Projekt: Morsecode-Programm (Chat)

## Heute

Ich habe heute mit Claude meine Morsecode-Projektdateien direkt am Laptop durchgeschaut, um zu sehen, wie weit der Chat-Teil schon ist. Dabei habe ich gesehen, dass ich den WLAN-Chat, den Internet-Chat und sogar einen Browser-Chat mit QR-Code schon fertig eingebaut habe, inklusive Verschlüsselung der Nachrichten.

**Status:** Chat-Funktion (WLAN, Internet, Browser/QR) ist fertig und ins Programm eingebaut.

## Zusammenfassung

Übersetzer, Lern-Modus mit Fortschritt, Morsetaste mit Ton und Design sind fertig. Der Chat ist schon viel weiter als geplant: WLAN, Internet und sogar ein Browser-Chat mit QR-Code funktionieren bereits, und die Nachrichten sind verschlüsselt.

## Ausblick

Als Nächstes will ich das Programm mit Freunden in der Praxis testen, um zu sehen, wo es noch Fehler gibt. Danach will ich die Ton-Einstellungen verbessern, eine neue Übung mit ganzen Wörtern einbauen, den Chatverlauf speichern können und am Schluss eine fertige .exe mit Anleitung machen.

## Nächstes Mal

- [ ] Praxistest mit Freunden machen
- [x] Ton-Einstellungen verbessern
- [x] Übung mit ganzen Wörtern einbauen
- [x] Chatverlauf speichern
- [x] Fertige .exe + Anleitung erstellen

# 20.11.2026 (Nachmittag) | Projekt: Morse-Übersetzer

## Heute

Der Chat war nur im alten Projekt `MorseCode`. Ich habe ihn jetzt in den Morse-Übersetzer übernommen, er ist ein neuer Tab „Chat“. Ausserdem habe ich die Ton-Einstellungen verbessert (Lautstärke und längere Pausen), eine Übung mit ganzen Wörtern eingebaut und den Chatverlauf speicherbar gemacht. Am Schluss habe ich eine fertige `Morse.exe` mit Anleitung erstellt. Dabei hatte ich wieder grosse Hilfe von KI.

Ich hatte einen Fehler: Im Chat-Tab war ein Button über einer Checkbox, und links gab es einen unnötigen Scrollbalken. Ich habe die Texte kürzer gemacht.

Gelernt habe ich:
- Mit `dotnet publish` und `--self-contained` wird eine `.exe` gemacht, die auch ohne installiertes .NET läuft.
- Wenn man nur die Pausen länger macht (Farnsworth-Methode), hört man die Buchstaben beim Lernen besser.

**Status:** fertig – 24 automatische Tests sind ok. Mit echten Freunden habe ich den Chat noch nicht getestet.

![Screenshot vom Chat](screenshot-chat.png)

## Nächstes Mal

- [ ] Praxistest mit Freunden machen
- [ ] Die `Morse.exe` auf GitHub unter „Releases“ hochladen
- [ ] Mit Hilfe der KI `ChatNode.cs` besser verstehen
- [ ] Einen kleinen Teil des Codes selbst ohne KI ändern

Danach will ich mit Freunden einen ganzen Morse-Chat machen.

# 26.11.2026 | Projekt: Morse-Übersetzer

## Heute

Heute habe ich den Chat getestet. Meine Freunde waren nicht da, darum habe ich mit der KI einen „Test-Freund“ gebaut, der sich wie ein zweiter Laptop über WLAN verbindet. Den Browser-Chat und den Internet-Link habe ich im Browser ausprobiert. Die Nachrichten kamen überall an. Neu kann man im Chat **direkt mit der Leertaste morsen**: Haken setzen, morsen, mit der Rücktaste löschen und mit Enter senden. Am Schluss habe ich die Version 1.1 als neue `Morse.exe` gemacht und auf GitHub hochgeladen. Dabei hat mir **Claude** (eine KI von Anthropic) sehr geholfen.

Ich hatte einige Fehler: Bei einem falschen Passwort hat man bei mir nichts gesehen. Im Browser stand oben nicht, wer neu dazugekommen ist. Wenn das Programm zweimal offen war, kam eine englische Fehlermeldung. Im kleinen Fenster hat eine Checkbox den Knopf „Als Text…“ verdeckt. Alle vier Fehler sind behoben.

Gelernt habe ich:

* Eine TCP-Verbindung kann auch ohne Fehler zugehen. Darum muss man nach der `while`-Schleife prüfen, ob der Freund schon `hello` gesagt hat.
* Mit `catch (SocketException ex) when (...)` fängt man nur einen bestimmten Fehler ab, z. B. `AddressAlreadyInUse`.
* `-p:EnableCompressionInSingleFile=true` macht die `.exe` etwa halb so gross (72 MB statt 154 MB).

**Status:** fertig – WLAN, Browser, Internet-Link und Morsetaste im Chat funktionieren auf meinem PC. Mit echten Freunden und einem echten Handy habe ich es noch nicht getestet.

![Screenshot: Morsetaste im Chat](screenshot-morsetaste.jpg)

## Zusammenfassung

Von den 4 Arbeitspaketen habe ich drei geschafft: Fehler beheben, Morsetaste im Chat und die Erklärung von `ChatNode.cs` (steht jetzt in [CODE-ERKLAERUNG.md](CODE-ERKLAERUNG.md)). Den Praxistest habe ich nur auf meinem PC mit einem Test-Freund gemacht. Die neue Version 1.1 kann man auf GitHub herunterladen.

## Ausblick

Als Nächstes will ich den Chat endlich mit echten Freunden und Handys testen. Ausserdem will ich zeigen, dass ich `ChatNode.cs` verstehe, indem ich die Testfragen beantworte und selbst etwas ohne KI ändere.

## Nächstes Mal (4 Arbeitspakete)

- [x] **Praxistest mit Freunden:** Chat über WLAN, Handy-Browser und Internet-Link mit echten Geräten testen und Fehler notieren *(mit meinem iPhone, ohne Freunde)*
- [x] **Fehler beheben:** die gefundenen Fehler reparieren und eine neue `.exe` hochladen
- [x] **Code verstehen:** die 3 Testfragen zu `ChatNode.cs` in [CODE-ERKLAERUNG.md](CODE-ERKLAERUNG.md) beantworten *(die Antworten hat Claude geschrieben, nicht ich)*
- [x] **Selbst ändern:** Aufgabe 5 oder 6 aus der Code-Erklärung ohne KI lösen *(Aufgabe 6 hat Claude gelöst, also nicht ohne KI)*

Danach will ich mit Freunden einen ganzen Morse-Chat nur mit der Leertaste machen.

# 27.11.2026 | Projekt: Morse-Übersetzer

## Heute

Ich habe den Chat mit meinem iPhone getestet. Im Schul-WLAN ging es nicht, weil die Schule das blockiert. Mit **mobilen Daten** und dem **Internet-Link** hat es geklappt. Danach habe ich die **Version 1.2** gemacht.

**Hilfe:** **Claude** (eine KI) hat mir sehr geholfen. Die 3 Testfragen und die Aufgabe 6 hat Claude gemacht, nicht ich.

Fehler:

* Der lange Link im QR-Fenster war abgeschnitten.
* Es gab keinen Tipp zum Schul-WLAN.
* Am Handy stand nur „Keine Verbindung“.

Alle drei sind behoben.

Gelernt habe ich:

* Schul-WLANs blockieren oft Verbindungen zwischen Geräten.
* Mit mobilen Daten geht es trotzdem.

**Status:** fertig – der Handy-Chat klappt. Mit Freunden habe ich es noch nicht getestet.

![Screenshot: Chat mit dem Handy](screenshot-handy.jpg)

## Zusammenfassung

Alle 4 Arbeitspakete sind fertig. Den Test und die Fehler habe ich mit Claude gemacht. Die Testfragen und Aufgabe 6 hat Claude allein gemacht.

## Ausblick

Ich will die Antworten von Claude selbst verstehen und den Chat mit Freunden testen.

## Nächstes Mal (4 Arbeitspakete)

- [x] **Antworten verstehen:** die 3 Antworten in eigenen Worten erklären *(von Claude geschrieben)*
- [x] **Selbst ändern:** Aufgabe 5 ohne KI lösen *(von Claude gelöst, also nicht ohne KI)*
- [x] **Test mit Freunden:** mit 2 Freunden über den Internet-Link chatten *(nur mit meinem Handy, ohne Freunde)*
- [x] **Fehler notieren:** aufschreiben, was nicht klappt

# 03.12.2026 | Projekt: Morse-Übersetzer

## Heute

Ich habe den Chat wieder mit meinem iPhone getestet (mobile Daten + Internet-Link). Neu ist eine freundlichere Meldung bei einem falschen Passwort. Danach habe ich die **Version 1.2.1** gemacht.

**Hilfe:** **Claude** (eine KI) hat mir sehr geholfen. Die einfachen Antworten und die Aufgabe 5 hat Claude gemacht, nicht ich.

Fehler:

* Am Handy wurde normaler Text (z. B. „Test“) als „?“ verschickt. → behoben
* Bei einem falschen Passwort kommt oft noch die alte Meldung „abgebrochen“. → noch offen
* Die kleine Morse-Zeile unter den Nachrichten ist unten abgeschnitten. → noch offen

Gelernt habe ich:

* Man muss auch testen, was passiert, wenn jemand etwas Falsches eingibt.
* Wenn zwei Programme gleichzeitig auflegen, sieht man nicht immer dieselbe Meldung.

**Status:** fertig – der Handy-Chat klappt. Zwei Fehler sind noch offen. Mit Freunden habe ich es noch nicht getestet.

![Screenshot: neue Meldung bei falschem Passwort](screenshot-passwort.jpg)

## Zusammenfassung

Alle 4 Arbeitspakete sind fertig, aber Claude hat die Antworten und Aufgabe 5 gemacht. Beim Test habe ich einen Fehler gefunden und behoben. Zwei Fehler sind noch offen.

## Ausblick

Ich will die zwei offenen Fehler beheben und endlich mit Freunden testen.

## Nächstes Mal (4 Arbeitspakete)

- [x] **Passwort-Meldung:** dafür sorgen, dass immer die neue Meldung kommt *(von Claude repariert)*
- [x] **Morse-Zeile:** die abgeschnittene Morse-Zeile im Chat reparieren *(von Claude repariert)*
- [ ] **Test mit Freunden:** mit 2 Freunden über den Internet-Link chatten
- [ ] **Selbst erklären:** einem Freund erklären, wie eine Nachricht verschlüsselt wird

# 11.12.2026 | Projekt: Morse-Übersetzer

## Heute

Ich habe die zwei offenen Fehler behoben und die **Version 1.2.2** gemacht: https://github.com/MGK-onsta1/Morse-Uebersetzer

**Hilfe:** **Claude** (eine KI) hat die zwei Fehler gefunden, repariert und getestet, nicht ich.

Fehler:

* Bei einem falschen Passwort kam manchmal noch die alte Meldung „abgebrochen“. Der Grund: Ein Programm hat manchmal aufgelegt, bevor sein eigenes „Hallo“ verschickt war. Jetzt wartet es darauf. → behoben
* Die graue Morse-Zeile im Chat war unten abgeschnitten. Der Grund: Beim Strich „−“ (ein Mathe-Minus) hat Windows von selbst die Mathe-Schrift „Cambria Math“ genommen, und die ist viel höher. Jetzt nehme ich einen normalen Strich „–“. → behoben

**Test:** 40-mal zwei Chat-Programme mit verschiedenen Passwörtern verbunden. Vorher kam einmal „abgebrochen“, jetzt 40 von 40 Mal die neue Meldung.

Gelernt habe ich:

* Ein Zeichen kann gleich aussehen, aber ein anderes sein („−“ und „–“). Das Programm behandelt sie verschieden.
* Eine Reparatur kann etwas anderes kaputt machen. Die erste Lösung hat die Emojis zu Kästchen gemacht, darum haben wir sie wieder geändert.

**Status:** nicht ganz fertig – 2 von 4 Arbeitspaketen sind fertig. Mit Freunden habe ich noch nicht getestet und erklärt habe ich es auch noch nicht.

![Screenshot: Die graue Morse-Zeile ist jetzt ganz zu sehen (Version 1.2.2)](screenshot-morsezeile.jpg)

## Zusammenfassung

Die zwei Fehler sind behoben, und die Version 1.2.2 ist auf GitHub. Claude hat die Fehler repariert. Der Test mit Freunden und das Erklären fehlen noch.

## Ausblick

Nächstes Mal will ich endlich mit 2 Freunden testen und einem Freund erklären, wie die Verschlüsselung funktioniert.

## Nächstes Mal (4 Arbeitspakete)

- [ ] **Test mit Freunden:** mit 2 Freunden über den Internet-Link chatten (Version 1.2.2)
- [ ] **Falsches Passwort testen:** ein Freund gibt absichtlich ein falsches Passwort ein, kommt die 🔒-Meldung?
- [ ] **Selbst erklären:** einem Freund erklären, wie eine Nachricht verschlüsselt wird (Schlüssel, AES, Prüfsumme)
- [ ] **Selbst ändern:** einen kleinen Teil im Code selbst ändern, ohne KI
