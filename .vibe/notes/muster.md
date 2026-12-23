# Musterseite: `src/reaktionen/reaktionen.yaml`

## Aufbau (Story: „dein Laborbuch“)

1. `versuch`: Szene und Ziel in einem `text`, `self-test` „Rate zuerst“, Bedienhinweis, C-02 mit `nojs`.
2. `warum`: ein Absatz, der aus der Beobachtung die Frage macht; Wiederholungsseite verlinken.
3. `regel`: `definition`, dann ein kurzer `text`.
4. `beispiel`: Box mit Tafel, danach Begriffe, Wortgleichung und wie man die Tafel liest.
5. `uebung`: 6 Übungen, 5 Arten (auswählen, urteilen, zuordnen, Tafel lesen, ordnen), leicht nach schwer;
   Schlusssatz mit Rückblick und Link zur nächsten Seite.

Glossar: hier stehen „Chemische Reaktion“, „Ausgangsstoff“, „Produkt“ – nicht noch einmal definieren.
`selfAssessment`: 1–3 Übungs-ids je Seite in `chapter.yaml`.

## Fallen

- Höchstens 4 Textblöcke ohne Tabelle, Bild oder Übung (`definition` zählt mit; sonst `explainer-text-load`).
- Tafel bei 360 px: kurze Zellen („brüchig“, nicht „bricht leicht (Kupfer)“), sonst wird die dritte Spalte
  abgeschnitten. Auch Tabellen in `material` und die englische Fassung ansehen.
- C-02 kennt nur die Feststofffarben weiß, grau, schwarz, braun. Gelbes Pulver: `fluessig: 0.3, farbe: gelb`.
- Sätze im Versuch: nur Beobachtbares.
- Gefahren nur aus Sicherheitsdatenblatt, ECHA oder RiSU (Nachtrag 2); sonst weglassen oder als unbelegt nennen.
  Keine Schnittstelle von GESTIS, kein fremdes Token.

## Quellen und Ungeprüftes

- Schutzbrille, Abzug: RiSU (KMK, Stand 2023), allgemeine Regeln, nicht speziell zu diesem Versuch.
- ghs07 „Schwefel reizt die Haut“: Sicherheitsdatenblatt Carl Roth, Schwefel, Art. 4669, 09.02.2017 (Skin Irrit. 2,
  H315), Kopie TH Köln, ganz gelesen. Der erste Eintrag stammte aus einer GESTIS-Abfrage mit fremdem Token und wurde neu belegt.
- **Unbelegt:** „Das Kupfer glüht auf“.
- Farbe und Form: Wikipedia Kupfer, Kupfer(I)- und Kupfer(II)-sulfid; Silberlöffel: Wikipedia Silbersulfid
  (Eigelb als Auslöser ist nicht belegt).

## Aus dem Lerner-Check

- Keine Aufgabe, die Alltagswissen oder Abschreiben der Regel löst: neuer Fall, Ablenker sind Fehlvorstellungen.
- Aufgaben dürfen einander nicht die Antwort verraten (gleiches Beispiel in zwei Übungen).
- Jedes Wort und Zeichen (+, →, Ebenen-Marke, Fachbegriff) vor oder bei der ersten Verwendung erklären.
- Sätze nach dem Versuch nennen nur, was Bild und Satz wirklich zeigen.
- Zuordnen: rechte Seite höchstens etwa 25 Zeichen, sonst bei 360 px abgeschnitten.
- YAML: Texte mit „: “ in Anführungszeichen setzen.
