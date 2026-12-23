# For chapter authors: the experiment (C-02) and the particle magnifier (C-01)

Full READMEs: `git show origin/vorgaben:konzepte/komponenten/C-02/README.md` (and `C-01/README.md`), after
`git fetch origin vorgaben`. Copies in `src/components/`; changing them is a task of the plan, never a side effect.

## C-02 `VersuchAnzeige`: an experiment in steps

```yaml
- type: vue-component
  component: VersuchAnzeige
  props:
    gefaess: erlenmeyerkolben # becherglas | reagenzglas | erlenmeyerkolben
    geraete: [waage] # brenner, thermometer, leitfaehigkeit, glimmspan, kalkwasser, knallgas, waage; at most two meters
    sicherheit: [schutzbrille] # schutzbrille, handschuhe, abzug, ghs02, ghs03, ghs05, ghs07; [] allowed
    texte:
      bild: { de: "Aufbau des Versuchs. Was man sieht, steht im Satz darunter.", en: "Set-up of the experiment. The sentence below says what you see." }
      ebene: { de: Stoff, en: Substance }
      schritt: { de: "Schritt {n} von {m}:", en: "Step {n} of {m}:" }
      zurueck: { de: Zurück, en: Back }
      weiter: { de: Nächster Schritt, en: Next step }
      sicherheit: { schutzbrille: { de: Schutzbrille tragen, en: Wear safety goggles } }
      waage: { de: "Die Waage zeigt {m} g", en: "The balance shows {m} g" }
      dezimal: { de: ",", en: "." }
      offen: { de: Der Kolben ist offen, en: The flask is open }
    schritte:
      - satz: { de: "Im offenen Kolben liegt graue Stahlwolle. Die Waage zeigt 120,0 g.", en: "Grey steel wool lies in the open flask. The balance shows 120.0 g." }
        inhalt: { feststoff: grau }
        stand: { waage: 120 }
      - satz: { de: Die Stahlwolle glüht., en: The steel wool glows. }
        inhalt: { feststoff: grau, glut: true }
        stand: { waage: 120.2 }
      - satz: { de: "Die Stahlwolle glüht nicht mehr und ist schwarz. Die Waage zeigt 120,4 g.", en: "The steel wool no longer glows and is black. The balance shows 120.4 g." }
        inhalt: { feststoff: schwarz }
        stand: { waage: 120.4 }
  nojs:
    de: "Bild: Stahlwolle in einem offenen Kolben auf einer Waage. Sie glüht und wird schwarz. Die Waage zeigt erst 120,0 g, dann 120,4 g."
    en: "Picture: steel wool in an open flask on a balance. It glows and turns black. The balance shows 120.0 g, then 120.4 g."
```

- The masses are the example values of the C-02 demo, not measurements: say "Beispielwerte" on the page.
- `inhalt`: `fluessig` 0–1, `farbe`, `feststoff` (`weiss`, `grau`, `schwarz`, `braun`), `eis`, `blasen`, `trueb`, `glut`.
- `stand` per device: `waage` (g), `brenner`, `thermometer` (°C), `lampe`, `span`, `spanOben`, `gas`, `knall`,
  `ballon` (`schlaff`/`prall`). Each used device needs its words in `texte` (table in the README; all words in
  `konzepte/komponenten/C-02/demo/versuche.js`), else it is left out of what screen readers hear.
- Balance: not together with `brenner`. Balloon: on flask or test tube, texts `ballonSchlaff`, `ballonPrall`; use it
  to make gas visible. Compare masses only with a slack balloon; equal mass in a closed system needs a rigid closed
  vessel: `stand: { stopfen: true }` (below).
- Check safety signs per experiment against safety data sheets, ECHA or RiSU (open, also for the demo); never the
  GESTIS interface (rules, addendum 2).

### Stopper: the rigid closed vessel on the balance

`stand.stopfen: true` puts a stopper into flask or test tube (not beaker; a `ballon` in the same step wins). `texte` needs
`stopfen`; it is read instead of `offen`. **Never show a stoppered vessel being heated** (no open source backs it): use
a reaction without heating, e.g. a precipitation.

```yaml
    texte: # plus bild, ebene, schritt, zurueck, weiter, sicherheit, waage, dezimal as above
      stopfen: { de: Ein Stopfen verschließt den Kolben, en: A stopper closes the flask }
    schritte:
      - satz: { de: "Im verschlossenen Kolben sind zwei Lösungen. Die Waage zeigt 150,0 g.", en: "The closed flask holds two solutions. The balance shows 150.0 g." }
        inhalt: { fluessig: 0.4, farbe: farblos }
        stand: { waage: 150, stopfen: true }
      - satz: { de: "Am Boden liegt ein weißer Feststoff. Die Waage zeigt 150,0 g.", en: "A white solid lies at the bottom. The balance shows 150.0 g." }
        inhalt: { fluessig: 0.5, farbe: farblos, feststoff: weiss }
        stand: { waage: 150, stopfen: true }
```

