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
  vessel (stopper: not in the component yet).
- Check safety signs per experiment against GESTIS (open, also for the demo).

## C-01 `TeilchenAnzeige`: particles as balls (Teilchen)

```yaml
- type: vue-component
  component: TeilchenAnzeige
  props:
    modell: kugel # the only model now; atom, ion come with #420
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
- Not there yet: collisions between balls, temperature `regler`, stopwatch (task for chapter 3).
