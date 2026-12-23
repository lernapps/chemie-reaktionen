# Fachprüfung: Chemie, Sicherheit, Bildrechte (2026-12-23, HEAD 118c725)

Frischer Prüfer, nur gelesen, keine App-Datei geändert. Vorgaben: `origin/vorgaben` (regeln.md mit Nachträgen, 419.md).
Keine Anfrage an GESTIS. Carl Roth antwortete mit 403, deshalb TH-Köln-Kopien. Pfade relativ zu `src/`.

Anzahl: 1 kritisch, 3 hoch, 8 mittel, 7 niedrig.

## Kritisch

**K1 · `verbinden-zerlegen/verbrennung.yaml`, Abschnitt `beispiel`, zweite VersuchAnzeige und `nojs`.**
Stahlwolle glüht im Kolben, der mit einem starren Stopfen verschlossen ist („fest verschlossenen Kolben“). Keine offene
Quelle belegt das. `offen-kap1.md` hat den Versuch deshalb verworfen, `offen-kap2.md` führt ihn nicht einmal als offen.
Kapitel 1 sagt „Erhitze nie ein verschlossenes Gefäß“, Kapitel 2 zeigt genau das.
Gefunden: Klett PRISMA NWA Chemie 4/5 (<https://cms.klett.ch/uploads/images/infosites/PRISMA-NWA-Chemie-4-5.pdf>)
erhitzt Eisenwolle im Reagenzglas mit durchbohrtem Stopfen, Glasrohr **und Luftballon** (Druckausgleich). Das belegt
den starren Stopfen nicht.
Fix: zweite VersuchAnzeige streichen. Gleiche Masse ohne Erhitzen zeigen (Fällung, wie `reaktionen/massenerhaltung`,
Phywe a-9389, dort geprüft) oder darauf verlinken. Dazu den Einleitungstext („Die Lehrkraft wiegt zweimal …“), den Text
„Geschlossen bleibt alles gleich …“ und die Übung `geschlossen-schwerer` anpassen (steht in `chapter.yaml`
selfAssessment). Das Stahlwolle-Stopfen-Beispiel in `.vibe/notes/komponenten.md` mit ändern. Die Abweichung vom Issue im
PR nennen.

## Hoch

**H1 · `reaktionen/reaktionen.yaml`, `sicherheit: ghs07`, Text „Schwefel: reizt die Haut“ / “Sulfur: irritates the skin”.**
Herkunft belastet. Laut Sitzungsprotokoll rief der Musterseiten-Agent um 14:36 UTC
`gestis-api.dguv.de/api/article/de/008130` mit Token ab und las die Gefahren (H315, Handschuhe). Um 14:38 schrieb er
dieses Zeichen mit genau dieser Aussage und ein Handschuh-Zeichen. Das Handschuh-Zeichen ist entfernt (in `src/` keins
mehr), das Schwefel-Zeichen blieb. `stoffe.yaml` nennt nur „07“, nicht „Haut“. `.vibe/notes/muster.md` nennt nur
stoffe.yaml als Herkunft.
Fix: entweder Zeichen samt Text streichen, oder neu belegen. Neu belegbar mit dem Sicherheitsdatenblatt Carl Roth,
Schwefel, Art. 4669, 09.02.2017 (Skin Irrit. 2, H315, GHS07), Kopie TH Köln:
<https://www.gm.th-koeln.de/~werkst/sicherheit/sicherheitsdatenblatt/schwefel_2017_02_09.pdf> (Abschnitt 2 und
H-/P-Sätze gelesen). Dann Kommentar in der YAML und `muster.md` ändern und den Vorfall im PR nennen. Vorhandene
GESTIS-Erwähnungen im Plan (Zeilen 122, 128) sind keine Daten aus der Anfrage, aber durch Nachtrag 2 überholt.

**H2 · `reaktionen/massenerhaltung.yaml`, id `stahlwolle-offen`.** Inhalt ganz ersetzt: früher Stahlwolle offen
(schwerer), jetzt Kerze (leichter). Wer die alte Übung gelöst hat, gilt hier als fertig.
Fix: neue id (z. B. `kerze-waage`) und `stahlwolle-offen` nicht weiterverwenden.

