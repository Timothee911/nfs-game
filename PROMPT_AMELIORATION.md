# Prompt : améliorer tout le jeu

> À copier-coller en entier dans une nouvelle conversation, ou une étape à la fois (« Fais l'étape 1 »).

---

Tu travailles sur mon jeu de voiture en monde ouvert (dépôt `timothee911/nfs-game`, tout le jeu est dans `index.html`, Three.js r128). Je veux qu'il devienne beau, fluide et agréable à conduire. Améliore ce qui existe, sans rien casser et sans retirer de contenu.

## Règles

- Lis d'abord le code et le `README.md`, puis fais des captures d'écran « avant » : route de campagne, forêt, montagne, désert, ville, de jour et de nuit.
- Fais **une étape à la fois**, dans l'ordre ci-dessous. À la fin de chaque étape : teste, montre-moi des captures avant / après prises au même endroit, fais un commit, puis passe à la suivante.
- Garde la carte, le tracé des routes, les zones, les 24 planques, la sauvegarde, les missions, la police et l'interface.
- Le jeu garde sa propre identité : ne copie pas les marques, les cartes, les musiques ou les modèles d'un jeu existant. N'utilise que des textures, sons et modèles créés pour le jeu ou libres de droits, et note leur source dans le `README.md`.
- Écris l'interface et les commentaires en français.
- Ne mets en ligne sur `main` que si je te le demande.

## Étape 1 : la piste (faite, sauf quelques raccords de la ville 3D)

Le sol sous la voiture vient d'être lissé (`mcorrAt`, `roadLift`, `playerGround`, suspension dans `stepPlayer`). Ne reviens pas en arrière.

- Bitume réaliste : grain fin, traces de pneus, réparations, bords usés, reflets quand il pleut. Aucune répétition visible de la texture.
- Marquages nets de près comme de loin, qui ne clignotent pas : lignes, flèches, passages piétons, lignes de stop aux carrefours.
- Carrefours propres : pas de routes qui se chevauchent, de lignes qui se croisent ou de surface qui scintille.
- Bords de route : accotement en gravier fondu dans l'herbe, bordures en ville, glissières continues avec des extrémités finies.
- **Reste à faire :** dans la ville 3D, les raccords des rues n° 187 à 192 avec le modèle (rampes en place, mais trottoirs et terrain encore irréguliers autour, surtout rue n° 187).
- Garde des virages lisibles à grande vitesse : panneaux de virage, balises, réflecteurs la nuit.

## Étape 2 : montagnes et dénivelés (faite)

- Montagnes crédibles : crêtes, vallées, falaises, éboulis. Pas de bosses rondes ni de pointes isolées.
- Matières selon la pente et l'altitude : herbe, terre, roche, neige, avec des transitions irrégulières et sans texture étirée sur les parois.
- Vraies montées et descentes sur la route, avec des sommets et des creux arrondis. Pente maximale d'environ 10 %.
- Talus naturels là où la route coupe la montagne : paroi rocheuse côté montagne, mur ou glissière côté vide.
- Horizon profond : plusieurs plans de montagnes, brume légère avec la distance, aucun bord de carte visible.

## Étape 3 : arbres

Les sapins ressemblent aujourd'hui à des étages empilés. Refais-les (`paintTreeAtlas`, `crossGeo`, `plant`).

- Au moins 4 espèces avec 3 variantes chacune : sapin, pin, feuillu, palmier, plus un arbuste sec pour le désert.
- Tronc et branches visibles de près, silhouette irrégulière, feuillage détaillé, couleurs, tailles et inclinaisons variées.
- Trois niveaux de détail (près, moyen, loin) avec un fondu, sans apparition brusque.
- Léger mouvement dans le vent, ombres douces au sol, neige posée sur les branches en montagne.
- Répartition naturelle : bosquets, clairières, lisières. Aucun arbre sur la route ou dans un bâtiment.

## Étape 4 : herbe et végétation basse

- Herbe dense près de la voiture, qui se fond dans la couleur du sol au loin (`tuftTile`, `updateTufts`).
- Brins fins et variés, hautes herbes au bord des routes, fleurs, buissons, cailloux, souches.
- Mouvement dans le vent, et herbe couchée au passage de la voiture.
- Aucun carré visible, aucune herbe qui surgit d'un coup, aucune herbe sur le bitume.

## Étape 5 : poteaux, câbles et fils électriques

- Poteaux en bois et en béton avec traverses, isolateurs et parfois un transformateur. Pylônes métalliques pour les grandes lignes.
- Câbles en vraie courbe tendue par leur poids, accrochés exactement aux isolateurs, avec une épaisseur stable à l'écran : ils ne doivent ni clignoter ni disparaître (`wires` utilise aujourd'hui des lignes simples).
- Espacement régulier, ligne qui suit la route et le relief, aucun poteau sur la chaussée, aucun câble qui traverse un arbre ou un immeuble.
- Lampadaires en ville et aux carrefours, avec une vraie lumière la nuit.

