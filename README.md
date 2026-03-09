[Mannschaft Fragen index.html](https://github.com/user-attachments/files/25847700/Mannschaft.Fragen.index.html)
<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mannschafts-Quiz BW Gold</title>
    <style>
        body { font-family: sans-serif; line-height: 1.4; padding: 15px; background: #f0f2f5; }
        .container { max-width: 650px; margin: auto; background: white; padding: 20px; border-radius: 12px; box-shadow: 0 4px 10px rgba(0,0,0,0.1); }
        .progress { font-size: 0.9em; color: #666; margin-bottom: 10px; font-weight: bold; }
        h2 { color: #d32f2f; margin-top: 0; font-size: 1.2em; }
        .question-text { font-weight: bold; margin-bottom: 15px; display: block; font-size: 1.1em; }
        .option { display: block; background: #f8f9fa; margin-bottom: 8px; padding: 10px 10px 10px 40px; border-radius: 6px; cursor: pointer; position: relative; border: 1px solid #ddd; }
        .option input { position: absolute; left: 12px; top: 12px; width: 18px; height: 18px; }
        .selected { border-color: #d32f2f; background: #fff5f5; }
        button { background: #d32f2f; color: white; border: none; padding: 12px; border-radius: 6px; cursor: pointer; width: 100%; font-size: 16px; font-weight: bold; margin-top: 10px; }
        #feedback { margin-top: 15px; padding: 12px; border-radius: 6px; display: none; font-weight: bold; }
        .correct { background: #d4edda; color: #155724; border: 1px solid #c3e6cb; }
        .wrong { background: #f8d7da; color: #721c24; border: 1px solid #f5c6cb; }
        #next-btn, #override-btn { background: #28a745; display: none; }
        #override-btn { background: #6c757d; font-size: 14px; margin-top: 5px; }
        .stats { text-align: center; padding: 20px; }
        .percent-box { font-size: 2.5em; font-weight: bold; color: #d32f2f; margin: 10px 0; }
    </style>
</head>
<body>

<div class="container">
    <div id="progress" class="progress">Frage 1 von 90</div>
    <div id="quiz-box">
        <span class="question-text" id="question-display"></span>
        <div id="options-display"></div>
        <button id="check-btn" onclick="checkAnswer()">Antwort prüfen</button>
        <div id="feedback"></div>
        <button id="override-btn" onclick="overrideCorrect()">Trotzdem als RICHTIG werten</button>
        <button id="next-btn" onclick="nextQuestion()">Nächste Frage</button>
    </div>
</div>

<script>
    const allQuestions = [
        { id: 1, q: "1 Wer ist nach dem Feuerwehrgesetz Baden-Württemberg für die Aufstellung, Ausrüstung und Unterhaltung der Feuerwehr verantwortlich?", o: {a: "Bund", b: "Land", c: "Kreis", d: "Gemeinde", e: "Kommandant"}, a: ["d"] },
        { id: 2, q: "2 Welches sind Rechtsgrundlagen der Feuerwehr?", o: {a: "Bürgerliches Gesetzbuch", b: "Feuerwehrgesetz Baden-Württemberg", c: "Feuerwehrsatzung der Gemeinde", d: "Landesverfassung Baden-Württemberg"}, a: ["b", "c"] },
        { id: 3, q: "3 Welche der nachfolgenden Aufgaben gehören nicht zu den Pflichtaufgaben der Feuerwehr?", o: {a: "Bekämpfung von Schadenfeuer", b: "Rettung von Menschen aus lebensbedrohlichen Lagen", c: "Feuersicherheitsdienst", d: "Hilfeleistung für Schiffe"}, a: ["c", "d"] },
        { id: 4, q: "4 Was gehört zu den Dienstpflichten eines ehrenamtlich tätigen Angehörigen der Gemeindefeuerwehr?", o: {a: "Am Dienst einschließlich Aus- und Fortbildung regelmäßig und pünktlich teilnehmen", b: "Den dienstlichen Weisungen des Vorgesetzten nachkommen", c: "Bei Alarm unverzüglich zum Gerätehaus kommen", d: "Die Feuerwehrdienst- und Unfallverhütungsvorschriften beachten", e: "Die persönliche Ausrüstung pfleglich behandeln"}, a: ["a", "b", "c", "d", "e"] },
        { id: 5, q: "5 Welches Wahlrecht hat ein aktiver Feuerwehrangehöriger nach dem Feuerwehrgesetz Baden-Württemberg?", o: {a: "Wahl des Kommandanten und dessen Stellvertreter", b: "Wahl des Zugführers", c: "Wahl des Gruppenführers", d: "Wahl der Mitglieder des Feuerwehrausschusses", e: "Wahl des Jugendfeuerwehrwarts", f: "Wahl des Gerätewarts", g: "Wahl des Abteilungs-Kommandanten", h: "Wahl des Unterkreisführers"}, a: ["a", "d", "g"] },
        { id: 6, q: "6 Welche Pflichten obliegen der Bevölkerung nach dem Feuerwehrgesetz Baden-Württemberg?", o: {a: "Obdachlose aufnehmen", b: "Meldepflicht", c: "Hilfeleistungspflicht", d: "Keine Pflichten, nur die Feuerwehr", e: "Bei Sirenenalarm Radio einschalten"}, a: ["b", "c"] },
        { id: 7, q: "7 Wo ist der friedensmäßige Katastrophenschutz in Baden-Württemberg geregelt?", o: {a: "Im Feuerwehrgesetz Baden-Württemberg (FwG)", b: "Im Landeskatastrophenschutzgesetz (LKatSG)", c: "Im Gesetz über die Erweiterung des Katastrophenschutzgesetzes"}, a: ["b"] },
        { id: 8, q: "8 Welche Aufgaben können von der Feuerwehr im Katastrophenschutz übernommen werden?", o: {a: "ABC-Dienst", b: "Sanitätsdienst", c: "Versorgungsdienst", d: "Brandschutzdienst", e: "Instandsetzungsdienst", f: "Veterinärdienst", g: "Fernmeldedienst"}, a: ["a", "d", "g"] },
        { id: 9, q: "9 Wie werden Einheiten in der Feuerwehr bezeichnet?", o: {a: "Trupp", b: "Feuerwehr-Kompanie", c: "Zug", d: "Staffel", e: "Maschinist", f: "Gruppenführer", g: "Gruppe", h: "Verband"}, a: ["a", "c", "d", "g", "h"] },
        { id: 10, q: "10 Farbige Westen kennzeichnen die verschiedenen Führungsebenen im Feuerwehreinsatz. Welche der folgenden Kombinationen ist richtig?", o: {a: "Einsatzleiter = gelb; Fahrzeugführer = grün; Abschnittsleiter = weiß", b: "Fahrzeugführer = blau; Einsatzleiter = rot; Abschnittsleiter = gelb", c: "Fahrzeugführer = blau; Abschnittsleiter = weiß; Einsatzleiter = gelb"}, a: ["c"] },
        { id: 11, q: "11 Woraus ergeben sich die Ausbildungsrichtlinien für Freiwillige Feuerwehren?", o: {a: "Feuerwehrgesetz Baden-Württemberg", b: "Unfallverhütungsvorschrift „Feuerwehr“", c: "Normblätter", d: "Feuerwehr-Dienstvorschriften", e: "Regelwerk des Gemeindeunfallversicherungsverbands", f: "Straßenverkehrsrecht"}, a: ["a", "b", "d"] },
        { id: 12, q: "12 Wie erkennen Sie, dass der Gruppenführer einen Einsatz ohne Bereitstellung durchführen will?", o: {a: "Durch Angabe der Wasserentnahmestelle", b: "An der Lage des Verteilers", c: "Durch die Worte „zum Einsatz fertig“", d: "Durch das Wort „vor“"}, a: ["d"] },
        { id: 13, q: "13 Welche Aufgaben hat der Angriffstrupp innerhalb der Löschgruppe?", o: {a: "Er ist verantwortlich für die Wasserversorgung zwischen Verteiler und den Strahlrohren", b: "Er rettet; insbesondere aus Bereichen, die nur mit Atemschutzgeräten betreten werden können, er nimmt das erste Rohr vor, er setzt den Verteiler", c: "Er ist für die Verkehrssicherung verantwortlich", d: "Er bringt grundsätzlich mit dem Melder die tragbaren Leitern in Stellung"}, a: ["b"] },
        { id: 14, q: "14 Welche Aufgabe hat der Melder innerhalb der Löschgruppe?", o: {a: "Er bedient grundsätzlich den Verteiler", b: "Er bildet mit dem Maschinisten einen Trupp", c: "Er übernimmt befohlene Aufgaben, z.B. Übermittlung von Nachrichten (Befehle, Lagemeldungen), Betreuung von Personen", d: "Er wird innerhalb der Löschgruppe nur bei der Vornahme der Steckleiter eingesetzt", e: "Er ist als freier Mann in erster Linie verantwortlich für die Versorgung von Verletzten"}, a: ["c"] },
        { id: 15, q: "15 Untrügliches Zeichen dafür, dass das Löschmittel Wasser seine Wirkung getan hat, ist die Dampfbildung über dem Brandherd. Es gilt „Wasser halt!“, wenn:", o: {a: "Sich weder Rauch noch Dampf mehr über dem Brandherd bildet", b: "Eine deutlich erkennbare Wasserschicht über dem brennbaren Material aufgebracht wurde", c: "Kein dunkler Rauch, sondern nunmehr weißer Wasserdampf über dem Brandherd aufsteigt", d: "Die Rauchbildung deutlich nachgelassen hat"}, a: ["c"] },
        { id: 16, q: "16 In welcher Bandlage und Verkehrsart wird in Baden-Württemberg der Funkverkehr bei den Feu- erwehren im 2 m Bereich durchgeführt?", o: {a: "Gegenverkehr / Oberband", b: "Wechselverkehr / Unterband", c: "Wechselverkehr / Oberband"}, a: ["b"] },
        { id: 17, q: "17 Wie viel Feuerwehrangehörige müssen ein B-Strahlrohr (fünf bis sechs bar) mit Stützkrümmer im Einsatz und bei Übungen halten?", o: {a: "Zwei", b: "Drei", c: "Nicht vorgeschrieben"}, a: ["a"] },
        { id: 18, q: "18 Welche Aufgaben müssen bei Feuersicherheitswachen wahrgenommen werden?", o: {a: "Kontrolle, dass Flächen und Zufahrten für Feuerwehrfahrzeuge frei sind", b: "Rettungswege freihalten", c: "Streitigkeiten von Festteilnehmern schlichten / verbieten", d: "Notbeleuchtung bei Ausfall reparieren", e: "Funk- beziehungsweise Telefonverbindung zur Feuerwehr-Leitstelle überprüfen"}, a: ["a", "b", "e"] },
        { id: 19, q: "19 Der Sprechfunk wird durch den Anruf eröffnet: Welche Reihenfolge ist richtig?", o: {a: "Rufnamen/-zeichen der Gegenstelle(n), Wort „von“, Eigener Rufnamen/-zeichen, Aufforderung „kommen“", b: "Rufnamen/-zeichen der Gegenstelle(n), Aufforderung „kommen Sie“, Wort „für“, Eigener Rufnamen/-zeichen"}, a: ["a"] },
        { id: 20, q: "20 Welche Grundsätze sind bei der Abwicklung des Sprechfunkverkehrs zu beachten?", o: {a: "Teilnehmer mit Sie anreden", b: "Schnell sprechen, damit das Funkgespräch kurz ist", c: "Zahlen unverwechselbar aussprechen", d: "Deutlich und nicht zu schnell sprechen", e: "Abkürzungen (z.B. TSF-W) benutzen, damit Funkkanal schneller frei wird", f: "Schwer verständliche Worte gegebenenfalls buchstabieren", g: "Strenge Funkdisziplin einhalten", h: "Höflichkeitsformeln unterlassen", i: "Laut sprechen, damit Nebengeräusche unterdrückt werden", j: "Personennamen nur in begründeten Fällen nennen"}, a: ["a", "c", "d", "f", "g", "h", "j"] },
        { id: 21, q: "21 Mit welchen Knoten soll eine Schlauchleitung mit Strahlrohr festgebunden werden, um sie in ein Obergeschoss hochzuziehen?", o: {a: "Zimmermannschlag", b: "Halbschlag", c: "Doppelschlinge und Halbschlag", d: "Schotenstich und Halbschlag", e: "Mastwurf und Halbschlag", f: "Pfahlstich"}, a: ["c", "e"] },
        { id: 22, q: "22 Zur Rettung und Sicherung von Personen wird ein Brustbund angelegt. Welche Knoten / Stiche werden zur Sicherung verwendet?", o: {a: "Zimmermannschlag", b: "Doppelschlinge", c: "Schotenstich", d: "Pfahlstich und Spierenstich"}, a: ["d"] },
        { id: 23, q: "23 Welche Knoten und Stiche müssen entsprechend der Richtlinie für die Leistungsübung Silber beim Verlegen der Saugleitung verwendet werden?", o: {a: "Pfahlstich", b: "Schotenstich", c: "Mastwurf", d: "Halbschlag", e: "Zimmermannschlag", f: "Doppelschlinge"}, a: ["c", "d", "e"] },
        { id: 24, q: "24 Welche Aussage ist richtig?", o: {a: "Gefahren durch Atemgifte bestehen nur in geschlossenen Räumen", b: "Bei Nachlöscharbeiten muss Atemschutz getragen werden", c: "Stickgase sind mit den menschlichen Sinnen wahrnehmbar", d: "Filtergeräte nur im Freien einsetzen"}, a: ["b"] },
        { id: 25, q: "25 Wie viel Atemschutzgeräteträger müssen mindestens zur Verfügung stehen, wenn ein Atem- schutztrupp eingesetzt werden muss?", o: {a: "Zwei (ohne Sicherheitstrupp)", b: "Drei", c: "Sechs", d: "Vier (zwei im Einsatz, zwei als Sicherheitstrupp)"}, a: ["a", "d"] },
        { id: 26, q: "26 Wie kann ein Feuerwehrangehöriger Sauerstoffmangel bei einem Brand wahrnehmen, bezie- hungsweise erkennen?", o: {a: "Er kann es nicht wahrnehmen", b: "Er wird müde", c: "Durch stechenden Geruch"}, a: ["a"] },
        { id: 27, q: "27 Wie ist die prozentuale Zusammensetzung der Einatemluft?", o: {a: "Sauerstoff 17 %", b: "Sauerstoff 21 %", c: "Stickstoff 78 %", d: "Stickstoff 4 %", e: "Kohlenstoffdioxid 0,04 %", f: "Kohlenstoffmonoxid 4 %", g: "Edelgase u.a. 0,96 %"}, a: ["b", "c", "e", "g"] },
        { id: 28, q: "28 Wie prüft man eine Atemschutzmaske auf Dichtigkeit vor dem Einsatz?", o: {a: "Da die Atemschutzmaske in der Atemschutzwerkstatt geprüft wurde, ist dies vor dem Einsatz nicht mehr erforderlich", b: "Durch Sichtprüfung", c: "Lungenautomat anschrauben, beide Flaschen schließen und Maskeninnenraum leer atmen", d: "Maske aufsetzen und Gummibänder anziehen, danach mit Handfläche Anschlussstück verschließen, tief einatmen, Maske muss ans Gesicht angezogen werden"}, a: ["d"] },
        { id: 29, q: "29 Wie kann ein Feuerwehrangehöriger die Anzeichen eines Schocks bei einem Verunfallten erken- nen?", o: {a: "Frieren, zittern", b: "Kalter Schweiß, kalte feuchte Haut", c: "Auffallende Unruhe, nicht der Situation entsprechende Reaktionen", d: "Heiterkeit, lässige Art", e: "Durch Angabe von Angstgefühl des Verunfallten", f: "Durch schneller und schwächer werdenden Puls"}, a: ["a", "b", "c", "e", "f"] },
        { id: 30, q: "30 Welche Maßnahmen sind eventuell von einem Feuerwehrangehörigen zu ergreifen, um einem Schock-Verletzten zu helfen?", o: {a: "Blutstillung", b: "Schock-Lagerung", c: "Wärmeerhaltung", d: "Notruf veranlassen", e: "Infusion vorbereiten", f: "Führen eines Überwachungsbogens", g: "Überwachung von Puls, Blutdruck, Atmung und Bewusstseinslage", h: "Verletzten ca. 200 Meter vom Unfallort entfernen und durch Gespräche ablenken", i: "Schock-Verletzten durch „Nichtbeachtung“ beruhigen lassen"}, a: ["a", "b", "c", "d", "g"] },
        { id: 31, q: "31 Sie treffen an einer Einsatzstelle eine bewusstlose Person an. Welche Maßnahmen sind zu ergreifen?", o: {a: "Herz-Lungen-Wiederbelebung durchführen", b: "Rettung aus dem Gefahrenbereich", c: "Verletzten in stabile Seitenlage bringen", d: "Notruf veranlassen / Rettungsdienst anfordern", e: "Atmung und Kreislauf kontrollieren", f: "Person gegen Auskühlung schützen", g: "Der Person zur Beruhigung etwas zu trinken geben", h: "Person auf eventuelle Knochenbrüche untersuchen"}, a: ["b", "c", "d", "e", "f"] },
        { id: 32, q: "32 Welche Maßnahmen sollen bei Personen mit Brandverletzungen durchgeführt werden?", o: {a: "Verbrannte Körperteile gründlich mit Mehl bestäuben", b: "Verbrannte Körperteile mit Körperschutz-Öl bedecken", c: "Verbrennungen an Armen und Beinen mit viel Wasser drucklos behandeln", d: "Atmung und Kreislauf überwachen", e: "Person durch Bewegung bei Bewusstsein halten", f: "Notruf durchführen", g: "Verbrannte Körperteile mit Brandwundenverbandstuch abdecken", h: "Anklebende Kleidungsstücke entfernen, um Infektion zu vermeiden"}, a: ["c", "d", "f", "g"] },
        { id: 33, q: "33 Welche Maßnahmen sind bei starken Blutungen, zum Beispiel aus Armen oder Beinen, durchzu- führen?", o: {a: "Sofort verletzte Körperteile abbinden", b: "Sterile Wundbedeckung auflegen", c: "Mit Verbandspäckchen Kompressionsverband anlegen", d: "Oberkörper hoch lagern", e: "Verletztes Körperteil hoch lagern", f: "An geeigneter Stelle Blutgefäß abdrücken, bis Druckverband angelegt ist"}, a: ["b", "c", "e", "f"] },
        { id: 34, q: "34 Welche spezielle und persönliche Schutzausrüstung muss je nach Lage und Aufgabe getragen werden?", o: {a: "Feuerwehr-Sicherheitsschuhwerk", b: "Atemschutzgerät", c: "Beleuchtungsgerät", d: "Feuerwehrhelm mit Nackenschutz", e: "Feuerwehr-Schutzanzug", f: "Handsprechfunkgerät", g: "Feuerwehr-Haltegurt mit Feuerwehrbeil", h: "Feuerwehr- Schutzhandschuhe"}, a: ["a", "b", "d", "e", "g", "h"] },
        { id: 35, q: "35 Welches Gerät muss der Angriffstrupp beim Schaumrohr-Einsatz mit vornehmen?", o: {a: "Truppführer - Zumischer und D-Ansaugschlauch, Truppmann - Schaumrohr", b: "Truppführer - Zumischer, Schaumrohr und D-Ansaugschlauch, Truppmann - zwei Schaummittelbehälter", c: "Truppführer - zwei Schaummittelbehälter und D-Ansaugschlauch, Truppmann - Schaumrohr und Zumischer"}, a: ["c"] },
        { id: 36, q: "36 Welche Warnausrüstungen werden im Allgemeinen zur Einsatzstellenabsicherung verwendet?", o: {a: "Elektronenblitz-Warngerät", b: "Verkehrsleitkegel mit Reflex-Folie", c: "Verkehrszeichen „Gefahrstelle“", d: "Warndreieck, Winkerkelle beleuchtet", e: "Warnflagge, Warnleuchte", f: "Leitbake (Warnbake)", g: "Signalleine", h: "Absperrleine (Flatterleine)"}, a: ["a", "b", "d", "e", "h"] },
        { id: 37, q: "37 Was müssen Sie beachten bei der Benutzung beziehungsweise beim In-Stellung-Bringen von tragbaren Leitern?", o: {a: "Fester Untergrund", b: "Anstellwinkel 55° bis 60°", c: "Leiterspitze ca. ein Meter über die Brüstung", d: "Abstand des Fußteils ca. vier Meter von der Wand", e: "Haken- und Klappleitern dürfen nur von einer Person bestiegen werden", f: "Bei Schiebleitern die Fallhaken auf richtigen Sitz prüfen", g: "Anstellwinkel bei Steckleitern ca. 65° bis 75°", h: "Leitern mit Stützstangen dürfen im Freistand nur drei Meter über die Stützen hinaus bestiegen werden"}, a: ["a", "c", "e", "f", "g"] },
        { id: 38, q: "38 Welche Leiter führt ein Löschgruppenfahrzeug LF 10 nach Norm mit sich?", o: {a: "Steckleiter 2-teilig", b: "Steckleiter 4-teilig", c: "Schiebleiter 3-teilig", d: "Hakenleiter", e: "Klappleiter", f: "Strickleiter"}, a: ["b"] },
        { id: 39, q: "39 Wie viel Feuerwehrangehörige (ohne Maschinist) werden benötigt, um eine 4-teilige Steckleiter nach Feuerwehr-Dienstvorschrift 10 „Tragbare Leitern“ in Stellung zu bringen?", o: {a: "Zwei Personen", b: "Drei Personen", c: "Drei oder vier Personen", d: "Dier Personen", e: "Staffelbesatzung"}, a: ["b", "c", "d"] },
        { id: 40, q: "40 Druckschläuche zur Förderung von Wasser sind genormt. Bezüglich der Maße sind welche Aus- sagen richtig?", o: {a: "Druckschlauch D = 5 m lang, Ø 25 mm", b: "Druckschlauch D = 20 m lang, Ø 25 mm", c: "Druckschlauch C = 15 m lang, Ø 42 mm", d: "Druckschlauch C = 15 m lang, Ø 52 mm", e: "Druckschlauch C = 30 m lang, Ø 42 mm", f: "Druckschlauch B = 5 m lang, Ø 75 mm", g: "Druckschlauch B = 15 m lang, Ø 75 mm", h: "Druckschlauch B = 20 m lang, Ø 75 mm", i: "Druckschlauch A = 10 m lang, Ø 100 mm", j: "Druckschlauch A = 20 m lang, Ø 110 mm"}, a: ["a", "c", "d", "e", "f", "h", "j"] },
        { id: 41, q: "41 Welche der folgenden Armaturen gehören zur Gruppe: „Armaturen zur Wasserfortleitung“?", o: {a: "Stützkrümmer", b: "Kupplungen", c: "Druckbegrenzungsventil", d: "Standrohr", e: "Verteiler", f: "Sammelstück"}, a: ["b", "c", "e", "f"] },
        { id: 42, q: "42 An welchem Abgang wird ein Sonderrohr am Verteiler angekuppelt?", o: {a: "Links", b: "Rechts", c: "Mitte", d: "Wird separat verlegt und nicht am Verteiler angekuppelt"}, a: ["c"] },
        { id: 43, q: "43 Wie ist die sinnvolle Verlegerichtung von Druckschläuchen aus Schlauchtragekörben?", o: {a: "Wird Leitung von anderem Trupp verlegt - vom Strahlrohr in Richtung Verteiler", b: "Legt der Trupp die Leitung selbst - vom Verteiler in Richtung Strahlrohr", c: "Nicht vorgeschrieben"}, a: ["a", "b"] },
        { id: 44, q: "44 Bei tragbaren Schaumstrahlrohren und -geräten kommen als Verschäumungsbereiche in Betracht:", o: {a: "Schwerschaum = Verschäumungszahl 4 bis 20", b: "Mittelschaum = Verschäumungszahl über 20 bis 200", c: "Leichtschaum = Verschäumungszahl über 20 bis 1000", d: "Mittelschaum = Verschäumungszahl über 20 bis 1000", e: "Schwerschaum = Verschäumungszahl 10 bis 50"}, a: ["a", "b"] },
        { id: 45, q: "45 Wie lautet das „Hebel-Gesetz“?", o: {a: "Kraft x Kraftarm = Last x Lastarm", b: "Last x Lastarm = Last x Kraftarm", c: "Kraft x Weg = Last x Zeit", d: "Ein Hebel ist im Gleichgewicht, wenn alle linksdrehenden Momente so groß sind wie alle rechtsdrehenden"}, a: ["a", "d"] },
        { id: 46, q: "46 Bei welcher Rolle wird der für die Bewegung erforderliche Kraftaufwand um die Hälfte vermindert?", o: {a: "Feste Rolle", b: "Lose Rolle", c: "Mehrere Rollen"}, a: ["b"] },
        { id: 47, q: "47 Was ist eine Verbrennung?", o: {a: "Eine Naturerscheinung", b: "Eine physikalische Zersetzung", c: "Ein chemisch-physikalischer Vorgang"}, a: ["c"] },
        { id: 48, q: "48 Welche Grundvoraussetzungen müssen für eine Verbrennung vorhanden sein?", o: {a: "Brennbahrer Stoff", b: "Sauerstoff", c: "Richtiges Mischungsverhältnis zwischen brennbarem Stoff und Sauerstoff", d: "Zündenergie", e: "Glimmtemperatur", f: "Verbrennungstemperatur", g: "Obere Explosionsgrenze", h: "Flammpunkt"}, a: ["a", "b", "c", "d"] },
        { id: 49, q: "49 Brennbare Stoffe sind nach ihrem Aggregatzustand und Brandverhalten in Brandklassen eingeteilt. Welche Aussage ist richtig?", o: {a: "Brandklasse A = feste brennbare Stoffe", b: "Brandklasse A = Flüssigkeiten mit Flammpunkt kleiner 21° C, nicht wasserlöslich", c: "Brandklasse B = alle brennbare, wasserlösliche Flüssigkeiten", d: "Brandklasse B = flüssige brennbare Stoffe", e: "Brandklasse B = flüssig werdende, abtropfende brennbare Kunststoffe", f: "Brandklasse C = alle brennbaren Kohlenwasserstoffe", g: "Brandklasse C = gasförmige brennbare Stoffe", h: "Brandklasse D = brennbare Metalle", i: "Brandklasse F = Speiseöle und -fette"}, a: ["a", "d", "g", "h", "i"] },
        { id: 50, q: "50 Welche Hauptlöscheffekte kennen Sie?", o: {a: "Stickeffekt", b: "Knalleffekt", c: "Mischeffekt", d: "Kühleffekt", e: "Verschäumungseffekt", f: "Druckeffekt", g: "Inhibitionseffekt (antikatalytischer Löscheffekt)"}, a: ["a", "d", "g"] },
        { id: 51, q: "51 Welche der nachfolgenden Aussagen ist richtig? Aus einem Liter Wasser können bei vollständi- gem Verdampfen entstehen:", o: {a: "1.000 Liter Wasserdampf", b: "1.500 Liter Wasserdampf", c: "1.700 Liter Wasserdampf", d: "2.000 Liter Wasserdampf", e: "Wasser lässt sich nicht vollständig verdampfen"}, a: ["c"] },
        { id: 52, q: "52 Welches der nachfolgenden Gase beziehungsweise Dämpfe hat den größten Zündbereich?", o: {a: "Propan", b: "Methan", c: "Benzindämpfe", d: "Acetylen", e: "Benzoldämpfe", f: "Alkoholdämpfe", g: "Kohlenstoffmonoxid"}, a: ["d"] },
        { id: 53, q: "53 Welcher Stoff gehört in welche Brandklasse?", o: {a: "Gummi - Brandklasse C", b: "Koks - Brandklasse A", c: "Wasserstoff - Brandklasse C", d: "Propan - Brandklasse B", e: "Alkohol - Brandklasse A", f: "Aluminium - Brandklasse D", g: "Polyvinylchlorid - Brandklasse E"}, a: ["b", "c", "f"] },
        { id: 54, q: "54 Welche Auswirkung kann Wärme auf Stoffe bei einem Brand hervorrufen?", o: {a: "Änderung des Aggregatzustandes", b: "Ausdehnung des Stoffes", c: "Änderung der Temperatur", d: "Änderung der Festigkeit", e: "Zerstörung der Moleküle", f: "Druckanstieg in Behältern"}, a: ["a", "b", "c", "d", "e", "f"] },
        { id: 55, q: "55 Wie kann Wärme übertragen werden?", o: {a: "Wärmeleitung", b: "Flugfeuer", c: "Wärmeströmung", d: "Wärmestrahlung"}, a: ["a", "c", "d"] },
        { id: 56, q: "56 Welches giftige Gas entsteht hauptsächlich bei einer unvollkommenen Verbrennung und wie ist die chemische Formel des Gases?", o: {a: "Stickoxid", b: "Kohlenstoffdioxid", c: "Kohlenstoffmonoxid", d: "Polyvinylchlorid", e: "CO2", f: "H2SO4", g: "CO", h: "HCl"}, a: ["c", "g"] },
        { id: 57, q: "57 Druckgasflaschen werden ihrem Inhalt entsprechend durch Farben gekennzeichnet. Welches Gas ist in roten Druckgasflaschen?", o: {a: "Sauerstoff", b: "Acetylen", c: "Kohlenstoffdioxid", d: "Propan / Butan", e: "Wasserstoff", f: "Atemluft"}, a: ["e"] },
        { id: 58, q: "58 Druckgasflaschen haben je nach Inhalt verschiedene Anschlüsse. Welches Gas wird über Manometer mit Bügelanschluss entnommen?", o: {a: "Kohlenstoffmonoxid", b: "Kohlenstoffdioxid", c: "Sauerstoff", d: "Stickstoff", e: "Acetylen", f: "Propan / Butan"}, a: ["e"] },
        { id: 59, q: "59 Was verstehen Sie unter Wärmestrahlung?", o: {a: "Wärmestrahlung ist nur innerhalb eines Stoffes möglich", b: "Wärmestrahlung ist eine elektromagnetische Welle", c: "Wärmestrahlung ist in Wirkung an ein Medium gebunden", d: "Wärmestrahlung ist nur bei Glutbränden möglich"}, a: ["b"] },
        { id: 60, q: "60 Welche Arten von Schaummitteln führt die Feuerwehr in der Regel auf ihren Löschfahrzeugen mit?", o: {a: "Mehrbereichsschaummittel", b: "Sonderschaummittel", c: "Proteinschaummittel", d: "Leichtschaummittel"}, a: ["a"] },
        { id: 61, q: "61 Welche Verschäumungen (Mehrbereichsschaummittel) können nicht mit einem tragbaren Schaumstrahlrohr hergestellt werden?", o: {a: "Schwerschaum", b: "Mittelschaum", c: "Leichtschaum"}, a: ["c"] },
        { id: 62, q: "62 Was müssen Sie beim Einsatz bei Metallbränden beachten?", o: {a: "Löschmittel mit hohem Druck aufbringen", b: "Nur Kohlenstoffdioxidlöscher verwenden", c: "Kein Wasser als Löschmittel verwenden", d: "Metallbrandpulver drucklos aufbringen", e: "Mit reichlich Salz Metallbrand abdecken"}, a: ["c", "d", "e"] },
        { id: 63, q: "63 Welcher Sicherheitsabstand muss von einer elektrischen Anlage (15.000 Volt) mit einem C- Strahlrohr (Sprühstrahl, Mundstückdurchmesser 12 mm, Druck 5 bar) eingehalten werden?", o: {a: "Ein Meter", b: "Drei Meter", c: "Fünf Meter", d: "Zehn Meter"}, a: ["c"] },
        { id: 64, q: "64 Welche Einsatzgrundsätze sind richtig?", o: {a: "Menschen- und Tierrettung vor Brandbekämpfung", b: "Außenangriff ist die Regel, damit niemand gefährdet wird", c: "Bei Innenangriff ist Vollstrahl richtig, da die Wurfweite des Löschstrahls erhöht wird", d: "Brandbekämpfung gegen den Wind (Ausnahme mit Pulverlöscher)", e: "In einen Brandraum erst eindringen, wenn Wasser am Strahlrohr vorhanden ist", f: "Türen zu geschlossenen Brandräumen nur unter Schutz in gebückter Haltung öffnen", g: "Türen zu geschlossenen Brandräumen dürfen nicht geöffnet werden, da Brandausbreitung in den Flur besteht"}, a: ["a", "d", "e", "f"] },
        { id: 65, q: "65 Durch welche Ursachen können Einstürze entstehen?", o: {a: "Abbrand von Baustoffen", b: "Lockerung des Baugefüges", c: "Abplatzen von Natursteinen durch Wärmeeinwirkung", d: "Explosionen", e: "Längenänderungen von Bauteilen"}, a: ["a", "b", "c", "d", "e"] },
        { id: 66, q: "66 Auf einer Karte mit Maßstab 1:50.000 ist ein Objekt zwei Zentimeter lang. Wie lang ist dieses Objekt in der Wirklichkeit?", o: {a: "100 Meter", b: "500 Meter", c: "1000 Meter"}, a: ["c"] },
        { id: 67, q: "67 Wie lange sind die Seiten eines Planquadrates beim Maßstab 1:50.000?", o: {a: "Zwei Zentimeter", b: "Vier Zentimeter", c: "Acht Zentimeter"}, a: ["a"] },
        { id: 68, q: "68 Mit welchen Hilfsmitteln können Koordinaten festgelegt werden?", o: {a: "Planzeiger", b: "Kompass", c: "Lineal", d: "Winkelmesser", e: "Zirkel"}, a: ["a", "c"] },
        { id: 69, q: "69 Nennen Sie Vorteile des Unterflurhydranten!", o: {a: "Geringere Anschaffungskosten als ein Überflurhydrant", b: "Leichtes Auffinden (auch bei Schnee und Dunkelheit)", c: "Behinderung des Verkehrs"}, a: ["a"] },
        { id: 70, q: "70 Nennen Sie Vorteile des Überflurhydranten!", o: {a: "Schnelle Einsatzmöglichkeit", b: "Leichtes Auffinden (auch bei Dunkelheit oder Schnee)", c: "Geringere Anschaffungskosten als ein Unterflurhydrant", d: "Keine Behinderung des Verkehrs"}, a: ["a", "b"] },
        { id: 71, q: "71 Welche Arten von Hydranten kennen Sie und für welche Zwecke können sie benutzt werden?", o: {a: "Unterflurhydranten", b: "Überflurhydranten", c: "Schachthydranten (württembergische Unterflurhydranten)", d: "Entnahme von Löschwasser"}, a: ["a", "b", "c", "d"] },
        { id: 72, q: "72 Welche Bedeutung haben orangefarbene Warntafeln an Lastkraftwagen oder Tankkesselwagen?", o: {a: "Es wird Abfall transportiert", b: "Es wird kein Gefahrgut transportiert", c: "Es wird Gefahrgut im Sinne der Gefahrgutverordnung Straße (GGVSEB) transportiert", d: "Es wird nur Gefahrgut transportiert, wenn die Warntafeln mit Zahlen versehen sind"}, a: ["c"] },
        { id: 73, q: "73 Welche Bedeutung haben Zahlen und eventuell ein Buchstabe auf orangefarbenen Warntafeln an Fahrzeugen?", o: {a: "Obere Nummer dient zur Kennzeichnung der Gefahr", b: "Untere Nummer dient zur Kennzeichnung des Stoffs", c: "Untere Nummer ist die Stoff-Nummer oder so genannte UN-Nummer", d: "Ein X vor der Gefahr-Nummer bedeutet, dass kein Wasser zum Löschen verwendet werden darf"}, a: ["a", "b", "c", "d"] },
        { id: 74, q: "74 Wer ist für eine ausreichende Löschwasserversorgung verantwortlich?", o: {a: "Gebäude-Brandversicherung", b: "Kommandant", c: "Gemeinde", d: "Landkreis"}, a: ["c"] },
        { id: 75, q: "75 Welche Arten von Kennzeichnungen beziehungsweise Begleitpapieren können auf einen Gefahrgut-Transport hinweisen?", o: {a: "Orangefarbene Warntafeln mit und ohne Zahlen", b: "Gefahrzettel nach Gefahrgut-Verordnung-Straße (GGVSEB)", c: "Frachtbrief", d: "Fahrzeugbeschriftung (z. B. „Mineralölhandel XY“)", e: "Unfall-Merkblatt nach GGVSEB", f: "Blaue und grüne Drapierung von Militär-Fahrzeugen", g: "Gefahrensymbol und Gefahrenbezeichnungen nach Gefahrstoffverordnung (GefStoffV)"}, a: ["a", "b", "c", "d", "e", "g"] },
        { id: 76, q: "76 In einem Betrieb sehen Sie ein Behältnis mit einem Totenkopf als Gefahrensymbol. Welche Gefahrenbezeichnung hat dieses Symbol in Bezug auf den Inhalt nach der Gefahrstoff-Verordnung?", o: {a: "Stark ätzend", b: "Gesundheitsschädlich", c: "Giftig oder sehr giftig", d: "Explosionsgefährlich", e: "Krebserzeugend", f: "Erbgutverändernd"}, a: ["c"] },
        { id: 77, q: "77 Wie verhalten Sie sich als Angriffstrupp im Innenangriff, wenn brennende Behältnisse mit Gefahrensymbolen angetroffen werden?", o: {a: "Sie löschen sofort die Gefahrstoffe", b: "Sie melden die Art der Gefahrstoffe", c: "Sie beschreiben die Gefahrensymbole", d: "Sie treten sofort den Rückzug an", e: "Sie schalten sofort von Sprühstrahl auf Vollstrahl um", f: "Sie geben sofort eine Lagemeldung ab", g: "Sie warten auf Anweisungen", h: "Sie kühlen sofort", i: "Sie begeben sich in Deckung", j: "Sie schätzen die Situation als besondere Gefahr ein"}, a: ["b", "c", "f", "g", "i", "j"] },
        { id: 78, q: "78 Was bedeutet im Sinne der FwDV die so genannte „GAMS-Regel“?", o: {a: "„G“ steht für - Gefahr erkennen", b: "„A“ steht für - Absperren", c: "„M“ steht für - Menschenrettung durchführen", d: "„S“ steht für - Spezialkräfte alarmieren", e: "Es gibt keine „GAMS-Regel“"}, a: ["a", "b", "c", "d"] },
        { id: 79, q: "79 Was muss beim Heben von Lasten beachtet werden?", o: {a: "Sich nicht unter der Last aufhalten", b: "Angehobene Last braucht nicht gesichert zu werden", c: "Bei Hydraulikhebern braucht die Last nicht gesichert werden"}, a: ["a"] },
        { id: 80, q: "80 Können Sie an einem Tankfahrzeug mit orangefarbigen Warntafeln erkennen, ob der Tank bezie- hungsweise die Tankkammern leer sind?", o: {a: "Ja, da bei leeren Tanks die orangefarbigen Warntafeln verdeckt sein müssen", b: "Nein, in keinem Fall", c: "Ja, da die orangefarbigen Warntafeln nur bei vollem Tank mit Gefahrnummern beziffert sind"}, a: ["b"] },
        { id: 81, q: "81 Was beinhaltet die Sichtprüfung an hydraulischen Rettungsgeräten nach einem Einsatz?", o: {a: "Zustand der Schläuche und Kupplungen", b: "Riffelungen an den Spreizerspitzen", c: "Öldruckkontrolle", d: "Zustand der Ketten und Verbindungselemente", e: "Zustand der Schneidmesser", f: "FI-Schutzschalter überprüfen", g: "Lagerbolzen der Spreizarme prüfen", h: "Spreizarme ganz schließen und unter Druck abstellen"}, a: ["a", "b", "d", "e"] },
        { id: 82, q: "82 Was muss bei der Überdruckbelüftung beachtet werden?", o: {a: "Es besteht die Gefahr, dass sich das Feuer durch den Luftstrom schnell ausbreitet", b: "Die Luftaustrittsöffnung darf maximal 1,5fach so groß wie die Eintrittsöffnung sein"}, a: ["a", "b"] },
        { id: 83, q: "83 Was ist beim Einsatz mit hydraulischen Rettungsgeräten zu beachten?", o: {a: "Nur ausgebildete Feuerwehrangehörige am Gerät einsetzen", b: "Nach Möglichkeit Vorsatzschneidgerät benutzen", c: "Keine losen Teile ungesichert abschneiden", d: "Schneidgerät möglichst rechtwinklig am zu schneidenden Teil ansetzen", e: "Schneidgerät möglichst im spitzen Winkel am zu schneidenden Teil ansetzen", f: "Hydraulischer Spreizer möglichst erschütterungsfrei ansetzen", g: "Windschutzscheibe nur mit Spreizerspitze zerstören", h: "Gehärtete Teile (z.B. Lenksäule) nur mit Volllast abschneiden"}, a: ["a", "c", "d", "f"] },
        { id: 84, q: "84 Welche Arten von Trennschleifern gibt es und was muss im Einsatz aus Sicherheitsgründen beachtet werden?", o: {a: "Motor- und Elektrotrennschleifer", b: "Brandschutz sicherstellen", c: "Trennscheibe mit geringer Drehzahl ansetzen", d: "Trennrichtung bestimmen, bevor das Gerät angesetzt wird", e: "Seitlicher Druck auf die Trennscheibe ist zu vermeiden", f: "Trennscheibe vor Benutzung auf Elastizität prüfen", g: "Trennscheiben sind für alle Materialien verwendbar"}, a: ["a", "b", "d", "e"] },
        { id: 85, q: "85 Wie ist zu reagieren, wenn ein Truppangehöriger im Innenangriff verunfallt und Verstärkung zur Rettung benötigt wird?", o: {a: "Übernahme des Handsprechfunkgerätes", b: "Druckkontrolle des eigenen Atemschutzgerät und des Atemschutzgerätes des Verunfallten", c: "Notfallmeldung mit dem Kennwort: „Mayday“ per Funk eindeutig kennzeichnen", d: "Den Verunfallten entlang der Rückwegsicherung retten"}, a: ["a", "b", "c", "d"] },
        { id: 86, q: "86 Welche Aufgaben sind dem Atemschutzgeräteträger zuzuordnen?", o: {a: "Sicherstellung der Atemschutzüberwachung", b: "Gerätesichtprüfung", c: "Einsatzkurzprüfung vor dem Einsatz", d: "Regelmäßige Prüfung des Luftvorrates während des Einsatzes", e: "Beginn und Ende des Atemschutzeinsatzes bei der verantwortlichen Führungskraft melden", f: "Veranlassung der Wartung des Atemschutzgerätes", g: "Meldung festgestellter Mängel"}, a: ["a", "b", "c", "d", "e", "f", "g"] },
        { id: 87, q: "87 Was ist bei der Suche nach vermissten Personen in verrauchten Räumen zu beachten?", o: {a: "Sämtliche Fenster öffnen, um die Sichtbehinderung zu verringern", b: "Systematische Suche in eine Richtung (links oder rechts)", c: "In größeren Räumen eine fächerförmige Suche durchführen", d: "Fenster geschlossen halten, um eine Brandausbreitung zu verhindern", e: "Angriffsleitung vor dem Betreten des Raumes ablegen, um das Vorgehen und somit die Suche zu erleichtern"}, a: ["a", "b", "c"] },
        { id: 88, q: "88 Welche Aussage ist richtig?", o: {a: "Bei jedem Atemschutzeinsatz mit Isoliergeräten und bei jeder Übung mit Isoliergeräten muss grundsätzlich eine Atemschutzüberwachung durchgeführt werden.", b: "Bei Übungen mit Isoliergeräten kann auf eine Atemschutzüberwachung verzichtet werden."}, a: ["a"] },
        { id: 89, q: "89 Wer ist Verantwortlich für die Atemschutzüberwachung?", o: {a: "Verantwortliche Führungskraft im Einsatz", b: "Gruppenführer", c: "Staffelführer", d: "Truppführer"}, a: ["a", "b", "c", "d"] },
        { id: 90, q: "90 Im Bereich der Absturzsicherung spricht man von „Halten“ und „Auffangen“. Wo liegt der Unterschied?", o: {a: "Es gibt kein Unterschied", b: "Der Unterschied liegt in den verwendeten Seilen (Halten - Feuerwehrhalteleine; Auffangen - Kernmanteldy- namikseil)", c: "Halten ist sichern an einer straff geführten Leine. Die Leine kommt immer von oberhalb der zu sichernden Person. Ein freier Fall ist auszuschließen", d: "Auffangen ist sichern in Bereichen, in denen ein freier Fall nicht ausgeschlossen werden kann"}, a: ["b", "c", "d"] }
    ];

    let currentQuestions = [];
    let wrongQuestions = [];
    let currentIdx = 0;
    let score = 0;

    function shuffle(array) {
        for (let i = array.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [array[i], array[j]] = [array[j], array[i]];
        }
    }

    function startQuiz(questionsToUse) {
        currentQuestions = [...questionsToUse];
        shuffle(currentQuestions);
        currentIdx = 0;
        score = 0;
        wrongQuestions = [];
        displayQuestion();
    }

    function displayQuestion() {
        const item = currentQuestions[currentIdx];
        document.getElementById("progress").innerText = `Frage ${currentIdx + 1} von ${currentQuestions.length}`;
        document.getElementById("question-display").innerText = item.q;
        const optionsDiv = document.getElementById("options-display");
        optionsDiv.innerHTML = "";
        
        for (const [key, value] of Object.entries(item.o)) {
            const label = document.createElement("label");
            label.className = "option";
            label.innerHTML = `<input type="checkbox" value="${key}"> ${key}) ${value}`;
            label.onclick = function(e) {
                if(e.target.tagName !== "INPUT") {
                    const cb = this.querySelector("input");
                    cb.checked = !cb.checked;
                }
                this.classList.toggle("selected", this.querySelector("input").checked);
            };
            optionsDiv.appendChild(label);
        }
        
        document.getElementById("feedback").style.display = "none";
        document.getElementById("next-btn").style.display = "none";
        document.getElementById("override-btn").style.display = "none";
        document.getElementById("check-btn").style.display = "block";
    }

    function checkAnswer() {
        const item = currentQuestions[currentIdx];
        const selected = Array.from(document.querySelectorAll("#options-display input:checked")).map(i => i.value);
        const feedback = document.getElementById("feedback");
        
        const isCorrect = JSON.stringify(selected.sort()) === JSON.stringify(item.a.sort());
        
        feedback.style.display = "block";
        if (isCorrect) {
            feedback.className = "correct";
            feedback.innerText = "RICHTIG!";
            score++;
            document.getElementById("override-btn").style.display = "none";
        } else {
            feedback.className = "wrong";
            feedback.innerText = "FALSCH! Richtige Lösung: " + item.a.join(", ").toUpperCase();
            wrongQuestions.push(item);
            document.getElementById("override-btn").style.display = "block";
        }
        
        document.getElementById("check-btn").style.display = "none";
        document.getElementById("next-btn").style.display = "block";
    }

    function overrideCorrect() {
        const item = currentQuestions[currentIdx];
        wrongQuestions = wrongQuestions.filter(q => q.id !== item.id);
        score++;
        const feedback = document.getElementById("feedback");
        feedback.className = "correct";
        feedback.innerText = "Als RICHTIG gewertet!";
        document.getElementById("override-btn").style.display = "none";
    }

    function nextQuestion() {
        currentIdx++;
        if (currentIdx < currentQuestions.length) {
            displayQuestion();
        } else {
            showResults();
        }
    }

    function showResults() {
        const percent = Math.round((score / currentQuestions.length) * 100);
        let resultHTML = `<div class="stats"><h2>Ergebnis</h2>`;
        resultHTML += `<div class="percent-box">${percent}%</div>`;
        resultHTML += `<p>Du bist zu ${percent}% vorbereitet.</p>`;
        resultHTML += `<p>Korrekt: ${score} von ${currentQuestions.length}</p>`;
        
        if (wrongQuestions.length > 0) {
            resultHTML += `<button onclick="retryWrong()">Falsche Fragen wiederholen (${wrongQuestions.length})</button>`;
        }
        resultHTML += `<button style="background:#666;" onclick="location.reload()">Alles neu starten</button></div>`;
        
        document.getElementById("quiz-box").innerHTML = resultHTML;
        document.getElementById("progress").innerText = "Training beendet";
    }

    function retryWrong() {
        document.getElementById("quiz-box").innerHTML = `
            <span class="question-text" id="question-display"></span>
            <div id="options-display"></div>
            <button id="check-btn" onclick="checkAnswer()">Antwort prüfen</button>
            <div id="feedback"></div>
            <button id="override-btn" onclick="overrideCorrect()">Trotzdem als RICHTIG werten</button>
            <button id="next-btn" onclick="nextQuestion()">Nächste Frage</button>
        `;
        startQuiz(wrongQuestions);
    }

    startQuiz(allQuestions);
</script>

</body>
</html>
