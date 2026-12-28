# BORÉAL · Expédition

## Installer la bêta 0.1.5 sur Windows 64 bits

[![Première installation de BORÉAL](images/installation.png)](images/installation.png)

Le lanceur installe la base **0.1.3** (environ **1,84 Go**), puis récupère les fichiers de la **0.1.5** à la première ouverture en ligne. Les fichiers à télécharger pour la mise à jour représentent environ **25,5 Mo** depuis la 0.1.3 et **468 ko** depuis la 0.1.4. Prévois **5,2 Go libres** si le jeu et les fichiers temporaires sont sur le même disque. Pour une mise à jour, ferme d’abord le jeu et son lanceur.

| Ta situation | Fichier à lancer |
| --- | --- |
| Première installation | Télécharge **[BOREAL.exe](https://github.com/jeck911/Bor-al-Maze-TD/releases/latest/download/BOREAL.exe)** (2,5 Mo). Garde le dossier proposé, généralement `C:\Program Files\BOREAL`, ou clique sur **Parcourir…** pour choisir un dossier vide. Choisis si tu veux un raccourci sur le Bureau et clique sur **Installer**. Une fois le jeu installé, clique sur **Jouer**. |
| Tu as utilisé l’installateur Windows pour la **0.1.2** | **[Activer-Lanceur-BOREAL.exe](https://github.com/jeck911/Bor-al-Maze-TD/releases/download/v0.1.3/Activer-Lanceur-BOREAL.exe)** ajoute le lanceur et actualise les raccourcis. Tu conserves ton dossier actuel. Le jeu reste en 0.1.2 jusqu’à la première mise à jour en ligne. |
| Installation hors ligne, version portable, autre version ou installation incomplète | **[Installer-BOREAL.exe](https://github.com/jeck911/Bor-al-Maze-TD/releases/download/v0.1.3/Installer-BOREAL.exe)** contient le jeu complet en version 0.1.3 et le lanceur. Ouvre ensuite le lanceur en ligne pour passer à la 0.1.5. Choisis un dossier réservé à BORÉAL ou conserve celui de l’installation précédente. |

Windows peut demander une autorisation pour installer ou mettre à jour le jeu dans Program Files. Si ton compte ne le permet pas, choisis un dossier personnel vide. Les exécutables de cette bêta ne portent pas de signature d’éditeur Windows. Télécharge-les depuis les [versions officielles de BORÉAL](https://github.com/jeck911/Bor-al-Maze-TD/releases). L’installation concerne ton compte Windows. Le raccourci sur le Bureau est facultatif.

## Lancer le jeu et le mettre à jour

[![Téléchargement des fichiers modifiés](images/lanceur.png)](images/lanceur.png)

Ouvre **BORÉAL** depuis le menu Démarrer ou lance **Lanceur-BOREAL.exe** dans le dossier du jeu. Le lanceur recherche une mise à jour et vérifie la signature du manifeste **Boreal.maj**. Si une nouvelle version est disponible, il télécharge et remplace uniquement les fichiers modifiés. Il démarre ensuite le jeu automatiquement.

Si tu viens d’activer le lanceur sur la **0.1.2**, connecte ton PC à Internet et ouvre le raccourci **BORÉAL** pour terminer la mise à jour. Vérifie le numéro de version en bas du menu principal avant de rejoindre tes amis. Tous les joueurs et spectateurs doivent utiliser la même version.

En bas du menu, clique sur **Rechercher une mise à jour** pour vérifier à nouveau. Si une version est disponible, **Mettre à jour et relancer** ouvre le lanceur puis ferme le jeu. Si le menu affiche **Voir la mise à jour**, le bouton ouvre la page GitHub. Télécharge l’installateur complet et ferme le jeu avant de l’exécuter.

Tu peux jouer en solo hors ligne. La recherche des mises à jour sur GitHub est indépendante du partage des rapports de bêta.

## Mesures de performance

[Configurations PC visées pour la bêta](README.md#configuration-pc)

Tests locaux de BORÉAL 0.1.3 sous Windows 11 avec un Core i7-14700KF, une GeForce RTX 4070 Ti SUPER et 32 Go de mémoire. Affichage en 1 920 × 1 080, Direct3D 12, météo active, audio coupé, V-Sync désactivée et aucune limite de FPS. Les profils modulent la résolution interne du rendu 3D à 72 %, 86 % et 100 % par axe.

Sur **Minuit sur Vesta**, le jeu en fenêtre avec l’interface complète a donné **239 / 224 / 212 FPS** en moyenne, respectivement en Performance, Équilibré et Élevé. Chaque échantillon dure environ 2,15 secondes après stabilisation du rendu.

Le tableau ci-dessous indique les **FPS moyens hors écran** sur six cartes. Chaque mesure couvre quatre secondes de combat avec 154 défenses et environ 100 ennemis. Le banc utilise la caméra du jeu sans afficher l’interface complète. La position des ennemis évolue entre les mesures.

| Carte | Performance | Équilibré | Élevé |
| --- | ---: | ---: | ---: |
| Plateforme Néréide | 226 | 201 | 177 |
| Minuit sur Vesta | 218 | 200 | 190 |
| Bastion Sirocco | 217 | 197 | 173 |
| La Mine d’Io | 212 | 199 | 188 |
| Caldeira | 226 | 195 | 176 |
| Station Polaire | 210 | 196 | 186 |

Ces mesures courtes ne prédisent pas les ralentissements en fin de partie ou sur un autre ordinateur. Si tu testes une des configurations visées, précise aussi le nombre de joueurs et la vague atteinte.

## Découvrir les six cartes

Ouvre **Un joueur**. La sélection s’ouvre sur les six nouveautés. Les flèches permettent de revenir aux anciens secteurs. Chaque environnement possède aussi une carte de coopération et une carte de duel. Le jeu compte désormais **24 secteurs solo, 18 coopératifs et 18 versus**. « Fortifié » ajoute des murs aux obstacles fixes. Survole une carte pour voir son paysage et, pour les secteurs d’expédition, son plan tactique. Passe de **Terrain libre** à **Fortifié** pour comparer les deux tracés avant de choisir la difficulté.

| Secteur | Point de repère | Essai conseillé |
| --- | --- | --- |
| Plateforme Néréide | Derricks et grues de levage | Observe la pluie, les éclairs et les reflets entre les puits. |
| Minuit sur Vesta | Immeubles éclairés et ventilation en toiture | Regarde la chaussée mouillée entre les bâtiments. |
| Bastion Sirocco | Stations de détection militaires | Place les tours dans les couloirs entre les radars. |
| La Mine d’Io | Filons cristallins et foreuses | Essaie une défense qui longe les installations. |
| Caldeira | Bassins de lave, fonderie et conduits de fumée | Compare le tracé libre et les étranglements du tracé fortifié. |
| Station Polaire | Télescope, parabole et aurores | Active le vol libre avec V pour observer le ciel. |

Le soleil et la météo évoluent au cours de la partie. L’intensité des précipitations et la couleur du ciel dépendent du secteur. Les explosions projettent des débris et agitent les herbes là où elles poussent. Dans **Réglages → Graphismes → Ambiance**, choisis si tu veux la météo et le trafic aérien, puis clique sur **Appliquer**. Tu peux changer ce réglage en cours de partie. Le réglage de volume des unités agit sur les ambiances. Le volume général agit sur l’ensemble.

## Construire et combattre

**La partie continue quand tu changes de fenêtre**, même en solo. Pour une pause en solo, ouvre **Partie** ou appuie sur **Échap**. En multijoueur, ouvrir ton menu laisse la partie avancer pour tous. Si tu changes de fenêtre pendant que tu traces une rangée, le jeu annule le tracé en cours. Le drone termine les ordres déjà validés.

La minicarte montre les obstacles, les tours et le trajet initial ou modifié des vagues. Le cadre blanc représente la zone que tu regardes. La touche **M** donne la vue d’ensemble. Les balises de zone Cadence, Cryo et Collecte ont été retirées.

- Dans **Profil et arsenal → Arsenal**, choisis le drone et sa finition. Luciole est disponible dès le début, Manta au niveau 3 et Scarabée au niveau 6. Les trois châssis ont les mêmes performances.
- En partie, l’encadré du drone permet d’améliorer son moteur entre les vagues. Les trois achats coûtent 4, 12 puis 32 pièces et augmentent chacun la vitesse de travail de 15 points de pourcentage. Le bonus expire à la fin de la partie. Vérifie l’or restant avant d’acheter le premier palier.
- Pose une Vigie contre une Gémeaux. Sélectionne l’une d’elles pour voir la liaison et son bonus de cadence de 12 %. Les contacts en diagonale comptent. Chaque famille indique son partenaire.
- Améliore une tour puis sélectionne-la. Au rang II, choisis une spécialisation. Au rang III, le second choix dépend de la branche retenue. La barrière possède ses propres modules de soutien. Les décisions sont définitives pour cette construction.
- **Spécialiser plusieurs tours.** Trace un cadre, maintiens **Maj** pour ajuster la sélection ou double-clique sur une tour pour sélectionner celles du même modèle et du même rang à l’écran. Vérifie le nom et le nombre de tours affichés avant de choisir. Avec trois Corrosion au rang II, un clic sur **Solvant** donne aux trois **28 % de corrosion en plus**.
- Si plusieurs choix sont disponibles, les flèches font défiler les groupes par modèle et par branche. Seul le groupe affiché reçoit le bonus. Les tours en chantier ou en cours de vente sont ignorées. Un choix déjà effectué est définitif.
- **En coopération, chacun gère ses défenses.** Même si vous partagez le secteur, le drone et le budget, seul le constructeur peut sélectionner, améliorer, spécialiser ou vendre sa tour et remplacer sa barrière.
- Sur un boss, observe la turbine et le générateur. Les tirs fragilisent surtout le côté exposé. Chaque pièce perdue change le comportement du boss. Après la perte des deux, il va plus vite et subit davantage de dégâts.
- Des événements temporaires modifient certaines vagues. L’encadré en jeu donne l’effet actif. En réseau, l’hôte effectue un seul tirage pour les deux camps.

## Dernière vague en solo

À la vague 40, empêche **Noyau Zéro** de traverser ta défense. S’il passe, la partie est perdue même si la base a encore des points de vie. Détruis-le pour gagner et entrer dans la ruée bonus. L’objectif devient alors de tenir le plus longtemps possible. La chute de la base pendant cette ruée ne retire pas ta victoire.

## Progression et replays

**Profil et arsenal → Progression** regroupe l’expérience, les six succès, le défi quotidien et le défi hebdomadaire. Le jour change à minuit UTC. La semaine commence le lundi à minuit UTC. Termine 45 vagues sur la semaine pour obtenir 420 XP. Les succès débloquent aussi des livrées solo.

**Profil et arsenal → Historique** affiche les 60 derniers bilans sur ce PC. Ouvre une ligne pour les statistiques et le replay des 12 parties les plus récentes. La lecture tactique 2D montre les positions enregistrées, les constructions, les cibles, les PV et l’or. Utilise la barre de temps, la pause et les vitesses ×1, ×2, ×4 ou ×8. Les échantillons s’espacent pour les très longues parties. La conversation et les identifiants de service ne sont pas enregistrés. Le tutoriel, le mode spectateur et les abandons ne donnent pas de progression.

## Jouer à plusieurs

Le **Salon multijoueur** affiche séparément les personnes dans le salon et les **parties en cours**. L’onglet **Publiques** liste les parties ouvertes qui attendent des joueurs. Le compteur s’actualise avec la liste du salon.

1. Choisis 2 ou 4 joueurs avant de créer une partie. Utilise **Coopération**, **Versus** ou **Toutes** pour filtrer les annonces. Le chargement de la carte commence dès que le groupe est complet.
2. À quatre, J1 et J3 forment le binôme bleu, J2 et J4 le jaune. Chaque binôme partage son budget, son drone et son secteur. Le premier pilote de chaque binôme personnalise son drone. En coop, tout le monde protège la même base. En versus, les deux binômes s’affrontent.
3. Chaque joueur valide sa préparation. Utilise **Entrée** pour ouvrir le chat de partie. Hors classement, l’hôte peut y copier un code de spectateur une fois la partie commencée. Ce code est différent du code qui sert à rejoindre le groupe de joueurs.
4. Pour observer, utilise **Rejoindre avec un code** et sélectionne **Spectateur · lecture seule**. Deux places d’observation sont prévues par partie amicale. Un spectateur ne construit pas, ne valide pas les vagues et ne reçoit aucun point. Après un premier départ en cours de partie, le code n’accepte plus de nouvel observateur.
5. Dans le salon, **Classé · 1v1** choisit l’adversaire disponible le plus proche de ta cote. La saison change chaque trimestre. La cote commence à 1 000 points. Une victoire rapporte 20 points et une défaite en retire 20. Un nul ne change rien. Le Top 100 permanent compte tous les versus avec un barème distinct de +24 pour une victoire, +4 pour un nul et −12 pour une défaite.

### Recherche, chat et déconnexions

Une déconnexion ne déclenche plus de reconnexion automatique. Après le début de la partie, une place de joueur libérée ne peut pas être reprise par code.

- **Groupe privé.** Les joueurs attendent dans Unity Lobby. Le jeu ouvre la liaison Relay quand le groupe est complet. Le chat de partie utilise le groupe privé, avec un retour automatique sur Relay en cas de panne du canal de discussion. Les commandes, les vagues et les résultats restent synchronisés en temps réel.
- **Duel classé.** Le jeu recherche la cote de saison la plus proche, au-dessus ou en dessous. À écart égal, le joueur qui attend depuis le plus longtemps est prioritaire. Il n’y a pas de limite d’écart. Si peu de joueurs cherchent un duel, les niveaux peuvent donc être très différents.
- **Départ de l’hôte.** La partie en cours s’arrête pour tout le monde, en coopération comme en versus. Un message annonce le retour au salon. Aucun vainqueur n’est désigné.
- **Départ d’un invité en coopération.** Les autres continuent sans attendre sa validation. Ses tours, ses chantiers et sa part des ennemis présents ou à venir sont retirés. Ce retrait ne rapporte ni or ni élimination. Tes propres défenses restent en place.
- **Départ d’un invité en versus.** Son équipe perd par forfait, en 1 contre 1 comme en 2 contre 2. Le départ d’un spectateur ne décide pas du résultat.
- **Latence élevée.** Si tu rejoins une partie et que ta latence dépasse 500 ms pendant 5 secondes, un décompte apparaît. Si elle reste au-dessus de ce seuil pendant **15 secondes au total**, tu retournes au salon. Les règles de départ de ton mode s’appliquent. Le décompte s’annule si ta latence retombe à 500 ms ou moins.

## Bêta et données

Le profil, les récompenses et les replays restent sur le PC. Le choix de partage des rapports de bêta est distinct. Lis l’écran de consentement avant de rejoindre la bêta. Les rapports servent au diagnostic et à l’équilibrage.

Si un ami utilise une autre version, invite-le à télécharger la même bêta avant de rejoindre le salon. Pour signaler un problème, ouvre [un ticket](https://github.com/jeck911/Bor-al-Maze-TD/issues/new/choose). Masque les pseudos et les codes de partie sur les captures. Garde les rapports et les journaux privés.
