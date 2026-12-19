# KODAI GZ plugin — modifications

## KODAI GZ plugin 0.2.0 — rotatifs ABS / TC1 / PEDAL, anneau ABS par plages LMU

- **Rotatifs nommés selon l'usage** : ABS (haut gauche), TC1 (haut droite), PEDAL (bas droite), MODE (bas gauche,
  Multi-link inchangé avec les poussoirs arrière). Les réglages 0.1.0 sont migrés automatiquement (noms, libellés et
  couleurs par défaut ; libellés personnalisés conservés). Propriétés et actions : `Abs`, `Tc`, `Pedal`.
- **Affichage « valeur du jeu + plages »** pour chaque anneau : 4 plages (nom, de, à, couleur), la valeur réglée dans
  le jeu allumée dans une couleur dédiée (rose par défaut), position de la valeur 0, luminosité des plages, valeur lue
  en direct dans l'onglet LEDs.
- **Anneau ABS par défaut** : ABS LMU lu dans le plugin simrace.app (`Simrace.simrace.Live.ABS`) — 0 off (gris),
  1-3 survireur (orange), 4-6 neutre (vert), 7-9 sous-vireur (bleu), ABS actuel en rose. Bouton *Plages ABS LMU*.

## KODAI GZ plugin 0.1.0 — première version

Plugin décliné du VPG Mustang GT3 (1.0.0) et du P1Sim Arnage, adapté au KODAI Racing GZ.

- **MODE en Multi-link** (firmware GZ) : 12 layers, une entrée par layer pour **Multi-1** (rôle −) et **Multi-2**
  (rôle +) ; rôles − / +, libellé et couleur définis layer par layer. Valeurs par défaut : TC, TC CUT, ABS, MAP, BB,
  BMIG, puis 6 layers libres.
- **Apprentissage des 24 entrées Multi-link** : assistant (tourner MODE, appuyer Multi-1 puis Multi-2 sur chaque layer)
  ou déduction des layers 2-12 depuis le layer 1 (numérotation entrelacée ou en deux blocs de 12).
- **TC-R / ABS / ENGINE** en 12 positions avec les entrées KODAI pré-remplies (B40-B51, B52-B63, B64-B75), ou en
  Encodeur / Soft encoder / Soft multi si le firmware les passe en incrémental. **Molettes de pouce** en Encodeur /
  Soft encoder / Soft multi.
- **72 LEDs pilotées par le plugin** : anneaux (position choisie, autres atténuées, clignotement, barre de valeur du jeu,
  flash du MODE à chaque Multi-1 / 2) et 12 boutons (couleur de repos, couleur active sur propriété SimHub, flash à
  l'appui), publiées dans `GzPlugin.KodaiGZ.Leds`. Profil LED fourni (exporté depuis le plugin), avec les effets KODAI
  drapeaux / spotter / limiteur par-dessus. Aperçu en direct des 72 LEDs dans le plugin.
- Page LEDs SimHub du GZ intégrée au plugin, interface en 9 langues.