**H3 · Weitere ids mit ersetzter Frage** (Vergleich mit `main`; alle alten ids sind noch da):
- `massenerhaltung#masse-magnesium`: Frage umgedreht, Antwort 5 → 2. Neue id, `chapter.yaml` anpassen.
- `massenerhaltung#atome-entstehen`: „neue Atome“ → „Masse aus dem Nichts“, ohne Atome. Neue id.
- `reaktionen#sicheres-zeichen`: allgemeine Frage → Zuckerfall, neue Optionen. Neue id, selfAssessment anpassen.
- `zustandsaenderung#vorgang-art`: alle vier Vorgänge neu. Neue id, selfAssessment anpassen.
- `zustandsaenderung#kerzenwachs`: andere Frage (Beweis statt Aussage). Neue id oder begründet behalten.
- Gleiches Lernziel, neu eingekleidet, behalten vertretbar, im PR nennen: `gas-beweis` (Kochen → Sprudel),
  `zucker-braun`, `waage-geschlossen`, `beobachtung-hinweis` (eine Option: Eis → Salz).

## Mittel

**M1 · `verbinden-zerlegen/synthese-analyse.yaml`, Schlusssatz:** „einer Synthese, die heiß und hell werden kann: der
Verbrennung“. Falsch als allgemeine Aussage: Wachs und Methan verbrennen zu zwei Produkten, die Seite definiert Synthese
mit einem. Fix: „Weiter geht es mit Reaktionen, die heiß und hell werden können: Verbrennungen.“ (EN entsprechend).

**M2 · `umkehren-beschleunigen/reaktionsgeschwindigkeit.yaml`, Einstieg und `kuehlschrank`:** Milch wird durch Bakterien
sauer. Die Seite erklärt es allein mit Teilchenstößen. Fix: ein Beispiel ohne Lebewesen nehmen (z. B. Brausetablette),
oder Frage und Rückmeldungen um „Bakterien arbeiten und vermehren sich in der Kälte langsamer“ ergänzen.

**M3 · `reaktionen/massenerhaltung.yaml#waage-geschlossen`:** Essig und Natron in einer fest verschlossenen Flasche kann
jedes Kind zu Hause nachstellen; die Flasche steht unter Druck. Fix: „Eine Lehrkraft …, in einem druckfesten Gefäß.
Mach das nicht nach“, oder die Fällung aus dem Versuch als Fall nehmen. Die „Gefahr“-Box um „auch nicht, wenn darin ein
Gas entsteht“ ergänzen.

**M4 · Massen der Stahlwolle (`verbrennung.yaml`, `massenerhaltung.yaml`, `sauerstoff-aufgenommen`):** +0,4 g Sauerstoff
sind etwa 300 mL O₂, also rund 1,4 L Luft. In einem Kolben von 250 mL liegen nur etwa 0,07 g O₂ (eigene Rechnung,
21 % O₂, 1,33 g/L). Offener und geschlossener Versuch „wird schwarz“ passen so nicht zusammen. Erledigt sich im
geschlossenen Teil mit K1; die offenen Werte sind als Beispielwerte vertretbar.