## Étape 6 : villes

- Immeubles variés en hauteur, en forme et en façade, avec rez-de-chaussée, vitrines, enseignes inventées, balcons et toits équipés.
- Façades nettes : les textures actuelles sont floues et étirées de près.
- Rues vivantes : trottoirs propres, feux qui fonctionnent, panneaux, arbres, bancs, voitures garées, places et parkings.
- La nuit : fenêtres allumées au hasard, enseignes lumineuses, reflets sur la route mouillée.
- Quartiers reconnaissables : centre d'affaires, habitations, zone industrielle.
- Corrige les défauts de sol de la ville 3D : rue n° 175 (la voiture y reste bloquée), rue n° 188 (saut de hauteur d'environ 16 m), rue n° 142 (rebord de près de 10 m au départ), rues n° 144 et 178 (marches de près de 3 m).

## Étape 7 : ma voiture

- Peinture avec vernis et reflets réalistes, vitres teintées, jantes, disques et étriers visibles, intérieur visible.
- Phares, feux stop, feux de recul et clignotants qui éclairent vraiment.
- Les quatre roues touchent toujours le sol et suivent la route. La caisse plonge au freinage, se cabre à l'accélération et penche en virage, avec mesure.
- Conduite précise : direction progressive, stable à 300 km/h, dérapage facile à lancer et à rattraper, freinage puissant, différence nette entre bitume, herbe et neige.
- Caméra douce, sans tremblement, qui recule un peu avec la vitesse et ne traverse jamais un mur ou le sol.
- Fumée de pneus, traces au sol, poussière hors route, projections d'eau et étincelles.

## Étape 8 : bruit de ma voiture

Reprends le son du moteur (`startAudio`, `updateAudio`, `playStarter`).

- Son plein et crédible, qui suit le régime et l'accélérateur : ralenti, montée, pleine charge, rupteur. Pas de bourdonnement synthétique ni de boucle qui s'entend.
- Vrais passages de vitesse : courte coupure, chute de régime, reprise.
- Échappement qui claque au lever de pied, turbo ou compresseur selon la voiture, nitro.
- Une sonorité différente pour chaque voiture, modifiée par les améliorations du garage.
- Pneus, vent, pluie, gravier, chocs, écho dans les tunnels et entre les immeubles.
- Volumes équilibrés, sans saturation ni craquement, avec des réglages séparés : moteur, effets, musique.

## Étape 9 : lumière et ambiance

- Lumière cohérente selon l'heure : aube, journée, coucher de soleil, nuit. Ombres douces et stables, noirs jamais bouchés.
- Ciel avec de vrais nuages, brume, étoiles et lune.
- Pluie, neige et brouillard qui changent aussi la route et l'adhérence.
- Effets d'image discrets : le flou de vitesse ne doit pas gêner la lecture de la route.

## Étape 10 : fluidité

- Objectif : 60 images par seconde sur un ordinateur portable ordinaire, 30 au minimum sur un ordinateur modeste.
- Aucun à-coup quand le décor se charge, même à 300 km/h : étale le travail sur plusieurs images.
- Ne dépasse pas environ 250 appels de dessin sur route et 450 en ville, hors ombres. Les optimisations en place doivent rester (`mergeStatic`, `propChunks`, `roadChunks`, `dynRes`).
- Réglage de qualité Bas / Moyen / Élevé / Automatique dans les options.
- Chargement plus court, avec une vraie barre de progression.

## Étape 11 : petits bugs et finitions

- Parcours toutes les routes avec un test automatique. Relève et corrige les blocages, sauts, murs invisibles, objets flottants ou enfoncés et surfaces qui scintillent.
- Circulation : pas de voitures qui se traversent, se bloquent, apparaissent sous mes yeux ou roulent à côté de la route.
- Police : elle suit la route, contourne les obstacles et arrête la poursuite quand je la sème. Vérifie que le niveau d'alerte monte après une poursuite et revient à 1 après une arrestation.
- Interface lisible sur toutes les tailles d'écran, sans texte qui se superpose.
- Aucune erreur dans la console du navigateur.

## Comment vérifier

Pour chaque étape, donne-moi des résultats mesurés et non une impression :

- captures avant / après au même endroit et à la même heure ;
- sur les routes de la carte, à 200 km/h : secousse verticale moyenne de 0,2 g ou moins, et moins de 2 cm d'écart entre la voiture et la route affichée ;
- nombre d'appels de dessin, de triangles et d'à-coups de plus de 16 ms, comparé à avant ;
- liste des routes testées et des problèmes restants.

Si tu ne peux pas vérifier quelque chose (par exemple le son ou les images par seconde réelles), dis-le clairement et explique-moi comment le tester.

Commence par l'étape 1.
