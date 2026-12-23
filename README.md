# 🏎️ NFS Dubai Ultimate

Jeu de conduite 3D en monde ouvert, en un seul fichier HTML (Three.js), en français. Tu roules librement sur un territoire d'environ **27 × 20 km** dont le contour est celui de la carte dessinée (`carte`), partagé en **4 zones** : une **zone de montagne enneigée** (hiver) traversée par **4 routes de col** en lacets, un **désert**, une **forêt** et la **zone des villes**, dans une lumière qui passe de la fin de journée à la nuit, sous le sec ou la pluie. Tu gagnes des SP en enchaînant les figures, en semant la police et dans des défis chronométrés.

## Jouer

Ouvre `index.html` dans un navigateur récent (Chrome, Edge, Firefox). Une connexion internet est nécessaire : Three.js est chargé depuis un CDN (cdnjs, avec jsDelivr en secours).

## Contrôles

| Touche | Action |
|---|---|
| `Z` ou `↑` | Accélérer |
| `S` ou `↓` | Freiner, puis marche arrière |
| `Q` / `D` ou `←` / `→` | Tourner |
| `Espace` | Frein à main (drift) ; un coup de frein bref en braquant fort lance aussi un drift |
| `Maj` ou `N` | Nitro |
| `M` ou `Tab` | Ouvrir / fermer la carte (met le jeu en pause) |
| `C` | Changer de caméra (poursuite / capot) |
| `E` | Lancer la course ou le défi dont tu es sur le départ |
| `P` | Mode photo |
| `R` | Replacer la voiture sur la route la plus proche |
| `X` | Couper / remettre le son |
| `Échap` | Retour au garage |

Dans le garage : flèches `↑` `↓` pour naviguer, `Entrée` pour valider, `Échap` pour revenir.

### Réglages (garage → Réglages)

Sensibilité de la direction (1 à 10), effets visuels (désactivés / légers / complets), réactivité du stick, vibrations, caméra au départ, volume, herbe en volume (désactivée / légère / dense), mini-carte (suit la voiture ou nord en haut), heure (jour et nuit, toujours le jour, toujours la nuit) et météo (variable, toujours sec, pluie). Les réglages sont mémorisés.

### Carte (`M`)

Carte plein écran : molette, `+` / `-` ou gâchettes pour zoomer, glisser, `ZQSD` / flèches ou stick pour se déplacer, `C` ou Croix pour recentrer sur la voiture.

### Manette (Xbox, PlayStation, générique : branchée ou en Bluetooth)

| Bouton | Action |
|---|---|
| Gâchette droite (RT / R2) | Accélérer (progressif) ; démarre aussi le moteur |
| Gâchette gauche (LT / L2) | Freiner, puis marche arrière (progressif) |
| Stick gauche ou croix directionnelle | Tourner (progressif) |
| Carré (PlayStation) / X (Xbox) | Frein à main (drift) |
| Croix (PlayStation) / A (Xbox) | Nitro |
| Triangle / Y | Replacer la voiture |
| Share / View | Carte |
| Options / Menu | Retour au garage |
| L1 / R1 | Changer de caméra |
| Rond / B | Lancer le défi chronométré dont tu es sur le départ |
| L3 (clic du stick gauche) | Mode photo |

Dans le garage : croix ou stick pour naviguer, Croix / A pour valider, Rond / B pour revenir. La manette vibre sur les chocs, les glissades et le nitro.

## Le jeu

