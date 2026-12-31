# Dernier Bunker

**Jouer en ligne : https://bi-cell44.github.io/Bunker3D/**

Un jeu gratuit de T&A Studio, une petite équipe bénévole qui fait aussi [Turf Hockey 3D](https://bi-cell44.github.io/hockey-en-ligne/), [Gangstamen](https://bi-cell44.github.io/Gangstamen/) et [Cube Adventure](https://bi-cell44.github.io/Cube-Adventure/). Tes retours et ton soutien nous encouragent et paient les jetons d’IA, les modèles 3D et un hébergement pour de futures parties en ligne entre amis : [Ko-fi](https://ko-fi.com/tandastudio) · idées, remarques et bugs : jeu.bunker3d@gmail.com.

Jeu de défense en 3D qui se joue dans le navigateur (Three.js, un seul fichier `index.html`).

## Jouer

Ouvre `index.html` dans un navigateur récent. Une connexion internet est nécessaire pour charger Three.js et les polices.

## Modes

- **Défendre** : tiens ton bunker face aux vagues de monstres en posant murs, pièges et tourelles.
- **Attaquer** : détruis un bunker gardé par des monstres en envoyant soldats et véhicules.
- **Tranchée** : deux armées face à face, chacune avec son bunker, sa tranchée et son générateur d’unités.

Options du menu : difficulté (facile, moyen, difficile), avec ou sans véhicules, ambiance sombre ou joyeuse.

## Multijoueur

- **2 joueurs sur le même écran** (menu « Joueurs ») : en équipe dans les 3 modes, ou en duel en Tranchée (le joueur 2 a sa propre armée en face). Chaque joueur a son argent, sa boutique, ses améliorations, ses blocs, ses unités et, en Tranchée, son générateur et sa réserve. Les pièces d’un ennemi vont à celui qui l’a tué (partagées si c’est un piège).
- **Joueur 2 au clavier** : flèches pour bouger, Ctrl droit (ou 0 du pavé) pour tirer avec visée automatique ; pavé 4/6 choisir, 5 utiliser, 2 envoyer en défense, 7 vague / tous à l’attaque, 8 boutique.
- **Manettes** (les deux joueurs) : stick gauche bouger, stick droit ou gâchette tirer, LB/RB choisir, A envoyer une unité ou poser le bloc choisi (clique d’abord sur un bloc dans ton panneau), B en défense ou annuler le bloc, X vague / tous à l’attaque, Y boutique, Start pause. Une seule manette à 2 joueurs : elle va au joueur 2 ; deux manettes : une chacun.
- **Caméra à 2 joueurs** (menu ou pause) : écran coupé en deux (une moitié par joueur), écran fixe sur tout le terrain, ou zoom automatique selon la distance entre les joueurs.
- **En ligne entre deux appareils** (sur claude.ai, l’artifact doit être partagé avec l’autre joueur) : l’un clique « Créer une partie » et donne le code à 4 caractères, l’autre l’entre et clique « Rejoindre ». L’hôte choisit le mode et lance la partie. L’invité a sa propre barre, sa boutique et son argent.

## Armes

12 armes à acheter dans la boutique (onglet Armes, classées Commune, Rare, Épique, Légendaire) : fusil, arbalète, fusil à pompe, pistolet laser, mitrailleuse, canon à glace (ralentit), fusil de précision, lance-flammes, fusil éclair (saute sur 3 ennemis), lance-grenades, lance-roquettes et minigun. Change d’arme avec R (joueur 2 : 3 du pavé, manette : haut/bas de la croix, tactile : touche le nom de l’arme sous ta barre de vie).

## Fusion d’armes

Onglet Fusion de la boutique : choisis 2 armes que tu possèdes (pas le fusil de base). Elles disparaissent et deviennent une arme Fusion qui garde les pouvoirs des deux, en plus fort (55 fusions possibles).

## Unités

Soldats : fantassin, sapeur, bélier, lance-flammes, médecin, mortier, éclaireur, gardien, Nova, tireur d’élite, grenadier, porte-bouclier, mitrailleur, commando, chasseur, brancardier (les derniers se choisissent dans la barre du bas).
Véhicules : jeep, camion de soldats, tank, hélicoptère, bulldozer, lance-roquettes, ambulance, patrouille, hélicoptère médical, moto, drone de combat, blindé de transport, artillerie, tank Mammouth.

## Commandes

- ZQSD / WASD ou flèches : se déplacer
- Clic gauche : tirer
- 1 à 9 : choisir un bloc, un soldat ou une unité de la réserve
- Maj + 1 à 9 : véhicules (ou blocs en mode Tranchée)
- E : boutique · Entrée : vague suivante · Échap : pause · M : son
- Jouable aussi au tactile (joysticks à l’écran)

## Renforts et drone

- En Assaut, B et N envoient le Chasseur et le Brancardier. Maj + B et Maj + N envoient le Fourgon et la Chenillette en Assaut et en Défense. Sur mobile, fais défiler la barre des unités horizontalement.

- En Assaut, les touches 7, 8 et 9 envoient l’Éclaireur, le Gardien et Nova. Avec les véhicules activés, Maj + 8 et Maj + 9 envoient le véhicule de patrouille et l’hélicoptère médical en Assaut et en Défense. Ces renforts rejoignent aussi le tirage progressif en Tranchée.
- Déplace le petit joystick à droite ou utilise I, J, K et L pour lancer et piloter le drone. Le deuxième joueur local utilise T, F, G et H. Le drone reste sur place quand tu relâches la commande. Il explose au contact d’une unité ennemie ou après 6 secondes, puis se recharge en 9 secondes.
- Une seule arme tire à la fois : celle « En main ». Appuie sur R ou touche le nom de l’arme pour en changer. Pour combiner deux armes, utilise l’onglet Fusion de la boutique.

## Difficulté

- Dans le menu, la difficulté se règle sur une droite graduée de 0 % (Facile) à 100 % (l’ancien niveau Difficile), par pas de 5 %. Points de vie, vitesse, dégâts, nombre d’ennemis et pièces de départ évoluent progressivement.

## Mode 4 bunkers

- Quatre bunkers sont placés aux coins d’une tranchée en croix. Le tien, en bleu, est en haut à gauche. Les bunkers Rouge, Vert et Violet sont dirigés par l’ordinateur.
- Les bunkers ordinateur s’attaquent entre eux et peuvent aussi t’attaquer. Ils changent de cible de temps en temps.
- Quand tu touches « Tous à l’attaque » (ou « À l’attaque » sur une unité), une fenêtre te demande quel bunker attaquer. À la manette, X choisit le bunker suivant et lance l’attaque.
- Chaque bunker ennemi a sa propre barre de vie, en haut de l’écran et au-dessus du bunker : Rouge 2500 PV, Vert 3200 PV et Violet 4000 PV (selon la difficulté).
- Chaque bunker ennemi détruit rapporte 80 pièces. Le dernier bunker debout gagne.
- Le bouton « Alliances » permet de s’allier à un bunker ordinateur. Le prix dépend de sa puissance (PV, unités et niveau du générateur) : plus l’allié est fort, plus l’alliance coûte cher. Un allié ne t’attaque plus, combat tes ennemis et vise de préférence ta cible. Dans la fenêtre Alliances, chaque allié a trois boutons : « Défends-moi » (ses unités viennent protéger ton bunker), « Attaque un bunker… » (tu choisis sa cible) et « Je te défends » (tes unités vont protéger son bunker). Tu peux rompre l’alliance à tout moment. Il doit toujours rester au moins un bunker ennemi.
- Tes alliés ne s’attaquent jamais entre eux.
- Le prix des alliances dépend aussi de la difficulté : moins cher en Facile, plus cher en Difficile.
- Quand un bunker ordinateur passe sous 40 % de ses PV, il demande de l’aide : soit il te propose une alliance à moitié prix (offre valable 20 secondes), soit il s’allie avec un autre bunker ordinateur pendant 2 minutes.
- Les unités cachées dans un escalier de tranchée sont maintenant visibles, et une unité attaquée riposte toujours contre son agresseur.

## Bombe atomique et combat aérien

- ☢ **Bombe atomique** : ultra méga rare. Elle fait 100 fois les dégâts du Tank Mammouth (14 000) dans un grand rayon. Le générateur peut en donner une très rarement (Tranchée et 4 bunkers), et la boutique la vend 2 500 pièces dans tous les modes (onglet des actions). Après l’achat (ou quand tu touches une bombe dans ta réserve), un grand cercle rouge suit ta souris : clique ou touche l’endroit où elle doit exploser. Échap ou « Annuler » garde la bombe pour plus tard, avec le bouton « ☢ Bombe atomique » pour viser de nouveau.
- **Tank atomique** : très rare dans le générateur. Il lance de petites bombes atomiques à longue portée.
- **Défense aérienne** : nouveau bloc (70 pièces) qui abat de loin les engins volants et les bombes atomiques.
- **Bombardier** : nouveau véhicule d’attaque aérienne (120 pièces) qui survole tout et largue des bombes.

## Entraînement et tableau des unités

- **Mode Entraînement** : pièces infinies, générateur au niveau maximum et bunkers qui se reconstruisent au lieu de tomber. À droite, les boutons « Soldats ennemis » et « Véhicules ennemis » allument ou éteignent les générateurs ennemis, et « Effacer les ennemis » vide le terrain.
- **Tableau des unités** : bouton dans le menu. Il montre le coût, les PV, les dégâts, la cadence, les dégâts par seconde, la portée, la vitesse et les capacités spéciales de chaque soldat, véhicule et monstre.
- **Supprimer des blocs** : en 4 bunkers (et en Entraînement), ce bouton permet d’enlever tes propres blocs. La moitié du prix est remboursée.

## Mode Îles

- Ton bunker et le bunker ennemi sont sur deux îles séparées par l’eau. Les soldats et véhicules au sol ne peuvent pas nager : seuls les engins volants passent au-dessus.
- Le générateur donne des **bateaux** dès le niveau 1. Touche un bateau de ta réserve pour le mettre à quai.
- Pour embarquer : touche le bateau, puis tes soldats ou véhicules sur ton île. Ils montent à bord tout seuls. Un bateau a 5 places.
- Un bateau chargé peut partir « À l’attaque » ou rester « En réserve ». « Tous à l’attaque » fait partir tous les bateaux chargés.
- À l’arrivée, les unités débarquent et attaquent le bunker ennemi, puis le bateau revient au quai.
- Si deux bateaux ennemis se croisent, ils s’arrêtent et les unités à bord se tirent dessus. Tes tirs peuvent aussi toucher et couler les bateaux ennemis.
- Le bouton « Changer de rive » fait passer ton personnage d’une île à l’autre.
- L’ordinateur a ses propres bateaux et débarque sur ton île.

## Mode Bunker

Traverse 12 salles et 28 secteurs. Franchis chaque grille verte pour accéder au secteur suivant. Selon la salle, tu emprunteras des escaliers, des couloirs ou des passages latéraux. Les monstres camouflés laissent une ombre au sol et réapparaissent au premier dégât ou quand un membre de ton groupe approche.

Les 130 adversaires rejoignent ton équipe une fois vaincus. Les anneaux bleus indiquent tes alliés et les rouges les ennemis. Les deux Titans apparaissent séparément, dans les salles 4 et 12.

Neuf recrues peuvent combattre à la fois. Seuls les survivants peuvent prendre le relais depuis la réserve. Ils conservent leurs blessures et les morts ne reviennent plus pendant la partie. Tu disposes de trois vies et tu réapparais au début du secteur en cours. La boutique reste accessible avec E.

## Villages

En Tranchée, Îles et 4 bunkers, chaque camp dispose de cinq maisons derrière son bunker. Chaque maison commence avec un villageois. Les familles doublent toutes les dix secondes de jeu. Un villageois a un seul point de vie. Sur le terrain, les villageois sont en 3D avec 32 apparences. Ils se tournent en marchant et entrent dans les maisons ou en sortent. Les modèles se simplifient au-delà de 300 habitants par village. Au-delà de 3 000, ils se déplacent sans animation des membres.

« Population » montre un portrait 2D par habitant, même pour les personnes à l’intérieur. Touche une zone pour l’agrandir. Avec 30 000 habitants, les 30 000 figurines tiennent sur une seule page. Au-delà de 65 536 habitants, utilise les flèches pour changer de page. La carte 3D simule jusqu’à 65 536 personnages par village. Le compteur conserve le total.

Le bouton « −1 hab. » ou « Retirer 1 villageois » enlève une personne de ton village à chaque pression.

Les enfants devenus adultes arrivent comme fantassins en plus du générateur habituel. Le rythme de recrutement augmente avec la population. Dans ton camp, les deux premiers gardent le village et les suivants rejoignent l’assaut. Les ordinateurs affectent trois gardes au village quand ils le peuvent et mobilisent jusqu’à sept défenseurs en fonction du nombre d’ennemis proches. Si le village est désert, son recrutement s’arrête. La victoire dépend toujours des bunkers adverses.

Sélectionne un soldat dans la réserve puis « Protéger le village ». Touche le compteur de population pour rappeler le soldat disponible le plus proche. À la manette, appuie sur le stick gauche (L3) pour un soldat en réserve. Les villages alliés et contrôlés par ordinateur suivent les mêmes règles.

## Menu et ordres de groupe

Dans **Options**, règle la difficulté, les véhicules, l’ambiance, les joueurs, la caméra et le jeu en ligne. Le choix **Villageois · Avec / Sans** s’applique à tous les camps dès la prochaine partie. Sans villageois, il reste le générateur classique. **Règles** présente les objectifs des sept modes.

En partie, appuie sur **Encadrer** et entoure tes soldats au doigt, au stylet ou à la souris. Relâche pour fermer le tracé. Vérifie le nombre de soldats et choisis un ordre ou **Retracer**. En solo, le jeu attend ta décision. Les véhicules et les unités embarquées sont exclus. En 4 bunkers, le choix de cible vaut pour le groupe. Hors des modes à tranchées, les soldats peuvent tenir leur position ou reprendre leur comportement habituel.

## Comportement des soldats

Les fantassins peuvent repérer un obus de mortier, de tank ou une roquette tirée par une unité. Leur réaction prend de 70 à 270 ms. Ils essaient de sortir du rayon de l’explosion et attendent l’impact avant de revenir. Un tir proche, un mur ou une réaction tardive peuvent les en empêcher.

À 20 % de vie, les soldats cherchent à se mettre à l’abri. En Tranchée, Îles et 4 bunkers, ils reprennent leur mission au-dessus de 35 % de vie. Si leur bunker est attaqué, sa défense passe avant le repli.

Dans 4 bunkers, « Défends-moi » place les alliés devant l’entrée et sur les flancs du bunker. Un ennemi proche de leur propre bunker, un obus dirigé sur lui ou des dégâts déclenchent leur rappel. Après cinq secondes sans menace, ils reviennent automatiquement. Le panneau Alliances indique quel bunker ils défendent.

## Usine d’armes

Dans **Options → Usine**, choisis Avec ou Sans avant de jouer. L’usine est activée par défaut. En partie, règle la puissance, la cadence et la portée sur cinq niveaux chacun. Le prix et le temps par arme augmentent à chaque niveau, de 12 pièces et 3 secondes à 112 pièces et 15 secondes.

Les lots de 1, 3 ou 5 sont payés à la commande et produits un exemplaire à la fois. La partie continue quand l’usine est ouverte. Le stock et la file réunis peuvent contenir 50 armes par joueur. Chaque arme prête équipe automatiquement un nouveau soldat dans l’ordre de fabrication. Les unités déjà déployées gardent leur équipement, même après un trajet en bateau. Les véhicules et les monstres ne consomment aucune arme. Les médecins améliorent leurs soins. Dans Défendre, l’usine permet de déployer un fantassin pour 10 pièces si une arme est prête.

## Frappe aérienne

Dans **Boutique → Soutien**, achète une frappe pour 350 pièces, puis touche le centre de la zone à viser. Annuler la visée conserve la frappe pour plus tard. L’avion effectue cinq largages en ligne. Chaque impact inflige 125 dégâts aux unités ennemies et 90 aux bunkers adverses à portée. Les alliés sont épargnés. La frappe reste disponible sans usine.
