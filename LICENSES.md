# Lizenzen und Quellen (NEUWIED LIFE Prototyp)

Eigener Code: MIT. Alle Texturen werden zur Laufzeit erzeugt, alle Toene synthetisiert: keine fremden Bild- oder Audiodateien.

| Komponente | Lizenz | Quelle |
| --- | --- | --- |
| Three.js (3D-Engine) | MIT | https://threejs.org |
| Rapier (@dimforge/rapier3d-compat, Physik) | Apache-2.0 | https://rapier.rs |
| Vite, Vitest (Werkzeuge) | MIT | https://vite.dev |
| Kartendaten | Open Database License (ODbL) | (c) OpenStreetMap-Mitwirkende, https://www.openstreetmap.org/copyright |
| Fahrzeug-Modelle (sedan, van, hatchback-sports, police, taxi, delivery, ambulance, garbage-truck, firetruck, tractor aus Kenney Car Kit 3.1) | CC0 (gemeinfrei) | https://kenney.nl/assets/car-kit |
| Fussgaenger-Figur 1 (Quaternius "Character Animated") | CC0 (gemeinfrei) | https://poly.pizza/m/DgOCW9ZCRJ |
| Fussgaenger-Figur 2 (Quaternius "Animated Woman") | CC0 (gemeinfrei) | https://poly.pizza/m/9kF7eTDbhO |
| Fussgaenger-Figur 3 (Quaternius "Man") | CC0 (gemeinfrei) | https://poly.pizza/m/HMnuH5geEG |
| Fussgaenger-Figur 4 (Quaternius "Casual2 Female", Ultimate Animated Character Pack, GLB-Konvertierung via github.com/Yametech12/ghostname-3d-assets) | CC0 (gemeinfrei) | https://quaternius.com/packs/ultimatedanimatedcharacter.html |
| Fussgaenger-Figur 5 (Quaternius "OldClassy Male", Ultimate Animated Character Pack, GLB-Konvertierung via github.com/Yametech12/ghostname-3d-assets) | CC0 (gemeinfrei) | https://quaternius.com/packs/ultimatedanimatedcharacter.html |
| Fussgaenger-Figur 6 (Quaternius "Woman Casual") | CC0 (gemeinfrei) | https://poly.pizza/m/jpKRgGDxhk |

Hinweis ODbL: Die Kartendaten stammen von OpenStreetMap und werden im Spiel und hier genannt. Gebaeude sind vereinfachte Bloecke, keine echte Architektur.

Eigene Modelle (kein externes Asset, Lizenz wie eigener Code: MIT): Stadtbus (src/gfx/BusModel.js, Farbschema weiss/blau nach SWN-Tradition), alle Landmarken unter src/city/ (Bruecke, Promenade/Pegelturm, Marktplatz, Schloss, Bahnhof, Riesenrad, Laden-Markisen).

- Marktkirche Neuwied (src/city/Marktkirche.js): eigenes Low-Poly-Modell nach Foto (Wikimedia Commons, Neuwied_087.jpg, nur als Referenz) und OSM-Grundriss (way 236439243, ODbL); Bruchstein-Textur prozedural (Canvas). Marktbrunnen: eigenes Modell nach demselben Foto.
- Historisches Rathaus Neuwied (src/city/Rathaus.js): eigenes Low-Poly-Modell nach Foto (Wikimedia Commons, Neuwied 094.jpg, nur als Referenz) und OSM-Grundriss (way 356587995, ODbL).
