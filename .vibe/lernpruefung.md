# Lernprüfung: Lernbarkeit der ganzen App (2026-12-23, `work` e7c090e)

Prüfer: neuer Agent (`fable`), hat an der App nicht mitgebaut. Nur geprüft, keine App-Datei geändert, nichts committet.
Auftrag: `konzepte/epic/lernpruefung.md` (Branch `vorgaben`), Issue 419, `regeln.md` mit Nachträgen 1–3.
Keine Anfrage an die GESTIS-Schnittstelle, kein Token benutzt.

**So geprüft:** `npm run dev`, Playwright mit 360 px. Alle 19 Seiten auf Deutsch gelesen, alle 9 Versuchsbilder Schritt für
Schritt durchgeklickt, alle 4 „Rate zuerst“ beantwortet, das Stoß-Modell bei allen drei Stufen gemessen (mit und ohne
Bewegung). Alle 46 Übungen der 9 Übungsseiten gelöst, jede zuerst mit ein bis drei typischen falschen Antworten, dann
richtig (zusammen rund 120 Versuche), Rückmeldungen mitgeschrieben. Ein Lauf der Selbsteinschätzung der App (20
Aufgaben). Englisch: alle Seiten gelesen, keine Übung gelöst. Die Quelldateien erst danach gelesen. Pfade relativ zu `src/`.

## Urteil je Kapitel

| Kapitel | Urteil |
|---|---|
| Vorwissen (4 Wiederholungen) | Lernbar, knapp, je ein „Kannst du das?“. Für ein Kapitel vier einzelne Wiederholungen statt einer Sammelseite (alt, bewusst behalten). `formeln` benutzt „Element“ und „Atom“, bevor sie erklärt sind. |
| 1 Neue Stoffe entstehen | **Gut lernbar, mit Mängeln.** Versuch, Vorhersage, Tafel und Steckbrief tragen. Rückmeldungen nennen den Denkfehler. Mängel: zwei Übungen ohne Chemie lösbar, eine Reihenfolge-Aufgabe wertet eine vertretbare Lösung falsch, die Wortgleichung wird nie selbst gebaut, die Seite `zustandsaenderung` wird zum Ende leichter. Guter Schluss auf `massenerhaltung` (zwei Schritte). Die alte Seite `reaktionsgleichungen` fällt ab: kein Versuch, die erste Rechenaufgabe steht gelöst auf der Seite. |
| 2 Verbinden, zerlegen, verbrennen | **Lernbar, aber zu leicht.** `synthese-analyse` ist sauber gestuft. Auf `verbrennung` stehen drei Lösungen wörtlich auf der Seite; das Kapitel endet mit einer mittleren Aufgabe in einem Schritt, eine schwierige fehlt. |
| 3 Umkehren und beschleunigen | **Lernbar, Schluss zu schwach.** Versuch und Modell sind stark, das Modell lässt sich wirklich messen. Aber: Doppelpfeil, Hin- und Rückreaktion werden erklärt und nie geübt; eine Reihenfolge-Aufgabe ist mehrdeutig; die letzte Aufgabe der App fragt das Einstiegsbeispiel derselben Seite noch einmal ab. Englisch hat dort einen groben Fehler. |

Über alle Kapitel: Bei 10 von 11 `single-choice` steht die richtige Antwort an erster Stelle, alle 7 `true-false` sind
„Stimmt nicht“. Wer das merkt, löst 17 Aufgaben ohne zu lesen (Fund 1).

## Tabelle 1: Lernziel, erklärt, geübt

Lernziele wörtlich aus der Lernlandkarte (`chemie.json`, heute gelesen).

