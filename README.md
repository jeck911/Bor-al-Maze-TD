<p align="center">
  <img src="images/boreal.svg" width="100%" alt="BORÉAL • Maze TD • Bêta PC">
</p>

<h3 align="center">Chaque mur dessine le chemin de la prochaine vague.</h3>

<p align="center">
  <a href="https://github.com/jeck911/Bor-al-Maze-TD/releases/latest/download/BOREAL.exe"><b>Télécharger le lanceur BORÉAL · Windows 64 bits · 5 Mo</b></a>
  &nbsp; · &nbsp; <a href="https://github.com/jeck911/Bor-al-Maze-TD/releases/latest">Notes de version</a>
  &nbsp; · &nbsp; <a href="#configuration-pc">Configuration PC</a>
  &nbsp; · &nbsp; <a href="GUIDE.md">Guide du jeu</a>
  &nbsp; · &nbsp; <a href="https://github.com/jeck911/Bor-al-Maze-TD/issues/new/choose">Donner un avis</a>
</p>

<p align="center">Choisis ton dossier et ton raccourci. Le jeu se télécharge quand tu cliques sur <b>Installer</b>.<br><a href="#installation-et-mises-à-jour">Tu as déjà BORÉAL ?</a></p>

[![Un convoi entre dans un labyrinthe de tours et de barrières sous le feu des défenses](images/combat.png)](GALERIE.md)

**BORÉAL** est un jeu de défense sur PC où tu construis toi-même le labyrinthe. Observe le trajet des convois, trace un rempart et envoie ton drone l’assembler. Laisse une ouverture au bout, puis organise le retour pour que les ennemis passent une seconde fois sous les mêmes canons.

## Ta première défense

1. **Dessine un virage.** Lance le tutoriel facultatif ou choisis une carte en terrain libre. Tire une ligne de barrières avec le clic gauche et garde un passage ouvert.
2. **Couvre les deux côtés du mur.** Place une Vigie dans le coude, puis une Gémeaux à côté. Leur liaison accélère les tirs de 12 %.
3. **Lance la vague.** Appuie sur **Espace**. Si les premiers véhicules filent hors de portée, prolonge le couloir suivant avant de dépenser tout ton or en améliorations.

<p align="center">
  <a href="images/mecanique.png"><img width="49%" src="images/mecanique.png" alt="Gros plan sur la tourelle à double canon"></a>
  <a href="images/convoi.png"><img width="49%" src="images/convoi.png" alt="Un convoi de blindés pris sous le feu des défenses"></a>
</p>

## Choisis ton camp

| Mode | Joueurs | Objectif |
| --- | --- | --- |
| Solo | 1 | Tiens 40 vagues sur l’un des 24 secteurs. Spécialise tes tours et attaque les pièces des boss. |
| Coopération | 2 ou 4 | Sur 18 cartes, coordonne tes constructions avec tes alliés pour protéger une base commune. |
| Versus | 1 contre 1 ou 2 contre 2 | Sur 18 cartes, dépense de l’or pour envoyer des renforts à l’adversaire et augmenter ton revenu. |
| Duel classé | 1 contre 1 | Affronte un adversaire de ta saison sur une carte tirée au sort. |
| Spectateur | Jusqu’à 2 observateurs | Rejoins une partie amicale par code et suis les deux camps. |

**Pour jouer entre amis**, ouvre **Salon multijoueur**, choisis le nombre de joueurs, crée une partie et envoie le code en privé. Les autres choisissent **Rejoindre avec un code**. La carte se charge quand le groupe est complet. Chaque joueur confirme sa préparation avant la première vague.

### Dans la bêta 0.1.12

**Repère les tours à améliorer.** En vue de construction, le chiffre au-dessus de chaque tour indique son niveau. En multijoueur, les camps bleu et jaune utilisent les mêmes repères. Le **1** est blanc argenté, le **2** vert menthe et le **3** rose. En solo, la palette s’adapte à la peinture choisie.

[![Les trois niveaux de la Vigie dans les deux camps](images/niveaux-0112.png)](images/niveaux-0112.png)

Avec le lanceur **0.1.11.0**, clique sur **Mettre à jour**, puis sur **Jouer**. Le numéro du jeu passe à **0.1.12**. Le lanceur conserve son propre numéro.

[![Le lanceur propose la version 0.1.12 du jeu](images/mise-a-jour.png)](images/mise-a-jour.png)

### Dans la bêta 0.1.11