## C-01 `TeilchenAnzeige`: particles as balls (Teilchen)

```yaml
- type: vue-component
  component: TeilchenAnzeige
  props:
    modell: kugel # also atom, ion: C-01 README on vorgaben
    texte:
      ebene: { de: Teilchen, en: Particles }
      wahl: { de: Temperatur, en: Temperature }
      pause: { de: Pause, en: Pause }
      weiter: { de: Bewegen, en: Move }
    arten: # at most 3: blue; orange with dot; green with cross
      - { id: a, name: { de: Teilchen A, en: particle A } }
      - { id: b, name: { de: Teilchen B, en: particle B } }
    szenen: # one scene: no choice buttons
      - id: gas
        name: { de: Gas, en: gas }
        anordnung: gas # fest | fluessig | geloest | gas
        satz: { de: Die Teilchen fliegen und stoßen an die Wände., en: The particles fly and hit the walls. }
        teilchen: [{ art: a, anzahl: 8 }, { art: b, anzahl: 8 }]
  nojs:
    de: "Bild: je 8 Teilchen von zwei Arten, weit voneinander entfernt, fliegen umher."
    en: "Picture: 8 particles each of two kinds, far apart, fly around."
```

- At most 40 balls; keep the number per kind the same in all scenes. `id`, `art`, `start` are not translated.
- Say "kein Maßstab" once in the app. For exercises use still pictures (`figure`), not the component.
- Collisions, temperature and stopwatch are a component of their own: `TeilchenStoesse` (below).

## C-01 `TeilchenStoesse`: collisions, temperature, stopwatch (chapter 3)

Own files; `TeilchenAnzeige` is unchanged. A and B collide, every third A–B hit makes new particles; the stopwatch stops
after `ziel` pairs (default 6, of `anzahl` 10 each). Nothing moves before "Start". With the defaults the stopwatch shows
14,7 s (tempo 0.5), and 3,7 s (tempo 2): model seconds, say so on the page, and "kein Maßstab". Lukewarm (tempo 1): read
it from the component before asking it in an exercise.

```yaml
- type: vue-component
  component: TeilchenStoesse
  props:
    arten: # exactly three: A, B, the new substance
      - { name: { de: Teilchen A, en: particle A } }
      - { name: { de: Teilchen B, en: particle B } }
      - { name: { de: Teilchen des neuen Stoffs, en: particle of the new substance } }
    stufen: # cold first
      - { name: { de: kalt, en: cold }, tempo: 0.5 }
      - { name: { de: lauwarm, en: lukewarm }, tempo: 1 }
      - { name: { de: warm, en: warm }, tempo: 2 }
    texte:
      ebene: { de: Teilchen, en: Particles }
      regler: { de: Temperatur, en: Temperature }
      starten: { de: Start, en: Start }
      pause: { de: Pause, en: Pause }
      weiter: { de: Weiter, en: Continue }
      neu: { de: Zurücksetzen, en: Reset }
      sofort: { de: Ohne Bewegung messen, en: Measure without motion }
      uhr: { de: "Stoppuhr: {t} s", en: "Stopwatch: {t} s" }
      stoesse: { de: "Zusammenstöße: {s}", en: "Collisions: {s}" }
      reagiert: { de: "Reagiert: {n} von {m} Paaren", en: "Reacted: {n} of {m} pairs" }
      bereit: { de: Stelle die Temperatur ein und starte die Messung., en: Set the temperature and start the measurement. }
      laeuft: { de: Die Teilchen fliegen und stoßen zusammen. Manche Stöße machen neue Teilchen., en: The particles fly and collide. Some collisions make new particles. }
      angehalten: { de: Angehalten., en: Paused. }
      fertig: { de: "Fertig. Temperatur {temperatur}: {n} Paare haben nach {t} s reagiert, bei {s} Zusammenstößen.", en: "Done. Temperature {temperatur}: {n} pairs reacted after {t} s, with {s} collisions." }
      messungen: { de: Deine Messungen, en: Your measurements }
      messung: { de: "{temperatur}: {t} s, {j} Zusammenstöße je Sekunde", en: "{temperatur}: {t} s, {j} collisions per second" }
      dezimal: { de: ",", en: "." }
  nojs:
    de: "Bild: Teilchen A und B fliegen und stoßen zusammen; manche Stöße machen neue Teilchen. Wärmer sind sie schneller und gleich groß: Bis 6 Paare reagiert haben, dauert es kalt 14,7 s und warm 3,7 s (Modellzeit)."
    en: "Picture: particles A and B fly and collide; some collisions make new particles. Warmer, they are faster and the same size: until 6 pairs have reacted it takes 14.7 s cold and 3.7 s warm (model time)."
```