| Lernziel (iCan) | Wo erklärt | Wo geübt | Lücke |
|---|---|---|---|
| an Beobachtungen erkennen, dass eine chemische Reaktion abgelaufen ist | `reaktionen/reaktionen`: Versuch Kupfer + Schwefel, Regel (Hinweis gegen Beweis), Tafel | 6 Übungen dort | **Verlangt, nie erklärt:** Lösen (Salz in Wasser, Tinte). Kommt als Ablenker in `beobachtung-hinweis`, `ohne-reaktion`, später in `welche-analyse` und `umkehren-oder-zustand` vor; keine Seite sagt vorher, dass beim Lösen der Stoff bleibt. **Erklärt, nicht geübt:** die Tafel selbst lesen und daraus die Wortgleichung sagen (nur `silberloeffel-tafel` liest Tafeln). |
| eine chemische Reaktion von einer Zustandsänderung unterscheiden | `reaktionen/zustandsaenderung`: zwei Versuche, Regel, Kerze tut beides | 4 Übungen dort; dazu `tafel-art` (Eis), `umkehren-oder-zustand` | **Erklärt, nicht geübt:** „Lässt sich umkehren reicht als Prüfung nicht“ (erst in Kap. 3), Nachweis mit Kalkwasser. **Verlangt, nicht auf der Seite erklärt:** Sublimieren (Trockeneis) und Kondensieren stehen nur in der Wiederholung `aggregatzustaende`. |
| eine Reaktion als Wortgleichung aufschreiben | `reaktionen/wortgleichung`: Regel, Tafel → Gleichung; vorher schon auf `reaktionen` benutzt | 4 Übungen dort | **Das Ziel selbst wird nicht geübt:** Niemand baut eine Gleichung. Man wählt eine fertige (`gleichung-wahl`), wählt die linke Seite (`linke-seite`), liest eine (`pfeil-richtung`) und ordnet vier Arbeitsschritte (`gleichung-bauen`). Es fehlen: rechte Seite, eine Zerlegung selbst notieren, vom Satz oder von der Tafel zur ganzen Gleichung. |
| mit einem Versuch zeigen und erklären, dass die Gesamtmasse gleich bleibt | `reaktionen/massenerhaltung`: zwei Versuche mit Waage, Regel, Brausetablette | 6 Übungen dort; dazu `silberoxid-sauerstoff`, `sauerstoff-aufgenommen` | Keine. **Erklärt, nicht geübt** und über der Stufe: der Satz zum Luftballon (Auftrieb). |
| eine einfache Reaktionsgleichung aufstellen (alte Seite, geht an #421) | `reaktionen/reaktionsgleichungen` | 5 Übungen dort | Nur ein Koeffizient je Aufgabe, nie eine ganze Gleichung. „Indizes“ ohne Erklärung auf der Seite. |
| Synthese und Analyse unterscheiden | `verbinden-zerlegen/synthese-analyse`: Versuch Silberoxid, Regel, zwei Tafeln | 5 Übungen dort | Synthese ist nur einmal die gesuchte Antwort (`tafel-art`, 1 von 3 Zeilen). Sonst keine. |
| eine Verbrennung als Reaktion mit Sauerstoff beschreiben und sagen, was zum Brennen nötig ist | `verbinden-zerlegen/verbrennung`: Kerzen, Dreieck, Löschen, Stahlwolle, Fettbrand | 6 Übungen dort | „Beschreiben“: Keine Übung lässt die Verbrennung als Wortgleichung oder Tafel fassen (was entsteht, woher kommt der Sauerstoff). **Erklärt, kaum geübt:** Zündenergie gegen Zündtemperatur (eine Aufgabe, lösbar durch Ausschluss). |
| an einem Beispiel zeigen, dass eine Reaktion umkehrbar sein kann | `umkehren-beschleunigen/umkehrbarkeit`: Versuch Kupfersulfat, Regel, zwei Tafeln mit ⇌ | 5 Übungen dort | **Erklärt, nie geübt:** Doppelpfeil ⇌ lesen oder setzen, die Wörter Hinreaktion und Rückreaktion, „nicht jede Reaktion lässt sich umkehren“ (Holz). |
| erklären, wie die Temperatur die Geschwindigkeit beeinflusst | `umkehren-beschleunigen/reaktionsgeschwindigkeit`: Versuch Brausetablette, Kasten Teilchen, Modell | 5 Übungen dort | Keine Lücke im Ziel. **Erklärt, nicht geübt:** die Grenze des Modells („zeigt nur das Öfter“). Kein neuer Fall am Ende. |
| Vorwissen (5 Wiederholungen) | je Seite | je ein „Kannst du das?“ | passt für Wiederholungen |

Prüft die Übung das Lernziel? Nur Ablesen, Raten oder Merken sind: `ohne-reaktion`, `pruefen-reihenfolge`,
`loeschen-seite` (2 von 3 Zeilen), `koeffizient-wasser`, `zeit-lauwarm`, `richtung-bedingung`, `teilchen-warm`
(Funde 3 bis 6, 12, 13). Lösung auf derselben Seite: `koeffizient-wasser`, `loeschen-seite`, `kerze-glas` (Option 3),
`zuendung-ohne-funke`, `teilchen-warm`, `knicklicht-kalt`, `gas-entweicht` und `sauerstoff-aufgenommen` (gleiches
Muster wie das Beispiel, andere Zahlen; das ist in Ordnung).

Rückmeldungen: durchweg gut. Jede falsche Option und jeder typische Rechenfehler bekommt einen eigenen Satz, der den
Gedanken nennt und eine Frage oder einen Weg gibt („Du hast addiert. Das Magnesiumoxid ist schon die Summe …“). Das
Ergebnis steht erst nach der richtigen Antwort oder nach „Lösung“. Schwächen: Fund 11 (fehlende Wahl bei
`multiple-choice`), Fund 14 (alte Koeffizienten-Aufgaben verraten das Ergebnis fast).

## Tabelle 2: Schwierigkeit in der Reihenfolge

Stufen: trivial | leicht | mittel | schwer.

**Kapitel 1 · `reaktionen/reaktionen`**

| # | Übung | Stufe | Begründung |
|---|---|---|---|
| 1 | `beobachtung-hinweis` (mc) | leicht | Vier Hinweise aus der Regel wiedererkennen; der Ablenker Lösen ist nicht erklärt. |
| 2 | `gas-beweis` (tf) | leicht | Hinweis gegen Beweis an einem Alltagsfall; ein Gedanke. |
| 3 | `ohne-reaktion` (matching) | **trivial** | Mit Wortpaaren lösbar: Tinte–Farbstoff, Glühlampe–ausgeschaltet, Tee–abgekühlt, kochen–Dampf. |
| 4 | `silberloeffel-tafel` (sc) | mittel | Zwei Tafeln lesen, Steckbrief anwenden, Gegenstand von Stoff trennen. |
| 5 | `zucker-zeichen` (sc) | mittel | Den sichersten Beleg unter vier wahren Beobachtungen wählen. |
| 6 | `pruefen-reihenfolge` (ordering) | **trivial** | „vorher – erhitzen – nachher – vergleichen“ ergibt sich aus den Wörtern, ohne die Seite. Steht am Ende. |

**`reaktionen/zustandsaenderung`**

| # | Übung | Stufe | Begründung |
|---|---|---|---|
| 1 | `vorgang-neuer-stoff` (mc) | mittel | Vier neue Fälle, darunter Rost und Trockeneis; die Kerze steht im Beispiel. |
| 2 | `wachs-beweis` (sc) | leicht | Der Versuch der Seite hat genau das gezeigt. |
| 3 | `zucker-braun` (tf) | leicht | Schon auf der Seite davor beantwortet (`zucker-zeichen` und seine Rückmeldung). |
| 4 | `steckbrief-pruefen` (matching) | leicht | Prüft vor allem die Namen der Übergänge (Vorwissen); 4 von 5 Optionen sagen „Stoff bleibt“. |

Die Seite fällt von mittel auf leicht. Kein schwieriger Schluss.

**`reaktionen/wortgleichung`**

| # | Übung | Stufe | Begründung |
|---|---|---|---|
| 1 | `gleichung-wahl` (sc) | leicht | Gleicher Bau wie das Beispiel (Stoff + Sauerstoff → Oxid); eine Option ist unsinnig. |
| 2 | `linke-seite` (mc) | mittel | Aus einem Satz Ausgangsstoffe, Produkte und Nicht-Stoffe trennen. |
| 3 | `pfeil-richtung` (tf) | leicht | Stoffe links und rechts zählen. |
| 4 | `gleichung-bauen` (ordering) | leicht, aber **mehrdeutig** | Siehe Fund 2: „Alle Stoffe prüfen“ am Ende wird falsch gewertet. |

Kein schwieriger Schluss, das Ziel „aufschreiben“ wird nicht erreicht.

**`reaktionen/massenerhaltung`**

| # | Übung | Stufe | Begründung |
|---|---|---|---|
| 1 | `waage-geschlossen` (sc) | leicht | Regel wiedererkennen; die Ablenker sind echte Fehlvorstellungen. |
| 2 | `kerze-waage` (sc) | mittel | Gegenfall zur Stahlwolle erklären. |
| 3 | `masse-aus-nichts` (tf) | leicht | Steht fast wörtlich im Abschnitt „Warum“. |
| 4 | `magnesium-sauerstoff` (number) | mittel | Umkehrfrage, ein Rechenschritt, typische Fehler erkannt. |
| 5 | `gas-entweicht` (number) | leicht | Wie das Beispiel, andere Zahlen. |
| 6 | `waage-beide-gase` (number) | schwer (für die Stufe) | Zwei Schritte, zwei Richtungen, neuer Fall. Guter Schluss. |

**`reaktionen/reaktionsgleichungen`** (alt, geht an #421)

| # | Übung | Stufe | Begründung |
|---|---|---|---|
| 1 | `gleichung-schritte` (ordering) | leicht | Die drei Schritte des Beispiels. |
| 2 | `koeffizient-wasser` (number) | **trivial** | Die fertige Gleichung steht in Regel und Beispiel derselben Seite. |
| 3 | `koeffizient-magnesium` (number) | leicht | Eine Atomsorte zählen. |
| 4 | `koeffizient-ammoniak` (number) | mittel | Koeffizient mal Index. |
| 5 | `koeffizient-methan` (number) | mittel bis schwer | Sauerstoff in zwei Produkten zusammenzählen. |

Vier gleiche Aufgaben hintereinander; Sprung von der Stoffebene (Waage) zur Formelebene ohne Versuch.

**Kapitel 2 · `verbinden-zerlegen/synthese-analyse`**

| # | Übung | Stufe | Begründung |
|---|---|---|---|
| 1 | `tafel-art` (matching) | leicht | Stoffe links und rechts zählen; „Eis → Wasser“ verlangt den ersten Prüfschritt. Guter Anfang. |
| 2 | `welche-analyse` (mc) | mittel | Vorgänge ohne Stoffnamen, Eindampfen als Falle. |
| 3 | `element-oder-verbindung` (sc) | mittel | Rückschluss vom Versuch auf die Stoffart. |
| 4 | `wasser-gase-darin` (tf) | mittel | Greift die Fehlvorstellung „Gase waren im Wasser“ an. |
| 5 | `silberoxid-sauerstoff` (number) | leicht bis mittel | Differenz; prüft Massenerhaltung, nicht Synthese und Analyse. Viertes Mal dasselbe Rechenmuster in der App. |

**`verbinden-zerlegen/verbrennung`**

| # | Übung | Stufe | Begründung |
|---|---|---|---|
| 1 | `glut-verbrennung` (tf) | leicht | Definition anwenden. |
| 2 | `loeschen-seite` (matching) | **trivial bis leicht** | Zwei der drei Zeilen stehen wörtlich in der Regel (Wasser auf Holz kühlt, Gashahn nimmt Brennstoff). |
| 3 | `sauerstoff-aufgenommen` (number) | leicht | Wie das Beispiel der Seite (120,0 → 120,4), andere Zahlen. |
| 4 | `zuendung-ohne-funke` (sc) | leicht | Die Frage schließt Option 2 selbst aus, Option 3 glaubt niemand; der Kasten Fettbrand sagt die Antwort. |
| 5 | `kerze-glas` (mc) | leicht | Fragt den Einstieg der Seite ab; Option 3 steht im Kasten Fettbrand. |
| 6 | `schneise` (sc) | mittel | Neuer Fall, aber ein Schritt; die richtige Option ist die erste und die längste. |

**Kapitel ohne schwierigen Schluss.**

**Kapitel 3 · `umkehren-beschleunigen/umkehrbarkeit`**

| # | Übung | Stufe | Begründung |
|---|---|---|---|
| 1 | `richtung-bedingung` (matching) | leicht | Alle vier Paare stehen im Beispiel; Merken. |
| 2 | `wasser-weg` (tf) | leicht | Schritt 2 des Versuchs zeigt die Tropfen. |
| 3 | `umkehren-oder-zustand` (mc) | mittel | Trennt Umkehren von Zustandsänderung und Lösen. Beste Aufgabe der Seite. |
| 4 | `nachweis-reihenfolge` (ordering) | leicht, aber **mehrdeutig** | Siehe Fund 2. |
| 5 | `dose-blau` (sc) | mittel | Neuer Fall (feuchte Luft), ein Schritt. |

**`umkehren-beschleunigen/reaktionsgeschwindigkeit`**

| # | Übung | Stufe | Begründung |
|---|---|---|---|
| 1 | `teilchen-warm` (mc) | leicht | Der Kasten „Kurz wiederholt“ beantwortet alle vier Optionen wörtlich. |
| 2 | `zeit-lauwarm` (number) | **trivial** | Reines Ablesen (immer 7,3 s). Man muss das Modell aber bedienen. |
| 3 | `stoesse-je-sekunde` (number) | mittel | Zwei Messungen, eine Division; die Frage ist schwer zu lesen (Fund 9). |
| 4 | `kette-temperatur` (ordering) | mittel | Fünf Glieder begründen; die Kette steht in dieser Reihenfolge im Text darüber. |
| 5 | `knicklicht-kalt` (sc) | leicht bis mittel | Das Knicklicht ist der Einstieg derselben Seite; kein neuer Fall. |

**Kapitel und App ohne schwierigen Schluss.** Über der Zielstufe ist keine Übung. Über der Stufe im Text: der Satz zum
Luftballon (`massenerhaltung`).

## Funde: muss vor dem Merge

**1 · Alle Übungsseiten: Die richtige Antwort steht fast immer an derselben Stelle.**
Beleg: Auf der Seite mischt die App die Optionen nicht (zweimal geladen, gleiche Reihenfolge; nur die Selbsteinschätzung
mischt). In den YAML steht bei 10 von 11 `single-choice` die richtige Option an Stelle 1: `zucker-zeichen`,
`wachs-beweis`, `gleichung-wahl`, `waage-geschlossen`, `kerze-waage`, `element-oder-verbindung`, `zuendung-ohne-funke`,
`schneise`, `dose-blau`, `knicklicht-kalt` (Ausnahme: `silberloeffel-tafel`). Alle 7 `true-false` haben `answer: false`:
`gas-beweis`, `zucker-braun`, `pfeil-richtung`, `masse-aus-nichts`, `wasser-gase-darin`, `glut-verbrennung`, `wasser-weg`.
Bei `multiple-choice` ist die erste Option in 6 von 7 Fällen richtig. Regeln §4: „Die richtige Option steht an
wechselnden Stellen.“
Vorschlag: Optionen in den YAML umstellen, sodass die richtige Stelle gleichmäßig wechselt. Drei oder vier
`true-false` in wahre Aussagen umformulieren (z. B. `glut-verbrennung`: „Auch Glut ohne Flamme ist eine Verbrennung.“
Achtung: neuer Inhalt braucht laut `app-content` eine neue id und den Eintrag in `selfAssessment`).

**2 · `reaktionen/wortgleichung.yaml:214` `gleichung-bauen` und `umkehren-beschleunigen/umkehrbarkeit.yaml:263`
`nachweis-reihenfolge`: Eine vertretbare Reihenfolge wird falsch gewertet.**
Beleg a: Die Aufgabe sagt „von links nach rechts“. Meine Antwort „Links: Stoffe mit + → Pfeil setzen → Rechts: Produkte
→ Alle Stoffe prüfen“ (am Ende nachprüfen, ob alle Stoffe drinstehen) ergab „0 von 4 am richtigen Platz“. Verlangt
ist „Alle Stoffe prüfen“ zuerst. „Prüfen“ heißt für ein Kind nachsehen, also am Schluss.
Beleg b: „Farbe notieren → Stoff erhitzen → Farbe prüfen → Wasser zugeben“ wird falsch gewertet. Im Versuch prüft man
die Farbe zweimal (weiß nach dem Erhitzen, blau nach dem Wasser); mit nur einem „Farbe prüfen“ sind zwei Plätze
richtig. `success.md`: Reihenfolge nur, wo sie feststeht.
Vorschlag a: „Alle Stoffe prüfen“ ersetzen durch „Stoffe vorher und nachher feststellen“, oder die Aufgabe durch eine
ersetzen, die die Gleichung wirklich baut (Fund 7). Vorschlag b: fünf eindeutige Glieder: „Blau notieren“, „Erhitzen“,
„Weiß sehen“, „Wasser zugeben“, „Wieder blau“. Englisch mitziehen.

**3 · `reaktionen/reaktionen.yaml:310` `ohne-reaktion` und `:490` `pruefen-reihenfolge`: ohne die Seite lösbar.**
Beleg: `ohne-reaktion` löst man mit Wortpaaren (Tinte → „Farbstoff nur verteilt“, Glühlampe → „Ausgeschaltet wie
vorher“); keine Zeile verlangt den Steckbrief. `pruefen-reihenfolge` ergibt sich aus „vorher“, „nachher“, „beides“.
Regeln §4: „Keine trivialen Aufgaben. Kann man sie ohne die Seite lösen, wird sie umgebaut.“ Dazu steht die triviale
Reihenfolge am Ende der Seite, nach zwei mittleren.
Vorschlag: `ohne-reaktion` umbauen zu „Hinweis oder Beweis?“ mit gleichartigen Optionen („nur Hinweis: Stoff ist
nachher derselbe“ / „Beweis: neuer Steckbrief“) und Fällen, die man prüfen muss (Draht glüht und ist kalt wieder wie
vorher; Kupferblech ist nach dem Glühen schwarz und brüchig; Sprudel; Brausetablette mit Gasnachweis).
`pruefen-reihenfolge` streichen oder an Platz 2 rücken und durch einen Schluss mit zwei Schritten ersetzen, z. B. eine
dritte Tafel, in der sich nur der Zustand ändert, und die Frage, welche Zeile der Tafel den Beweis liefert.

**4 · `reaktionen/reaktionsgleichungen.yaml:131` `koeffizient-wasser`: Die Lösung steht auf der Seite.**
Beleg: Regel und Beispiel zeigen `2 H₂ + O₂ → 2 H₂O`; die Aufgabe fragt `x H₂ + O₂ → 2H₂O`.
Vorschlag: andere Gleichung, z. B. `2Cu + O₂ → x CuO` oder `x Na + Cl₂ → 2NaCl` (an der Quelle prüfen), neue id. Die
Seite ist alt und geht an #421, muss laut Regeln §1 aber dieselben Regeln erfüllen. Wenn das hier nicht behoben wird:
mit Grund in den PR.

**5 · `verbinden-zerlegen/verbrennung.yaml:191` `loeschen-seite`, `:233` `zuendung-ohne-funke`, `:268` `kerze-glas`:
Lösungen stehen wörtlich auf der Seite, und dem Kapitel fehlt der schwierige Schluss.**
Beleg: Zeile 82 der Seite: „Wasser auf brennendes Holz kühlt, und ein zugedrehter Gashahn nimmt den Brennstoff“; die
Aufgabe fragt „Den Gashahn zudrehen“ und „Brennendes Holz mit Wasser übergießen“. `zuendung-ohne-funke`: Die Frage sagt
„obwohl keine Flamme und kein Funke in der Nähe sind“, Option 2 lautet „Ein Funke hat Zündenergie geliefert“; der Kasten
Fettbrand sagt „Sehr heißes Fett kann sich selbst entzünden“. `kerze-glas`: Option 3 steht im selben Kasten („Deckel
auf die Pfanne, das nimmt den Sauerstoff“). Das Kapitel endet mit `schneise` (mittel, ein Schritt). Nachtrag 3: Jedes
Kapitel endet mit schwierigeren Übungen.
Vorschlag: In `loeschen-seite` neue Fälle (Löschdecke über brennende Kleidung, Holzstapel auseinanderziehen,
Kerze ausblasen, CO₂-Löscher). In `zuendung-ohne-funke` zwei Fälle vergleichen lassen (Streichholz an Papier gegen
heißes Öl) und einen Ablenker nehmen, den man glauben kann („Das Öl ist verdampft, und der Dampf wurde heller“). Als
Schluss eine Aufgabe mit zwei Schritten, z. B.: „Stahlwolle 50,0 g, nachher 50,6 g, unter einem übergestülpten Glas
hört sie früh auf zu glühen und wiegt nur 50,2 g. Was fehlte, und wie viel Sauerstoff kam noch dazu?“ oder Fettbrand:
welche Seite nimmt der Deckel, und warum schadet Wasser, obwohl es kühlt.

**6 · `umkehren-beschleunigen/reaktionsgeschwindigkeit.yaml:183` `zeit-lauwarm`, `:142` `teilchen-warm`, `:253`
`knicklicht-kalt`: Ablesen, Merken, und kein schwieriger Schluss für Kapitel 3 und die App.**
Beleg: `zeit-lauwarm` ist immer 7,3 s und reines Ablesen. `teilchen-warm`: Der Kasten in Zeile 72 sagt „zwischen ihnen
ist nichts, auch keine Luft … Größer werden sie dabei nicht“, genau die zwei falschen Optionen. `knicklicht-kalt` fragt
den ersten Satz der Seite ab („Ein Knicklicht leuchtet in warmem Wasser heller als in Eiswasser“), die richtige Option
steht vorn.
Vorschlag: `zeit-lauwarm` zu einer Vorhersage machen: erst kalt und warm messen, dann „Schätze lauwarm, miss nach“
oder gleich „Wie viel Mal so schnell ist warm als kalt fertig?“. Schluss mit neuem Fall und Begründung in zwei
Schritten, z. B. „Brausetablette: 90 s bei 10 °C, 30 s bei 40 °C. Jemand sagt: ‚Im warmen Wasser sind mehr Teilchen.‘
Was stimmt daran nicht, und was erklärt den Unterschied?“ oder eine Frage zur Grenze des Modells (es braucht bei jeder
Stufe 63 Stöße; was zeigt es deshalb nicht?). Das Knicklicht als Schlussaufgabe gegen einen Fall tauschen, der nicht
auf der Seite steht.

**7 · `reaktionen/wortgleichung.yaml`: Das Lernziel „aufschreiben“ wird nicht geübt.**
Beleg: Tabelle 1. Vier Übungen, keine baut eine Gleichung, keine fragt die rechte Seite oder eine Zerlegung als
eigene Leistung. Issue 419: „die Reaktion als Wortgleichung aufschreiben“.
Vorschlag: eine `matching`-Aufgabe zu einem neuen Versuch, je Eintrag „links vom Pfeil / rechts vom Pfeil / gehört
nicht hinein“ (z. B. Wasserstoff verbrennt: Wasserstoff, Sauerstoff, Wasser, Flamme, Reagenzglas), und als Schluss
eine Zerlegung aus einer Tafel (Quecksilberoxid oder Silberoxid): „Welche Wortgleichung steht unter dieser Tafel?“ mit
Ablenkern aus echten Fehlern (Brenner als Stoff, Pfeil verkehrt, Produkt fehlt). In `selfAssessment` aufnehmen.

**8 · `umkehren-beschleunigen/reaktionsgeschwindigkeit.yaml:244–248`, Englisch: `kette-temperatur`.**
Beleg: „Stuff warms“, „Faster balls“, „More hard hits“, „More new balls“. Überall sonst heißt es „particles“ und
„substance“; „balls“ setzt Modell und Teilchen gleich.
Vorschlag: „Substance warms“, „Particles faster“, „More hard collisions“, „More new particles“, „Done sooner“
(an 360 px prüfen).

## Funde: kann später

**9 · Sprache, Deutsch.**
- `reaktionsgeschwindigkeit.yaml:215`: „Wie oft so viele Zusammenstöße je Sekunde gibt es warm wie kalt?“ ist kaum
  lesbar. Besser: „Wie viel Mal so viele Zusammenstöße je Sekunde gibt es bei ‚warm‘ wie bei ‚kalt‘?“
- Dieselbe Seite, Beispiel: „Das Modell zeigt nur das öfter:“ → „Das Modell zeigt nur, dass die Stöße öfter
  passieren.“ Der Absatz hat acht Sätze Anleitung in einem Block; teilen.
- `massenerhaltung.yaml:225`: Der Satz zum Luftballon („verdrängt mehr Luft, und die Waage zeigt etwas weniger“)
  setzt Auftrieb voraus. Hier fragt man „Wieso?“. Streichen oder einen Satz Erklärung.
- `zustandsaenderung.yaml:156`: „Kalkwasser“ ohne Erklärung. Ein Halbsatz („eine klare Flüssigkeit, mit der man
  Kohlenstoffdioxid nachweist“).
- `massenerhaltung`: „Kolben“ und „Lösung“ ohne Erklärung; `reaktionsgleichungen.yaml`: „Indizes“ steht nur in der
  Wiederholung `formeln`; „Atommodell von Dalton“ ist nur ein Name. Regeln §2: Fachwörter auf jeder Seite kurz erklären.
- `reaktionen.yaml`, Beispiel: „Wortgleichung“ steht dort, bevor die Seite `wortgleichung` sie erklärt. Die Zeichen
  sind erklärt, das Wort nicht.
- `vorwissen/formeln.yaml`: „Element“ und „Elementsymbol“ vor der Wiederholung `vorwissen-elemente` (Kapitel 2).
- Glossar (23 Einträge): Es fehlen Steckbrief, Aggregatzustand, Reinstoff, Hinreaktion, Rückreaktion, Index, Atom.

**10 · Sprache, Englisch** (sonst vollständig und richtig, „you“ durchgehend).
- `zustandsaenderung.yaml:372`: „Freezing“, die Regel der Seite sagt „solidifying“. Ein Wort wählen.
- `wortgleichung.yaml:223/225`: „Check all items“ (deutsch: Stoffe) → „Check all substances“; „Left side, with +“ →
  „Left: substances with +“.
- `massenerhaltung.yaml:272`: Tafelzeile „Scale“, im Text „balance“.
- `wortgleichung`, Regel: Der Zusatz „bei einem Ausgangsstoff: reagiert zu“ fehlt (englisch „reacts to form“).
- `massenerhaltung`: „Nothing is heated here: A teacher …“ (Großbuchstabe nach Doppelpunkt, einmalig).
- Marke „Particle ·“ über Tabelle und Bild, im Modell „Particles“.

**11 · Rückmeldung bei `multiple-choice`, wenn nur eine richtige Option fehlt.**
Beleg: `linke-seite` mit nur „Methan“, `welche-analyse` mit nur „Elektrischer Strom“: „Prüfe jede Antwort noch
einmal. Vielleicht ist eine Wahl falsch, vielleicht fehlt eine.“ Kein Gedanke, kein Weg. Das ist Verhalten der
Vorlage. Vorschlag: je Aufgabe ein `hint` („Auch Stoffe, die du nicht siehst, zählen“), sonst als Fund an die Vorlage.

**12 · `reaktionen/zustandsaenderung.yaml`: Reihenfolge und Schluss.**
Die Seite fällt von mittel auf leicht (Tabelle 2). `steckbrief-pruefen` (`:353`) prüft Namen der Übergänge.
Vorschlag: `wachs-beweis` nach vorn, `vorgang-neuer-stoff` dahinter; als Schluss ein Vorgang mit beiden Teilen
(Kerze im Glas, Ei in der Pfanne: was ist Zustandsänderung, was Reaktion, woran sieht man es?). `zucker-braun`
wiederholt `zucker-zeichen` der Seite davor; anderen Stoff nehmen (neue id).

**13 · `umkehren-beschleunigen/umkehrbarkeit.yaml`: Doppelpfeil, Hin- und Rückreaktion, „nicht jede Reaktion“.**
Erklärt, nie geübt. `richtung-bedingung` (`:182`) fragt nur ab, was im Beispiel steht. Vorschlag: eine Aufgabe „Welche
Wortgleichung bekommt einen Doppelpfeil?“ (Kupfersulfat, Wasser, verbranntes Holz, gekochtes Ei) und in
`richtung-bedingung` die Wörter Hinreaktion und Rückreaktion benutzen.

**14 · `reaktionen/reaktionsgleichungen.yaml`, `mistakes`:** „Dann stünden links nur 2 Wasserstoffatome, rechts aber 4
(2 · 2).“ Das verrät das Ergebnis fast (Regeln §4: nie das Ergebnis, auch nicht verdeckt). Besser: „Zähle die
Wasserstoffatome rechts. Reichen sie links?“ Gilt für alle vier Koeffizienten-Aufgaben. Die Seite hat außerdem keinen
Versuch, keine Vorhersage, keine Fehlvorstellung als Ablenker und vier gleiche Aufgaben; das erledigt sich mit dem
Umzug nach #421.

**15 · Lösen wird verlangt und nie erklärt** (Tabelle 1). `exercise-patterns`: eine Falle nur, wo die Seite die Idee
vorher gelehrt hat. Vorschlag: ein Satz in der Regel von `reaktionen.yaml` („Auch beim Lösen bleibt der Stoff: Salz
ist im Wasser verteilt und kommt beim Eindampfen zurück“). Ebenso ein Satz zu Sublimieren auf `zustandsaenderung`.

**16 · Vorhersage fehlt auf vier Seiten.** „Rate zuerst“ haben `reaktionen`, `zustandsaenderung` (nur Wachs, nicht die
Brausetablette), `massenerhaltung`, `umkehrbarkeit`. Ohne Vorhersage: `synthese-analyse` (Versuch ohne Frage davor),
`verbrennung` (die Frage „Was fehlt der einen?“ steht nur im Text), `reaktionsgeschwindigkeit` (bietet sich an: „In
welchem Wasser ist die Tablette zuerst weg, und wie viel früher?“), `wortgleichung`. `wortgleichung`, `verbrennung`
und `reaktionsgeschwindigkeit` beginnen mit „Warum“ statt mit einem Abschnitt „Versuch“; `app-content` verlangt ihn
nur für die erste Seite eines Kapitels.

**17 · Fehlvorstellungen als Ablenker:** gut getroffen sind „Stoff verschwindet beim Verbrennen“ (`kerze-waage`,
`kerze-glas`, `wasser-weg`), „Gas wiegt nichts“ (`waage-geschlossen`), „Salz verschwindet“ (`beobachtung-hinweis`),
„Teilchen wachsen“ und „Luft zwischen den Teilchen“ (`teilchen-warm`, `knicklicht-kalt`), „Gase waren im Wasser“
(`wasser-gase-darin`). Es fehlen: „umkehrbar heißt keine Reaktion“ und „jede Reaktion ist umkehrbar“ (Kapitel 3),
„Feuer ist ein Stoff“ oder „beim Verbrennen wird alles leichter“ auf `verbrennung`.

**18 · Selbsteinschätzung** (`*/chapter.yaml`): 20 Aufgaben, Optionen dort gemischt, Ablauf und Ergebnis in Ordnung.
`loeschen-seite` („Welche Seite des Dreiecks …“) und `umkehren-oder-zustand` („Aus den Gasen der Zerlegung …“) setzen
die Seite voraus; `loeschen-seite` braucht „Verbrennungsdreieck“ im Text oder das Bild in `material`. Je Seite in
Kapitel 1 nur zwei Aufgaben (der Skill rät zu zwei oder drei); nach den Umbauten oben neu wählen.

**19 · Modell `TeilchenStoesse`:** Nach „6 von 6 Paaren“ liegen rund zwölf einzelne grüne Kugeln im Bild. Ein Paar aus
A und B wird also zu zwei getrennten „Teilchen des neuen Stoffs“. Ein Kind fragt: Wo ist das Paar? Vorschlag: ein Satz
auf der Seite oder die zwei Kugeln im Bild zusammenlassen. Nur am Bild gesehen, den Code nicht geprüft.

**20 · Aufbau gegen Issue und Skill** (bekannt und im Plan begründet, hier nur vermerkt): Massenerhaltung steht in
Kapitel 1 statt 2; Kapitel `vorwissen` hat vier einzelne Wiederholungen statt einer Sammelseite; Kapitel 3 wiederholt
das Teilchenmodell in einem Kasten statt auf einer Wiederholung. Für die Lernbarkeit stört nichts davon. Kapitel 2
verweist für die Masse auf Kapitel 1 und übt sie zweimal.

## Nicht geprüft

- Englisch: gelesen, aber keine Übung gelöst; englische Rückmeldungen nur in den Quelldateien stichprobenhaft gelesen.
- Fachliche Richtigkeit, Sicherheit, Bildrechte und Quellen (eigene Prüfung, `.vibe/notes/check-fach.md`).
- `lernapps check`, Tests, der gebaute Stand in `_site`; nur `npm run dev`.
- Breite 1280 px, Tastatur, Vorlesen, Ansicht ohne JavaScript, KI-Tutor, Feedback-Modus.
- Bilder nur stichprobenhaft angesehen (zwei Bildschirmfotos); die übrigen Versuche über ihre Texte.
- Selbsteinschätzung: ein Lauf der App mit leeren Antworten, kein Lauf je Kapitel, kein Lauf mit richtigen Antworten.
- Nicht jede falsche Option jeder Übung im Browser gewählt; die übrigen Rückmeldungen in den YAML gelesen.
- Die „Kannst du das?“ der fünf Wiederholungen nur gelesen, nicht beantwortet.
- Ob vorhandene Lernende durch neue ids Fortschritt verlieren, und die externen Links der Übungen.

## Nachprüfung (2026-12-23, `work` cadf6a5)

Prüfer: neuer Agent (`fable`), hat weder mitgebaut noch die erste Prüfung gemacht. Nur die Funde 1 bis 8, keine
App-Datei geändert, nichts committet. Keine Anfrage an die GESTIS-Schnittstelle, kein Token.
So geprüft: `vp dev`, Playwright mit 360 px, Deutsch und Englisch. Alle 21 neuen oder umgebauten Übungen in beiden
Sprachen gelöst, zuerst mit ein bis drei falschen Antworten, dann richtig; das Stoßmodell bei allen drei Stufen gemessen;
die Lage der richtigen Option auf allen 9 Übungsseiten im Browser ausgelesen (je zweimal geladen).

| Fund | Stand | Beleg | Vorschlag |
|---|---|---|---|
| 1 Lage der richtigen Antwort | **teils offen** | `single-choice` (13): Stelle 1/2/3/4 = 1/5/4/3. `true-false` (7): 3 wahr, 4 falsch. Beides behoben. **Neu:** bei allen 9 `multiple-choice` ist Option 1 falsch und Option 2 richtig, 6 von 9 haben genau „2 und 4“ (`hinweis-oder-beweis`, `vorgang-neuer-stoff`, `linke-seite`, `welche-analyse`, `doppelpfeil`, `teilchen-kalt`). Die Seite mischt weiter nicht (zwei Ladungen gleich). | In vier bis fünf `multiple-choice` die Optionen umstellen: zweimal Option 1 richtig, Muster wie 1+3, 1+4, 3+4, einmal drei richtige. Reihenfolge allein braucht keine neue id. |
| 2 Mehrdeutiges Ordnen | **behoben** | `gleichung-bauen` gibt es nicht mehr. `nachweis-kette`: fünf Glieder („Blau notieren, Stoff erhitzen, Weiß sehen, Wasser zugeben, Wieder blau“), nur eine Reihenfolge ist sinnvoll; zwei falsche Reihenfolgen geben „3 von 5“ und den Tipp, die richtige „Richtig!“. Englisch gleich („Note blue … Blue again“). Passt bei 360 px. | – |
| 3 Ohne Seite lösbar | **behoben** | `hinweis-oder-beweis`: vier Fälle, jeder braucht den Steckbrief (Draht kalt wieder grau gegen Blech kalt schwarz und brüchig); falsche Wahl bekommt den Gedanken genannt. `mia-blasen` am Schluss: Tafel lesen und Mias Begründung von ihrem Ergebnis trennen (mittel, zwei Gedanken); jede der drei falschen Optionen hat eine eigene Rückmeldung. | – |
| 4 `koeffizient-wasser` | **behoben** | Jetzt `x CO + O₂ → 2CO₂`; die Gleichung steht sonst nirgends auf der Seite. „1“ und „4“ bekommen eigene Hinweise ohne Ergebnis. | Klein: „CO“ wird auf der Seite nicht benannt; ein Wort („Kohlenstoffmonoxid, CO“) in der Aufgabe. |
| 5 Verbrennung | **behoben** | `loeschen-faelle` (Löschdecke, Lagerfeuer, Holzkohle im Eimer), `zuendung-zwei-wege` (zwei Fälle vergleichen, glaubhafter Ablenker „unsichtbare Zündquelle“), `kerze-glas-gruende` (größeres Glas, Glas anheben: steht nicht auf der Seite). Schluss `stahlwolle-glas`: zwei Schritte (zwei Differenzen und die Seite des Dreiecks), vier Rückmeldungen passen. | Klein: „Holzkohle in Wasser“ liegt nah am Regelsatz „Wasser auf brennendes Holz kühlt“; z. B. „Glut mit Sand bedecken“. |
| 6 Geschwindigkeit | **behoben** | `zeit-vorsprung`: zwei Messungen und eine Differenz; Modell zeigt kalt 14,7 s, warm 3,7 s, Lösung 11 s stimmt (beide Sprachen). „7,3“ und die Zeit bei warm bekommen eigene Hinweise. `zwei-glaeser`: neuer Fall mit der Fehlvorstellung „mehr Teilchen“. Schluss `stoesse-rechnen`: neues Modell, zwei Rechenschritte; 4, 16 und 9 werden je als Denkfehler erkannt. | Klein: `teilchen-kalt` löst man noch durch Umkehren des Kastens „Kurz wiederholt“. Englisch `stoesse-je-sekunde`: „… when warm?“ fehlt „as when cold“. |
| 7 Wortgleichung aufschreiben | **behoben, mit Grenze** | `gleichung-luecken`: zwei Lücken, drei Ablenker (Flamme, Wärme, Glasgefäß), wird geprüft; rechte Seite ist dabei. `zerlegung-aufschreiben`: ganze Gleichung aus der Tafel schreiben. Die App prüft sie nicht: Meine falsche Antwort „Silber + Sauerstoff -> Silberoxid + Brenner“ wurde angenommen; danach kommen die Abhakliste und die Lösung. Leere Antwort öffnet die Lösung nicht. Englisch gleich. | Später: eine geprüfte Aufgabe zu einer Zerlegung (je Stoff „links / rechts / gehört nicht hinein“), damit ein verkehrter Pfeil auffällt. |
| 8 Englische Kette | **behoben** | „Substance warms, Particles faster, More hard collisions, More new particles, Done sooner“; im Browser bei 360 px ohne Überlauf, als Antwort gewertet. „balls“ steht nur noch, wo das Modellbild beschrieben wird. | – |

Nicht geprüft: die Funde 9 bis 20, die nicht geänderten Übungen, fachliche Richtigkeit der neuen Fälle, das Modell mit
laufender Bewegung (nur „Ohne Bewegung messen“), Selbsteinschätzung, 1280 px, Tastatur, `lernapps check`.

### Nachprüfung 2 zu Fund 1 (2026-12-23, `work` e5989e9)

**Behoben.** Im Browser ausgelesen (360 px, Deutsch und Englisch gleich, je zweimal geladen): Die richtigen Optionen der
9 `multiple-choice` liegen jetzt auf 1+2+4, 2+4, 1+4, 2+4, 1+2, 1+4, 3+4, 2+3, 1+3. Option 1 ist in 5 von 9 richtig,
„2 und 4“ kommt nur noch zweimal vor. Die sechs umgestellten Aufgaben (`beobachtung-hinweis`, `vorgang-neuer-stoff`,
`welche-analyse`, `kerze-glas-gruende`, `doppelpfeil`, `teilchen-kalt`) in beiden Sprachen einmal falsch und einmal
richtig gelöst: Wertung und Rückmeldung gehören zur richtigen Option. Auch behoben: `koeffizient-kohlenstoffmonoxid`
nennt „Kohlenstoffmonoxid (CO)“, englisch `stoesse-je-sekunde` endet auf „as when cold“. Sonst nichts neu geprüft.

## Abnahme (2026-12-23, `work` cc33f45)

Prüfer: neuer Agent (`fable`), hat nichts mitgebaut und keine frühere Prüfung gemacht. Nur die fünf Punkte unten, keine
App-Datei geändert. Keine Anfrage an die GESTIS-Schnittstelle, kein Token.
So geprüft: `vp dev`, Playwright mit 360 px, Deutsch und Englisch. Neun Themenseiten in beiden Sprachen ausgelesen (Text,
Reihenfolge der Blöcke im DOM, Breite: überall 360 px ohne Überlauf). Die Versuche auf `massenerhaltung` durchgeklickt.
`steckbrief-verdunsten`, `glas-ueber-flamme`, `waage-niederschlag`, `loeschen-sand` in beiden Sprachen zuerst falsch (ein
bis drei Versuche), dann richtig gelöst.

| Punkt | Urteil | Beleg | Rest |
|---|---|---|---|
| 1 Vermutung ohne Wertung | **in Ordnung** | Auf keiner Seite gibt es noch einen `self-test`. `reaktionen`, `zustandsaenderung` (Wachs und Tablette), `massenerhaltung`, `umkehrbarkeit` zeigen „Vermute und merk es dir: …“ als Text ohne Knopf und ohne richtig/falsch. Reihenfolge im DOM je: Vermutung, Versuch, „Zu deiner Vermutung: …“. `umkehrbarkeit` nennt vor der Frage kein „rückwärts“ mehr; das steht erst im Schlusssatz der Seite. Englisch gleich („Make a guess and remember it“, „About your guess“). | Klein: Der Seitentitel „Reaktionen umkehren“ deutet die Antwort weiter an; so hinnehmbar. |
| 2 Verdunsten | **in Ordnung** | Regel und eigene Begriffserklärung „Verdunsten“ stehen vor der Übung: an der Oberfläche gasförmig, ohne die Siedetemperatur zu erreichen; beim Sieden ist sie erreicht. `steckbrief-verdunsten`: „Die Pfütze trocknet“ = „Verdunsten, Stoff bleibt“, „Sieden, Stoff bleibt“ ist Ablenker. Die Wiederholung Aggregatzustände passt („siedet und wird gasförmig“, „ganz gasförmig erst über der Siedetemperatur“). | Klein, Englisch: „evaporating“ steht in der Wiederholung für jedes Verdampfen (liquid → gas), auf der Seite nur für Verdunsten; die Regel sagt „boiling or evaporating“. Nicht falsch, aber zwei Bedeutungen. |
| 3 Massenerhaltung | **in Ordnung** | Der Kasten „Gefahr“ sagt: kein Gefäß verschließen, in dem ein Gas entsteht. Der Versuch im verschlossenen Kolben ist eine Fällung ohne Gas und ohne Erhitzen (150,0 g vorher und nachher). `waage-niederschlag`: offene Gläser, „weißer Feststoff, kein Gas“, „Mach das nicht nach“. Kein verschlossenes Gefäß mit Gas mehr auf der Seite (auch im Quelltext gesucht). | – |
| 4 Lernbarkeit | **in Ordnung, ein kleiner Rest** | `zustandsaenderung` endet mit `glas-ueber-flamme`: schwer, drei Vorgänge an einem neuen Fall trennen (schmelzen, Wasser entsteht, kondensiert); die Tafel „Wachs verbrennt“ muss man übertragen, die Lösung steht nicht da. Die Schlussaufgaben der Kapitel sind `koeffizient-methan`, `stahlwolle-glas`, `stoesse-rechnen`. Fund 16: Vermutung und Auflösung jetzt auch auf `wortgleichung`, `synthese-analyse`, `verbrennung`, `reaktionsgeschwindigkeit` und bei der Brausetablette. Fund 19: Satz „Aus je einem Teilchen A und B entstehen hier zwei neue Teilchen … du zählst die Reaktion als ein Paar“ steht am Modell, Englisch auch. Rückmeldungen der vier Aufgaben nennen den Denkfehler und nicht das Ergebnis; Wertung stimmt (z. B. 3 von 4, 1 von 3, dann „Richtig!“). | **Offen, klein:** Bei `steckbrief-verdunsten` steht die neue Zuordnung wörtlich auf der Seite („… wie bei einer Pfütze“ in der Begriffserklärung, „Die Pfütze trocknet“ in der Aufgabe): Ablesen. Vorschlag: in der Erklärung ein anderes Beispiel (nasse Wäsche), oder in der Aufgabe. `waage-niederschlag` ist leicht: Der Seitentitel „Die Masse bleibt gleich“ und die einzige Option ohne „weil“ verraten die Antwort; als Einstieg vertretbar. `loeschen-sand`: ein Paar von drei (Wasser kühlt) steht im Regeltext, Sand und Lagerfeuer muss man übertragen. |
| 5 Holzkohle | **in Ordnung** | `loeschen-sand`: „Glühende Holzkohle mit Sand bedecken“ = Sauerstoff; die Erklärung sagt: „Glühende Kohle kommt nicht in einen Wassereimer: Der heiße Dampf kann verbrühen.“ Kein Wassereimer mehr als Löschweg. Wasser kommt nur noch beim Papierkorb vor (Wärme). | Die Quelle zur Verbrühung ist laut PR-Text nicht selbst geöffnet; das steht dort. |

Nicht geprüft: fachliche Quellen (Silbernitrat, Feuerwehr), die nicht geänderten Übungen, Selbsteinschätzung, 1280 px,
Tastatur, Vorlesen, `lernapps check`; das Stoßmodell nur am Text, nicht neu gemessen.