**Surveille le cœur des boss.** Le blindage d’Éclipse et de Noyau Zéro cède par étapes. Les volets s’ouvrent et les pièces arrachées retombent autour de la carcasse. [Voir les séquences dans la galerie](GALERIE.md#sous-le-blindage).

**À hauteur de tour**, les gouttes rebondissent sur les dalles et les rafales soulèvent la neige ou la poussière. Les ambiances suivent le mouvement de la caméra. Dans le dossier du pilote, passe d’une partie à l’autre avec les flèches, même si son replay n’est plus disponible.

### Dans la bêta 0.1.9

**Des vagues plus fluides.** Les tours cherchent leurs cibles dans les secteurs à portée. Sur notre scène de test à 376 tours, le profil Équilibré passe de **65,2 à 89,4 FPS** en 1080p hors écran. [Voir le protocole et les trois profils](GUIDE.md#mesures-de-performance).

**Suis ta progression.** Dans **Profil et arsenal → Statistiques**, choisis un mode et clique sur une barre pour retrouver le bilan d’une partie. Chaque barre tient compte des cinq dernières parties du mode choisi.

**Observe les boss.** Le Roi et le Deuil portent désormais leurs modules d’armure sur le torse. Quand une pièce cède, tu peux suivre sa chute et repérer le changement de phase.

**Un adversaire quitte le duel ?** En versus enregistré, son équipe perd par forfait, même si c’est l’hôte. Si le jeu se ferme brutalement, le serveur vérifie au moins 60 secondes d’absence. Une alerte isolée pendant le chargement laisse désormais le temps aux autres joueurs d’arriver. Garde le jeu ouvert jusqu’au verdict. [Comprendre le classement](GUIDE.md#classement-du-versus).

**Des combats plus lisibles.** Les tirs suivent les canons et les ondes de choc épousent le terrain. La pluie et le vent modifient les impacts. Trois morceaux rejoignent la bande originale, avec une version calme pour la construction et une autre pour l’assaut.

**Un clic pour spécialiser plusieurs tours.** Encadre tes défenses, vérifie le groupe affiché, puis choisis son bonus. Utilise les flèches pour passer à un autre modèle ou à une autre branche. En coop, chacun garde la main sur ses tours et ses barrières, même sur un secteur partagé.

[![Trois Corrosion viennent de recevoir Solvant et les flèches affichent la branche suivante](images/modules.png)](GUIDE.md)

Les convois maritimes de Néréide longent désormais les terminaux de fret. Sur les autres cartes, des ateliers bordent les routes et des installations occupent les hauteurs. La minicarte montre le terrain, le trajet des vagues et la zone visible à l’écran.

[![Le port de Néréide, ses grues et le cargo en approche](images/terminal.png)](GALERIE.md)

**Alt + Tab laisse la partie avancer**, en solo et en multijoueur. Pour interrompre une partie solo, ouvre le menu **Partie**. Tous les joueurs et spectateurs doivent avoir la même version.

### Jouer en ligne

Le **Salon multijoueur** affiche séparément les personnes dans le salon et les **parties en cours**. L’onglet **Publiques** liste les parties ouvertes qui attendent des joueurs. Une déconnexion ne déclenche plus de reconnexion automatique. Après le début de la partie, une place de joueur libérée ne peut pas être reprise par code.

- **Groupe privé.** Les joueurs attendent dans Unity Lobby. Le jeu ouvre la liaison Relay quand le groupe est complet. Le chat de partie utilise le groupe privé, avec un retour automatique sur Relay en cas de panne du canal de discussion. Les commandes, les vagues et les résultats restent synchronisés en temps réel.
- **Duel classé.** Le jeu recherche la cote de saison la plus proche, au-dessus ou en dessous. À écart égal, le joueur qui attend depuis le plus longtemps est prioritaire. Il n’y a pas de limite d’écart. Si peu de joueurs cherchent un duel, les niveaux peuvent donc être très différents.
- **Départ de l’hôte.** La partie s’arrête et les autres joueurs retournent au salon. En coopération, la partie est interrompue. En versus, l’équipe de l’hôte peut perdre par forfait.
- **Départ d’un invité en coopération.** Les autres continuent sans attendre sa validation. Ses tours, ses chantiers et sa part des ennemis présents ou à venir sont retirés. Ce retrait ne rapporte ni or ni élimination. Tes propres défenses restent en place.
- **Forfait en versus.** Quitter un match enregistré fait perdre son équipe, en 1 contre 1 comme en 2 contre 2. Après une coupure, garde le jeu ouvert jusqu’au verdict du serveur. Le départ d’un spectateur ne décide jamais du résultat.
- **Latence élevée.** Si tu rejoins une partie et que ta latence dépasse 500 ms pendant 5 secondes, un décompte apparaît. Si elle reste au-dessus de ce seuil pendant **15 secondes au total**, tu retournes au salon. Les règles de départ de ton mode s’appliquent. Le décompte s’annule si ta latence retombe à 500 ms ou moins.

[Consulter les règles du multijoueur](GUIDE.md#jouer-à-plusieurs)

## Six destinations d’Expédition

| [![Plateforme de forage sous la pluie](images/nereide.png)](images/nereide.png) | [![Ville de nuit sous la pluie](images/vesta.png)](images/vesta.png) | [![Radars dans le désert](images/sirocco.png)](images/sirocco.png) |
| :---: | :---: | :---: |
| **Plateforme Néréide** | **Minuit sur Vesta** | **Bastion Sirocco** |
| [![Filons de cristaux violets](images/io.png)](images/io.png) | [![Installation industrielle sur la lave](images/caldeira.png)](images/caldeira.png) | [![Parabole au pied des montagnes sous une aurore](images/polaire.png)](images/polaire.png) |
| **La Mine d’Io** | **Caldeira** | **Station Polaire** |

[Ouvrir la galerie en grand](GALERIE.md) · [Voir les cartes et les conseils de jeu](GUIDE.md)

## Configuration PC

Ces deux configurations sont des **objectifs de bêta à confirmer**. Les mesures disponibles ont été faites sur un PC plus puissant. La carte, les vagues et le nombre de défenses font varier la cadence.

| | Minimum visé | Recommandé |
| --- | --- | --- |
| Objectif à 1 920 × 1 080 | 30 FPS · Performance | 60 FPS · Équilibré |
| Processeur | Core i5-8400 ou Ryzen 5 2600 | Core i5-12400F ou Ryzen 5 5600 |
| Carte graphique de bureau | [GeForce GTX 1650 4 Go](https://www.msi.com/Graphics-Card/GeForce-GTX-1650-VENTUS-XS-4G/Specification) | [GeForce RTX 3060](https://www.nvidia.com/fr-fr/geforce/graphics-cards/30-series/rtx-3060-3060ti/) ou [Radeon RX 6600](https://www.amd.com/fr/products/graphics/desktops/radeon/6000-series/amd-radeon-rx-6600.html) |
| Mémoire vive | 8 Go | 16 Go |
| Système conseillé | Windows 11 64 bits | Windows 11 64 bits |
| Stockage libre à l’installation | 5,2 Go sur le même disque | 6 Go sur SSD |

**Bêta 0.1.11 en forte charge** · Sur Minuit sur Vesta, avec 376 tours et plus de 520 unités, la moyenne atteint **108 FPS** en Performance, **89,7** en Équilibré et **80,2** en Élevé. Mesures en 1080p hors écran, sans interface complète ni V-Sync, sur un Core i7-14700KF avec une RTX 4070 Ti SUPER et 32 Go de RAM. Les objectifs ci-dessus restent à vérifier sur les configurations indiquées. [Consulter les résultats](GUIDE.md#mesures-de-performance).

**Mesure sur Minuit sur Vesta, avec interface** · 239 / 224 / 212 FPS en moyenne sur les profils Performance, Équilibré et Élevé, dans cet ordre. Test court de la 0.1.3 en 1080p sur Core i7-14700KF, RTX 4070 Ti SUPER et 32 Go de RAM, avec 154 tours, une centaine d’ennemis et la météo active. V-Sync désactivée et cadence illimitée. [Voir les mesures sur six cartes](GUIDE.md#mesures-de-performance).

Pour comparer ton PC, appuie sur **F3** en partie. Dans **Réglages → Graphismes**, coupe la synchronisation verticale et choisis la cadence sans limite le temps du test. Indique ta configuration, le profil, la carte, la vague et les FPS dans [ton retour de bêta](https://github.com/jeck911/Bor-al-Maze-TD/issues/new?template=probleme.yml).

## Installation et mises à jour

<p align="center"><img src="images/installation.png" alt="Choix du dossier et du raccourci de BORÉAL" width="680"></p>

**[Télécharger BOREAL.exe pour Windows 64 bits](https://github.com/jeck911/Bor-al-Maze-TD/releases/latest/download/BOREAL.exe)** · 5 Mo

| Ta situation | Marche à suivre |
| --- | --- |
| Lanceur antérieur à 0.1.11.0 ou sans numéro | Ferme le jeu et le lanceur. Télécharge le **nouveau BOREAL.exe** ci-dessus et choisis **Mettre à jour le lanceur**. Une mise à jour du jeu seul conserve l’ancien lanceur. |
| Lanceur 0.1.11.0 | Ouvre le raccourci BORÉAL et clique sur **Mettre à jour** si le bouton apparaît. Lorsqu’il devient **Jouer**, tu peux démarrer. |
| Première installation | Ouvre **BOREAL.exe**, garde `C:\Program Files\BOREAL` ou choisis un dossier vide, puis clique sur **Installer**. Le raccourci Bureau est facultatif. Une fois le lanceur ouvert, choisis **Mettre à jour** pour récupérer la version actuelle, puis **Jouer**. |
| Version Windows 0.1.2 | Lance [Activer-Lanceur-BOREAL.exe](https://github.com/jeck911/Bor-al-Maze-TD/releases/download/v0.1.3/Activer-Lanceur-BOREAL.exe) et ouvre le raccourci BORÉAL pour terminer cette première mise à jour. Ferme le jeu puis utilise le nouveau **BOREAL.exe** pour mettre le lanceur à niveau. |
| Installation hors ligne | [Installer-BOREAL.exe](https://github.com/jeck911/Bor-al-Maze-TD/releases/download/v0.1.3/Installer-BOREAL.exe) contient le jeu de base 0.1.3. Exécute ensuite le nouveau **BOREAL.exe** pour remplacer l’ancien lanceur. |

La première installation télécharge environ **1,84 Go** pour la base 0.1.3. Prévois **5,2 Go libres** si le jeu et les fichiers temporaires partagent le même disque. Depuis les versions 0.1.7 à 0.1.11, il suffit de **495 085 octets** de fichiers de jeu pour passer à la **0.1.12** (496 ko affichés), hors mise à jour du lanceur. Compte **94,1 Mo** depuis les versions 0.1.4 à 0.1.6 et **96,5 Mo** depuis la 0.1.3, hors manifeste.

Dans Program Files, Windows peut demander une autorisation pour le jeu et une autre pour le lanceur. Si ton compte ne le permet pas, choisis un dossier personnel vide. Les exécutables de cette bêta ne portent pas de signature d’éditeur Windows. Télécharge-les depuis les [versions officielles de BORÉAL](https://github.com/jeck911/Bor-al-Maze-TD/releases).

**Quelle version utilises-tu ?** Au-dessus des notes, **Jeu installé** indique la version de BORÉAL à gauche. **Lanceur** indique la sienne à droite. Si tu signales un problème, précise les deux numéros.

[![BORÉAL 0.1.12 à gauche et lanceur 0.1.11.0 à droite](images/accueil-lanceur.png)](images/accueil-lanceur.png)

- **Mettre à jour le lanceur** apparaît en bas à gauche quand une nouvelle version du lanceur est disponible. Le lanceur vérifie le numéro à l’ouverture. Le téléchargement attend ton clic. Windows contrôle le fichier et l’assistant te demande de confirmer le remplacement. Tu peux aussi jouer et faire cette mise à jour plus tard si le jeu est à jour.
- **Installer** apparaît au premier téléchargement. Choisis un dossier, puis lance l’installation.
- **Mettre à jour** apparaît quand le lanceur détecte une nouvelle version. Il vérifie les fichiers téléchargés avant de les installer.
- **Jouer** apparaît quand le jeu est prêt. Si la connexion est indisponible lors de la recherche, tu peux lancer ta version locale vérifiée ou réessayer.
- **Quitter** ferme le jeu et rouvre le lanceur. Pour terminer, ferme aussi sa fenêtre. En cas d’arrêt forcé ou de plantage, il faut rouvrir le raccourci.
- **Notes de version** résume les changements. Les flèches affichent les notes précédentes ou suivantes sans modifier la version installée. [Voir un exemple](images/notes-lanceur.png).

La recherche des mises à jour est indépendante du partage des rapports de bêta.

## Participer à la bêta

Le partage des rapports de partie est facultatif. Tu peux modifier ton choix dans **Réglages → Rapports**. Si tu l’acceptes, le développeur reçoit via Unity Cloud des données de partie, de performance et de trafic pour améliorer le jeu. Le contenu du chat et les frappes clavier sont exclus de ces rapports.

[Signaler un problème](https://github.com/jeck911/Bor-al-Maze-TD/issues/new?template=probleme.yml) · [Proposer une amélioration](https://github.com/jeck911/Bor-al-Maze-TD/issues/new?template=idee.yml)

Les tickets sont publics. Précise la version, la carte et la vague concernée. Masque les pseudos et les codes d’invitation sur tes captures, et garde les journaux et les rapports bruts privés.