- **Carte** : une rocade à quatre voies de 36 km, deux boucles intérieures, treize routes de liaison sinueuses et deux traversantes, sur un relief de collines et de vallons, avec trois lacs, des forêts, des glissières, des lampadaires, des lignes électriques, des balises et des chevrons dans les virages serrés.
- **Carte, routes et zones** : le jeu est construit sur l'image `carte.webp` (la carte dessinée). Le **réseau routier est extrait de ses lignes blanches** : squelette des traits, graphe des carrefours et embranchements, 106 tronçons (environ 244 km) qui suivent les lignes de l'image ; la route du bord est à 4 voies, les autres à 2 voies. Le contour du territoire est celui de l'image (élargi de 110 m autour de la route du bord) et les zones viennent de ses couleurs : **Montagne enneigée** (nord-est : neige au sol, sapins givrés, brume froide), **Désert** (sud : sable, dunes, cactus, voile chaud), **Forêt** (nord-ouest et centre-ouest : arbres denses) et **Villes** (centre-est : Port Rimal, Saqr City ; Al Waha est en forêt, Qasr Al Sahra dans le désert). Les villes sont posées sur des tronçons assez droits, loin des autres routes. Chaque route a un profil en long lissé (pente 9 % au plus ; les carrefours ont une hauteur commune) et le terrain est retaillé dessous. L'image est gardée **en fond semi-transparent** sur la grande carte et sur la page Carte du garage, calée sur le tracé. Un message s'affiche quand tu entres dans une zone. Réglages : `CARTE`, `CARTE_ROADS`, `IMG_ROADS`, `ZONES`, `zoneRelief`, `forestMt`, `pickSite`.
- **Montagnes** : autour du territoire monte un massif (forêts de résineux sur les pentes basses, roche au-dessus, sommets jusqu'à 700-1 000 m), puis la haute chaîne enneigée au-delà du contour ; la zone de montagne enneigée, au nord-est, a des contreforts plus hauts que les autres zones. Les anciennes routes inventées (rocades, liaisons, cols) ont été retirées : seules les routes de l'image existent.
- **Relief et parois** : en montagne, la route passe dans des vallées et monte ou descend sur 300 m de dénivelé, à moins de 10 % de pente. Là où elle coupe la pente : paroi rocheuse et blocs d'éboulis côté montagne, glissière côté vide. La roche raide arrête la voiture. Le terrain est maillé finement près des routes et ne passe jamais par-dessus. Les emplacements des planques et ateliers sont figés dans `HIDE_PINS` et `ATL_PINS`.
- **Arbres** : 218 000 arbres, 16 modèles 3D générés par le code (3 sapins, 3 pins, 5 feuillus, 2 bouleaux, 3 arbustes secs), plus 3 palmiers en ville. Trois niveaux de détail avec fondu : modèle détaillé à moins de 50 m, allégé jusqu'à 130 m, puis image du modèle tournée vers la caméra. Peuplements par essence, bosquets et trouées au bord des routes, neige sur le dessus des branches en montagne (`TREE_VARS`, `treeModel`, `bakeTrees`, `updateTrees`).
- **Herbe et sous-bois** : brins en 3D autour de la caméra (moins de 23 m), touffes jusqu'à 72 m, puis le sol de même teinte. Hautes herbes au bord des routes, fleurs, cailloux, 36 000 buissons, 24 000 touffes hautes, 2 700 souches. Vent par vagues, herbe couchée par les roues qui se relève en une dizaine de secondes (bloc « HERBE », `updateTufts`).
- **Réseau électrique** : 3 200 poteaux en bois ou en béton (isolateurs, transformateurs, haubans), trois grandes lignes de 73 pylônes en treillis entre les villes. Câbles tendus par leur poids, accrochés aux isolateurs, d'épaisseur stable à l'écran ; tranchées dégagées dans la forêt. Poteaux et pylônes sont solides.
- **Éclairage** : 2 000 lampadaires, en ville, sur la rocade et aux carrefours. La nuit, les 12 plus proches éclairent vraiment la route, le sol, les murs et les voitures (`LAMPS`, `updateLamps`, bloc « RÉSEAU ÉLECTRIQUE ET ÉCLAIRAGE »).
- **Villes** : 4 villes posées sur un terrain aplani : **Saqr City** (centre d'affaires aux tours de verre, dont une tour emblème de 318 m), **Al Waha** et **Qasr Al Sahra** sont dessinées par le jeu ; **Port Rimal** est une vraie ville en 3D (fichier ``ville.glb``, environ 1,2 × 1 km, en colline : ses rues montent de 6 à 45 m). Elle est posée à côté de la rocade intermédiaire ; le terrain épouse son sol, on y roule sur ses rues et rampes, et ses immeubles arrêtent la voiture (sol et murs relevés dans le modèle au chargement, sur une grille de 2 m). Ses 57 rues (axes relevés dans le modèle, avec la hauteur de la chaussée) font partie du réseau du jeu : adhérence de route, GPS, mini-carte et trafic, qui y roule à 40-55 km/h et suit les rues de carrefour en carrefour. Le centre, vide dans le modèle d'origine (une colline d'herbe), est devenu un quartier : sol lisse au niveau des rues voisines, 8 rues nouvelles qui prolongent les impasses, et des immeubles habillés comme ceux des autres villes ; les façades floues du modèle ont été remplacées par des façades nettes. En plus de la bretelle de l'est, 4 routes de raccordement relient des sorties de la ville au réseau du comté, en pente douce (9 % au plus) avec le terrain retaillé dessous. Les panneaux à chevrons qui fermaient les rues dans le décor d'origine ont été retirés. Les villes dessinées ont une grille de rues reliée au réseau (GPS et trafic compris) et des quartiers reconnaissables : affaires, habitations, zone industrielle. Immeubles de formes et de hauteurs variées, avec rez-de-chaussée, vitrines, enseignes inventées, balcons et toits équipés ; derrière les vitres, les pièces ont un vrai volume. Dans les rues : trottoirs à bordure, feux tricolores respectés par le trafic, panneaux, arbres, bancs, voitures garées, places et parkings. La nuit, les fenêtres s'allument au hasard, les enseignes s'éclairent et se reflètent sur la route mouillée. Les immeubles arrêtent la voiture. Les villes et leurs immeubles apparaissent sur la mini-carte et la grande carte, et leur nom s'affiche quand tu y entres.
- **Rendu** : post-traitement de l'image : halo lumineux (bloom) sur 3 niveaux de flou, plus fort la nuit ; étalonnage selon la zone traversée (chaud au désert, froid en montagne, vert doux en forêt) et l'heure ; contraste filmique, vignette, grain très léger ; en mode complet, flou radial de vitesse au-delà de 140 km/h et aberration chromatique sur les bords à la nitro. Réglage : `renderFrame`, `fxUpdate`.
- **Décor** : nuages volumétriques calculés au chargement (cumulus et cirrus éclairés par le soleil), brume qui s'éclaircit avec l'altitude, chaîne de montagnes continue autour du comté (forêts, roche, neige selon l'altitude et la pente), cactus du désert, arbres peints (épicéas, pins, feuillus d'automne, bouleaux ; givrés dans la zone de montagne) qui bougent dans le vent, buissons et herbes hautes au bord des routes, lacs qui reflètent le ciel.
- **Conduite** : physique à deux essieux. Chaque pneu (avant, arrière) a sa force latérale qui monte avec l'angle de dérive, plafonne puis retombe un peu en glisse ; la charge passe sur l'avant au freinage et sur l'arrière à l'accélération ; un pneu qui pousse ou qui freine tient moins en latéral. En appui, la voiture tourne vite et précisément et sous-vire légèrement à la limite. Volant vif à basse vitesse, plus doux à haute vitesse ; freins puissants ; boîte automatique ; nitro. **Drift** : frein à main (`Espace`) en braquant, ou un coup de frein en entrée de virage. Accélérateur enfoncé, la glisse tient : braquer vers le virage creuse l'angle et resserre la trajectoire, volant au centre la glisse s'éteint en douceur, contre-braquer redresse. Aides arcade : contre-braquage automatique, anti-tête-à-queue, contrôle de stabilité hors drift (pas de tête-à-queue en braquant à fond à 300 km/h). Adhérence réduite hors route, sous la pluie et dans la neige. Réglage : `stepPlayer` (`index.html`).
- **Rendu de ma voiture** : vernis et paillettes, reflets de la route et d'un décor qui défile (immeubles, arbres ou dunes selon la zone, `patchCarSkin`), vitres teintées dont le reflet se renforce de biais, habitacle visible, disques percés qui rougissent aux gros freinages, ombre de contact. Les pièces confondues dans certains fichiers (vitres, calandre, carbone de l'AMG) retrouvent leur matière (`CAR_LOOK`).
- **Feux** : feux de croisement à coupure nette, pleins phares automatiques la nuit hors des villes, feux arrière et stop, feux de recul, clignotants automatiques à faible allure. Ils éclairent vraiment la route et le décor (`CARL`, `carLights`), sans lumière Three.js en plus.
- **Roues, surfaces et effets** : chaque roue suit le sol sous elle (`WHL`) pendant que la caisse plonge, se cabre et penche. Bitume, dalles, herbe, sable et neige ont chacun leur accroche et leur freinage. Fumée de pneus, poussière, neige, projections d'eau, mottes et étincelles sont dessinées en un seul appel (`FXP`), les traces de pneus aussi (`SKID`).
- **Caméra** : elle recule avec la vitesse, ne tremble plus en roulant (secousse seulement après un choc) et se rapproche devant un mur ou une bosse au lieu de les traverser (`camClear`).
- **Trafic** : 14 petites voitures du quotidien en 5 modèles (citadine, compacte, berline, break, ludospace), aux couleurs courantes, avec vitres, jantes, passages de roues, feux, rétroviseurs, joints de portes et plaques. Elles sont posées sur leurs 4 roues avec une ombre de contact : les roues tournent, les roues avant braquent et la caisse bouge sur sa suspension. Elles gardent leurs distances (une voiture qui en rattrape une autre ralentit derrière elle), tournent aux carrefours sans saut de position et font demi-tour au bout d'une impasse. Les chaussées ne sont plus surélevées selon leur numéro (jusqu'à près d'un mètre sur les dernières routes) : voitures du trafic, police et joueur sont posés à fleur de route au lieu de s'y enfoncer. À Port Rimal, la voiture suit la hauteur de la rue sous les ponts et passerelles (au lieu d'être projetée dessus ou bloquée), les murs relevés dans le modèle n'arrêtent plus la voiture sur la chaussée, la pente prise en compte est celle du sol réel, et les rampes impossibles relevées dans le fichier sont corrigées.
- **Séries de points** : haute vitesse (plus de 250 km/h), drift, frôlement du trafic, contresens et radars alimentent une série. Le multiplicateur monte jusqu'à ×5, puis la série est encaissée en SP après 4 s sans figure. Un accident la fait perdre.
- **Chaussée lisse** : la hauteur sous la voiture est lue en continu sur le profil de la route (plus de petits creux tous les 8 m), les sommets et les creux sont arrondis, et une suspension verticale amortit les raccords.
- **Carrefours et marquages** : 120 carrefours reconstruits d'un seul tenant (coins arrondis, lignes de stop, flèches, passages piétons et trottoirs arrondis en ville). Le marquage est calculé au pixel : net de près comme de loin. Le bitume ne répète plus son motif, devient mouillé sous la pluie, et la nuit les plots, balises et panneaux de virage renvoient la lumière.
- **Radars** : 20 radars à flasher, avec ta meilleure vitesse mémorisée.
- **Police** : les voitures de police roulent dans le trafic comme les civiles, mais bien moins nombreuses : 2 patrouilles au départ, une de plus après chaque fuite réussie (4 au plus). Ce sont des intercepteurs dessinés pour elles (caisse basse et large, livrée noire à portières blanches, bandeau bleu liseré rouge, « POLICE » sur les portières, le capot et le coffre, toit blanc numéroté, pare-buffle, rampe à LED à séquences de flash, flashs dans la calandre et la lunette, projecteur, antenne, becquet). **Dès qu'une patrouille passe près de toi (moins de 50 m), elle te prend en chasse** (aussi si tu la percutes, si elle te voit à plus de 160 km/h, ou parfois quand un radar te flashe à plus de 250 km/h). Les poursuivants suivent les routes par le plus court chemin jusqu'à toi (recalculé en continu), freinent avant les virages, foncent droit sur toi de près, se dégagent seuls s'ils sont bloqués et ne traversent pas le trafic. Le niveau de recherche (1 à 5) monte toutes les 45 s et fait venir des renforts plus rapides. Une prime grossit pendant la poursuite (durée, niveau, séries, voitures de police neutralisées en les percutant fort). Reste à plus de 330 m de toutes les voitures de police assez longtemps pour les semer et encaisser la prime ; elles retournent alors patrouiller (15 s de répit). Presque à l'arrêt à côté d'elles, ou voiture détruite : arrêté (prime perdue, amende, retour au garage). Les planques sont fermées tant que la police te poursuit.
- **Défis chronométrés** : 6 défis repérés par une colonne de lumière (et sur les cartes) : 3 sprints avec points de passage, 2 zones de drift (60 s pour marquer un maximum de points sans sortir de la zone) et 1 radar de tronçon (vitesse moyenne sur 2 km, départ lancé). Arrête-toi sur le départ et appuie sur `E` : compte à rebours, portiques lumineux, parcours tracé sur la mini-carte, objectifs bronze / argent / or. Chaque médaille rapporte des SP (400, 800, 1 500), une seule fois ; le record est mémorisé.
- **Courses contre des rivaux** : 4 courses, une par zone (Grand Prix des Villes, Course des Dunes, Rallye de la Forêt, Montée du Col), contre 3 rivaux (Razor, Nova, Kaze). Départ arrêté avec compte à rebours, portes à franchir, position en direct sur le HUD et rivaux sur la mini-carte. Les rivaux suivent la vitesse que permet chaque virage, doublent en changeant de file, et restent au contact (un peu d'aspiration quand ils sont derrière, un peu de retenue loin devant). Leur niveau monte avec le niveau pilote. 1er = or, 2e = argent, 3e = bronze, avec 2,5 fois plus de SP qu'un défi chronométré. Lancement : touche `E` sur le départ (colonne de lumière rose). Réglages : `EVENT_DEFS`, `raceStep`.
- **Jour, nuit et météo** : la lumière passe de la fin de journée au crépuscule, à la nuit (ciel étoilé, clair de lune, phares plus puissants) puis à l'aube (cycle de 14 minutes). La pluie arrive et repart : rideau de pluie, ciel couvert, brume plus épaisse et adhérence réduite de 20 %.
- **Dégâts visibles** : chaque choc enfonce la carrosserie à l'endroit touché, avec la peinture arrachée autour ; rouler hors de la route (et sous la pluie) salit le bas de caisse ; une voiture très abîmée fume. Elle est réparée quand elle est détruite et au retour au garage.
- **Mode photo** (`P`) : le jeu se fige, la caméra tourne librement autour de la voiture (souris, clavier ou manette), 6 filtres (naturel, noir et blanc, sépia, vif, cinéma, rétro), et `Entrée` enregistre la photo en PNG.
- **Succès et défis du jour** (garage → « Succès et défis du jour ») : 16 succès qui rapportent des SP (semer la police au niveau 5, or à tous les défis, 100 km parcourus, 25 km de nuit…), et chaque jour 3 défis tirés au sort (distance, drift, poursuites, défis chronométrés…), comptés depuis minuit. Le même écran montre tes médailles et records des défis chronométrés.
- **Ateliers** : 4 stations-service le long des routes, qui servent d'atelier : auvent blanc et rouge sur 4 piliers, pompes, caisson « GAS » rouge sur l'auvent et grand panneau « GAS » sur mât, clôture en bois, fûts orange et blancs, pneus, fanion. Roule jusque sous l'auvent : la voiture est réparée à 100 %, les dégâts visibles disparaissent et la nitro est pleine, sans quitter la partie (même pendant une poursuite). Chaque atelier sert de nouveau au bout de 20 s. Ils ne sont pas indiqués sur les cartes : il faut les trouver en roulant. Les emplacements sont choisis au lancement (ligne droite, terrain plat, loin des villes, des lacs, des autres routes et des planques) ; les noms sont dans `ATL_NAMES`, le délai dans `atelierService` et le décor dans `ST` (`index.html`).
- **Planques** : 24 planques réparties sur tout le comté (au moins 2,5 km entre deux, sauf les 6 d'origine), nommées d'après leur zone (forêt, montagne, désert, villes). « Quitter le garage » ouvre l'onglet Carte : clique sur la planque d'où tu veux partir, ou appuie sur Entrée pour une planque tirée au hasard. Tu pars sur le parvis, face à la route. Les 18 planques ajoutées sont placées au lancement (ligne droite, terrain plat, loin des villes, des lacs et des autres routes), chacune le plus loin possible des autres ; nombre et écart dans `HIDE_MAX` / `HIDE_GAP`, noms par zone dans `HIDE_EXTRA` (`index.html`). Pour rentrer au garage, touche la ligne verte peinte au sol devant la porte d'une autre planque (ou de la même, une fois que tu t'en es éloigné de 70 m).
- **Niveau d'alerte et niveau pilote** : en haut à droite du garage (et du HUD), la flamme orange est le niveau d'alerte de la voiture choisie (1 à 5, propre à chaque voiture) : quand tu sèmes la police à un niveau de recherche plus haut, la voiture le garde ; si tu te fais arrêter, il retombe à 1. Le chiffre dans le rond est ton niveau pilote (il monte en terminant les Speedlistes).
- **GPS** : la mini-carte montre le relief, les forêts, les lacs, les villes et les routes, et trace en vert l'itinéraire par la route jusqu'à la planque la plus proche. Elle dézoome quand tu vas vite.
- **Interface** : mini-carte GPS, compte-tours avec rapport et vitesse, jauge de nitro, état de la voiture, SP, série en cours et objectifs de la Speedliste.
- **6 voitures** (onglet « Changer de voiture » du garage, une vignette par modèle) : la Ferrari est offerte, les autres ont un cadenas jusqu'au **niveau pilote** qui les débloque, puis s'achètent en SP : Mercedes-AMG GT3 (niveau 2, 4 000 SP), McLaren P1 (niveau 3, 8 000 SP), Aventador SVJ (niveau 4, 15 000 SP), Veneno (niveau 5, 25 000 SP), Koenigsegg One:1 (niveau 6, 40 000 SP). Le niveau pilote monte de 1 chaque fois qu'une Speedliste est terminée (tous ses objectifs), au retour au garage : une animation montre le nouveau niveau, puis chaque voiture débloquée est présentée (avant, côté gauche, arrière, côté droit, puis toute la voiture). La Speedliste terminée repart alors de zéro pour pouvoir être rejouée. Chaque voiture a sa propre couleur (SF90 rouge, AMG blanc sur sa déco rouge, P1 orange, SVJ vert, Veneno gris, Koenigsegg bleu), modifiable voiture par voiture dans « Peinture ». La voiture survolée s'affiche en 3D, `Entrée` ou un 2e clic l'achète ou la choisit, et le choix est mémorisé. Fichiers des modèles 3D :
  - **Ferrari SF90 Spider** : `ferrari.glb` ;
  - **Lamborghini Aventador SVJ** : `cars/aventador.glb` ;
  - **Lamborghini Veneno** : `cars/veneno.glb` ;
  - **McLaren P1** : `cars/p1.glb` ;
  - **Mercedes-AMG GT3** : `cars/amg-gt3.glb`.

  Les modèles 3D (voitures, trafic et ville) sont compressés (géométrie Meshopt sans perte, textures WebP) : le décodeur est dans `lib/meshopt_decoder.js`. Seule la voiture choisie est téléchargée. Au chargement, ses morceaux sont regroupés par matière pour rester fluide ; les roues tournent et braquent, les étriers restent fixes, les feux arrière s'allument au freinage et la peinture suit la couleur choisie au garage. La page doit être servie par un serveur (GitHub Pages, ou « Live Server » dans VS Code) : ouverte en double-cliquant, ou si le fichier manque, le jeu garde l'ancienne voiture dessinée (SAQR X1).
- **Garage** : menu style NFS Rivals avec la voiture choisie en 3D, les Speedlistes (objectifs à remplir en roulant), les améliorations (moteur, turbo, pneus, nitro) à payer en SP, et deux pages : **Carte** (touche `A` ou L1) et **Garage** (touche `E` ou R1).
  - **Carte** (aussi ouverte par « Quitter le garage », ou en cliquant sur l'onglet) : carte du territoire avec un curseur en réticule ; les noms des planques s'affichent au survol ou en zoomant. Clique sur une planque (ou vise-la au clavier et appuie sur Entrée), le jeu demande « Apparaître ici ? » et la sortie démarre dans cette planque. Molette pour zoomer, glisser pour déplacer.
  - **Personnaliser la voiture** (réglages propres à chaque voiture) : peinture (10 couleurs), finition (brillant, métallisé, nacré, satiné, mat, chrome), motif peint (double bande, bande centrale, bandes latérales, toit contrasté, bas de caisse) et sa couleur, couleur des étriers de frein, teinte des jantes, teinte des vitres, néons sous caisse (7 couleurs), et retour à l'origine.
  - **Plaque d'immatriculation** : texte de 8 caractères et style (Dubaï, européenne, américaine, noire, jaune de course), posée à l'arrière de toutes les voitures (et à l'avant de la McLaren).
- **Sauvegarde** : SP, améliorations, Speedliste, radars, couleur, statistiques, succès, défis du jour et records des défis chronométrés sont mémorisés dans le navigateur (`localStorage`). Le bouton « Réinitialiser ma progression » du garage remet tout à zéro.

## Régler le jeu

Dans le script de `index.html` :

- `hills`, `ridged`, `zoneRelief` et `hAt` : relief du terrain et des montagnes ; `CARTE`, `sdfAt` et `zoneW` : contour et zones.
- `ringPts`, `linkRoad` et `makeRoad` : tracé des routes.
- `cloudMat` : forme et éclairage des nuages (`CLOUD_Q` règle leur finesse).
- `paintTreeAtlas` : dessin des arbres.
- `stepPlayer` : physique de la voiture (accélération, adhérence `mu`, braquage, frein à main).
- `SPEEDLISTS` : objectifs et récompenses.
- `spawnTraffic` : trafic.
- `COP_V`, `copStep`, `copAI` et `gpCopInit` : police (vitesse des poursuivants selon le niveau, détection de près, itinéraire par les routes, arrestation, semer, modèle de la voiture).
- `EVENT_DEFS` et `evSetup` : défis chronométrés (parcours, objectifs des médailles).
- `CYCLE`, `dayOf` et `envStep` : jour, nuit et météo.
- `ACH` et `DAILY_POOL` : succès et défis du jour.

## Performances

- Décor fixe (terrain, routes, arbres, planques, mobilier) figé après la construction : ses matrices ne sont plus recalculées à chaque image.
- Terrain lointain regroupé par blocs de 4 × 4 dalles ; routes masquées au-delà de 6,5 km (12 km en altitude), là où la brume les cache.
- Glissières, poteaux, lampadaires, poteaux électriques et balises découpés en blocs de 1 km, triés hors champ et masqués au loin.
- Terrain fin et herbe 3D calculés petit à petit pendant la conduite (pas d'à-coup à grande vitesse).
- Routes lointaines fusionnées par 4 tronçons (≈ 1,5 km) avec leurs glissières ; maillages fixes de même matière (trottoirs, bordures, immeubles, parvis, lacs) fusionnés par carré de 1 km (`mergeStatic`).
- Antialiasing fait une seule fois, dans la cible de rendu multiéchantillonnée (aussi quand les effets visuels sont désactivés).
- Résolution dynamique : sous 49 images/s, le rendu devient un peu moins fin (jusqu'à 55 %), puis remonte (`dynRes`).
- Chargement plus rapide : cache des hauteurs du terrain, mini-carte de la ville dessinée plus vite, pas d'attente sur la compilation des shaders.

