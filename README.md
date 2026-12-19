# KODAI Racing GZ — plugin SimHub

Plugin SimHub (C# .NET Framework 4.8) pour le volant **KODAI Racing GZ**. Décliné des plugins VPG Mustang GT3 et P1Sim Arnage.

Le GZ a :
- 4 rotatifs absolus 12 positions avec anneau de 12 LEDs RGB, nommés selon leur usage : **ABS** (haut gauche), **TC1** (haut droite), **PEDAL** (bas droite) et **MODE** (bas gauche) ;
- 2 molettes de pouce (encodeurs incrémentaux) ;
- 12 boutons RGB (2 LEDs chacun) ;
- 2 poussoirs arrière, **Multi-1** et **Multi-2** ;
- 72 LEDs au total.

## Ce que fait le plugin

| Commande | Rôle par défaut |
|---|---|
| **MODE** | mode *Multi-link* (firmware GZ) : le rotatif choisit un des 12 layers, **Multi-1** (arrière gauche) déclenche le rôle **−** du layer, **Multi-2** (arrière droit) le rôle **+**. Rôles − / + définis layer par layer dans le plugin. |
| **ABS / TC1 / PEDAL** | mode *12 positions* : chaque position a un libellé, une couleur et deux rôles − / + (boutons − / + au choix, à associer dans le plugin). Autres modes : *Encodeur (jeu)*, *Soft encoder*, *Soft multi*. |
| **Molettes de pouce** | *Encodeur (jeu)* par défaut ; ou *Soft encoder* / *Soft multi* (le plugin compte la position, − / + règlent la fonction choisie). |
| **Anneau ABS** | affiche la *valeur du jeu* : ABS LMU 0 = off, 1-3 survireur, 4-6 neutre, 7-9 sous-vireur, chaque plage dans sa couleur (réglable) ; l'ABS réglé dans le jeu s'allume en **rose**. Valeur lue dans le plugin simrace.app (`Simrace.simrace.Live.ABS`). |
| **72 LEDs** | le plugin calcule toutes les LEDs (anneaux + boutons) et les publie dans `GzPlugin.KodaiGZ.Leds`. Un profil LED à un seul effet les affiche sur le volant. |

Valeurs par défaut des layers MODE (toutes modifiables) :

| Layer | Libellé | − (Multi-1) | + (Multi-2) |
|---|---|---|---|
| 1 | TC | `TractionControl-` | `TractionControl+` |
| 2 | TC CUT | `TractionControl Cut-` | `TractionControl Cut+` |
| 3 | ABS | `ABS-` | `ABS+` |
| 4 | MAP | `Engine Map-` | `Engine Map+` |
| 5 | BB | `BrakeBalanceRear` | `BrakeBalanceFront` |
| 6 | BMIG | `Brake Migration -` | `Brake Migration +` |
| 7-12 | L7…L12 | — | — |

Un champ de rôle accepte aussi `vJoy:N` (presse le bouton vJoy N, si vJoy est installé) ou `ResetSoftEncoder.<rotatif>`. L'option *− / + déclenchent le rôle ×10* sert aux réglages à nombreux crans.

## Prérequis

- **SimHub** (≥ 9.11.21, version demandée par le device KODAI).
- **Le device KODAI GZ importé dans SimHub** : Devices › Import device › `GZ.shdp` (lien dans le guide utilisateur KODAI).
- **Control mapper SimHub** : les rôles − / + (TC, ABS, MAP…) doivent être liés dans le jeu, comme d'habitude. Le plugin **déclenche** les rôles (impulsions de 100 ms, jamais bloqués enfoncés) ; c'est à toi de décider à quoi ils correspondent dans ton jeu.

## Installation

1. Fermer SimHub.
2. Copier `KodaiGzPlugin.dll` dans `C:\Program Files (x86)\SimHub2\SimHub`, à côté de `SimHub.Plugins.dll`.
3. Relancer SimHub, activer **KODAI GZ**, cocher *Afficher dans le menu de gauche*.

## Mise en route

### 1. MODE / Multi-link (onglet *MODE · Multi-link*)

Le plugin doit connaître les 24 entrées envoyées par Multi-1 / Multi-2 (une par layer et par poussoir). Deux méthodes :

- **Assistant** : clique *Apprendre les 24 entrées*. Pour chaque layer, tourne MODE dessus, appuie sur **Multi-1** puis **Multi-2**. L'assistant s'arrête tout seul à 24/24 (ou *Arrêter*).
- **Déduction** : apprends seulement le layer 1 (boutons ● des colonnes Multi-1 / Multi-2), puis *Déduire les 11 autres layers*. Ça marche si le GZ numérote ses entrées régulièrement (entrelacées B88, B89, B90… ou en deux blocs de 12). Vérifie quelques layers sur le volant ensuite.

Puis, pour chaque layer : libellé, rôle **−**, rôle **+**, couleur sur l'anneau MODE.

Les entrées de position du rotatif MODE (B76-B87 par défaut KODAI) sont déjà remplies (section repliée *Entrées des positions MODE*). Elles servent à savoir quel layer est choisi (anneau, assistant).

### 2. Rotatifs (onglet *Rotatifs & encodeurs*)

- **12 positions** : les entrées KODAI par défaut sont pré-remplies (ABS B40-B51, TC1 B52-B63, PEDAL B64-B75). Si ton SimHub nomme le volant autrement, change le *Préfixe des boutons du GZ* (onglet LEDs, section 5) ou apprends la position 1 puis *Remplir 2-12 depuis la position 1*. Associe les boutons − / + (fenêtre de bind SimHub) et choisis les rôles par position.
- Si tu passes un rotatif en **incrémental** dans le firmware (Function Mode, voir le guide GZ), choisis *Encodeur (jeu)* ou *Soft encoder* / *Soft multi* et apprends les deux sens.

### 3. LEDs (onglet *LEDs RGB*)

1. Clique **Exporter le profil LED** : le fichier `KODAI GZ - plugin.ledsprofile` est écrit dans `Documents\KODAI GZ`.
2. Dans SimHub : Devices › KODAI Racing GZ › LEDs › *Individual leds* › *Import profile* › ce fichier (la page LED du GZ est aussi affichée en bas de l'onglet).
3. Règle *Individual leds profiles* sur **Combined** (le profil boutons KODAI reste dessous) ou **Individual profile only**.

Le profil contient l'effet du plugin (72 LEDs depuis la LED 1), puis les effets KODAI drapeaux / spotter / limiteur, qui passent par-dessus quand ils sont actifs.

Réglages dans le plugin :
- **anneaux** : position choisie dans sa couleur, les autres atténuées, clignotement optionnel, flash de l'anneau MODE à chaque Multi-1 / 2. Trois affichages par anneau : *position du rotatif*, *barre* (valeur du jeu en barre) ou *valeur du jeu + plages* (4 plages avec nom, valeurs et couleur, couleur de la valeur actuelle — rose par défaut —, position de la valeur 0, bouton *Plages ABS LMU*). Option *LED de la position 1* si un anneau est décalé.
- **boutons** : couleur de repos, couleur active tant qu'une propriété SimHub est vraie (ex. N allumé limiteur engagé), flash à l'appui (apprendre l'entrée du bouton). Décocher *Plugin* laisse le bouton au profil boutons de SimHub.
- **aperçu en direct** des 72 LEDs, même sans jeu lancé.

Le bouton *Copier le script* donne le script à coller dans un effet *Scripted content* de 72 LEDs, si tu préfères l'ajouter à ton propre profil.

## Carte des LEDs (guide KODAI p. 7)

| LEDs | Élément |
|---|---|
| 1-12 | boutons colonne gauche, de haut en bas (RAD, ◄, PASS, L4, N, HAZARD), 2 LEDs chacun |
| 13-24 | boutons colonne droite (FCY, ►, S/K, R4, #, DRK) |
| 25-36 | anneau TC1 (haut droite) |
| 37-48 | anneau PEDAL (bas droite) |
| 49-60 | anneau MODE (bas gauche) |
| 61-72 | anneau ABS (haut gauche) |

## Propriétés pour les dashboards

- `GzPlugin.KodaiGZ.<rotatif>.Position` (1-12), `.Label`, `.Color`, `.Name`, `.SlotNN.Label` — rotatifs : `Abs`, `Tc`, `Pedal`, `Mode`, `ThumbL`, `ThumbR`
- `GzPlugin.KodaiGZ.LastMoved.Switch`, `.Position`, `.Label`
- `GzPlugin.KodaiGZ.LastAction.Role`, `.Label`
- `GzPlugin.KodaiGZ.Leds` : les 72 couleurs `#AARRGGBB`, séparées par des virgules

## Actions SimHub (Controls and events)

- `GzPlugin.<rotatif>.Minus` / `.Plus` : rôle − / + de la position courante
- `GzPlugin.ResetSoftEncoder.<rotatif>` : remet un soft encoder en position 1

## Fichiers

- Réglages : `%APPDATA%\KodaiGzPlugin\settings.json`
- Journal : `%APPDATA%\KodaiGzPlugin\log.txt`