**M5 · `verbrennung.yaml`, Text nach dem Dreieck:** „Wird alles bis zur Zündtemperatur erhitzt …“. Es muss nicht alles
sein; eine heiße Fläche oder Stelle reicht (Wikipedia „Zündtemperatur“: Stoff oder Kontaktoberfläche), und ein Funke
erhitzt eine kleine Stelle. Fix: „Entweder wird der Stoff so heiß, dass er ohne Flamme und Funke anfängt
(Zündtemperatur). Oder ein Funke oder eine Flamme liefert Energie an einer Stelle (Zündenergie).“ Beide Definitionen
sind sonst richtig; die Quelle für Zündenergie auf der Seite verlinken
(<https://de.wikipedia.org/wiki/Z%C3%BCndenergie>).

**M6 · `zustandsaenderung.yaml`, Wachsversuch:** Becherglas mit Wachs direkt über dem Brenner, ohne Warnung. Wachs kann
überhitzen und brennen. Fix: Satz „im Wasserbad“ und „Mach das nicht selbst“; Aufbau an RiSU nicht belegt, im PR nennen.

**M7 · Schreibweisen (Regeln §2):** `reaktionen.yaml#beobachtung-hinweis` und `synthese-analyse.yaml#welche-analyse`,
`umkehrbarkeit.yaml#umkehren-oder-zustand` schreiben nur „Salz“: beim ersten Mal „Kochsalz (Natriumchlorid)“.
`teilchenmodell.yaml`: „Wasserteilchen“ → „Wasser-Moleküle“. `formeln.yaml`: „Methanmolekül“ → „Methan-Molekül“.

**M8 · `massenerhaltung.yaml`, zweiter Versuch:** Die Lösungen werden nirgends genannt, trotzdem steht „reizen die
Augen“. Fix: „Calciumchlorid-Lösung und Natriumcarbonat-Lösung“ nennen, Lehrerversuch. Das H319 stammt aus
Datenblättern der festen Stoffe (nicht von mir nachgeprüft), im PR nennen.

## Niedrig

- N1 · `verbrennung.yaml#loeschen-seite`, DE „Gasflasche“, Text davor „Gashahn“; beim Holzfeuer ergänzen, dass Kinder
  Erwachsene holen.
- N2 · `verbrennung.yaml`, Stahlwolle: „Mach das nicht selbst“ fehlt (nur „Ein geschlossenes Gefäß … niemals selbst“).
- N3 · Ebenen-Marke fehlt bei den Tabellen in `vorwissen/formeln.yaml` („Formel ·“) und `teilchenmodell.yaml`
  („Teilchen ·“) sowie bei der Formel in `reaktionsgleichungen.yaml`.
- N4 · `aggregatzustaende.yaml`: Schmelz-/Siedetemperatur „immer gleich“ → „bei normalem Luftdruck“.
- N5 · `images/ghs02|05|07|09.svg`, `schutzbrille.svg` werden nirgends benutzt (C-02 hat eigene Pfade): löschen.
- N6 · Kupfersulfat-Datenblätter sind von 2017; im PR mit Jahr nennen.
- N7 · `.vibe/notes/offen-kap1.md`: Magnesium-Blendung ist jetzt belegt (RiSU, II-2.4.2).

## Unbelegtes (d)

Behalten und im PR nennen:
- Kupfer glüht auf; Eigelb schwärzt Silber (Wikipedia Silbersulfid nennt es in den gelesenen Stellen nicht).
- Rost, Butter, Trockeneis, Pfütze; verbranntes Holz; Milch (mit M2).
- „Erhitze nie ein verschlossenes Gefäß“ (RiSU nur allgemein zu Überdruck, II-1.4.3); „Erwachsene holen“.
- Schutzbrille/Abzug bei einzelnen Versuchen (allgemeine Regel).
- Beispielwerte Massen und 90 s / 30 s: auf den Seiten als Beispielwerte benannt.
- Löschbeispiele aus dem Verbrennungsdreieck abgeleitet.

Streichen: nichts außer K1 (und H1, wenn nicht neu belegt).

## Geprüft ohne Fund

- Silberoxid H271, H318, H410 (Avantor-Blatt, Auszug); Kupfersulfat-Pentahydrat H302, H318, H410 (Roth, TH Köln).
- Fettbrand „Deckel, nie Wasser“ und Knallgas „nur kleine Mengen“ (RiSU); Knallgas und Fettbrand ohne Mengen.
- Fällung im Landolt-Gefäß (Phywe a-9389).
- Rechnungen: Silberoxid 23,2/21,6/1,6 g, Magnesium 3+2=5 g, Koeffizienten, Stöße je Sekunde (4-fach).
- Bilder: Piktogramm-Dateien gleich den gemeinfreien aus `vorgaben`; die vier Kapitel-2-SVG sind eigene Zeichnungen.
- Keine Klassenstufe in `src/`, README, package.json. Keine Generatoren, also kein 67-Seed-Test nötig.
- Alle Übungs-ids von `main` sind vorhanden.

Nicht geprüft: Darstellung im Browser (anderer Agent), Serlo- und KMK-Link, die meisten Wikipedia-Links der Übungen,
RiSU/Klett/Datenblätter nur in den betroffenen Stellen gelesen, nicht ganz.
