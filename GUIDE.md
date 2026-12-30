# BORÉAL · Expédition

## Installer la bêta 0.1.12 sur Windows 64 bits

[![Première installation de BORÉAL](images/installation.png)](images/installation.png)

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

## Lancer le jeu et le mettre à jour

Depuis la 0.1.9, une seule fenêtre de jeu peut rester ouverte par session Windows. Un second démarrage, même depuis un autre dossier, laisse la première partie intacte. Ferme le jeu avant de le mettre à jour.

**Quelle version utilises-tu ?** Au-dessus des notes, **Jeu installé** indique la version de BORÉAL à gauche. **Lanceur** indique la sienne à droite. Si tu signales un problème, précise les deux numéros.

[![BORÉAL 0.1.12 à gauche et lanceur 0.1.11.0 à droite](images/accueil-lanceur.png)](images/accueil-lanceur.png)

- **Mettre à jour le lanceur** apparaît en bas à gauche quand une nouvelle version du lanceur est disponible. Le lanceur vérifie le numéro à l’ouverture. Le téléchargement attend ton clic. Windows contrôle le fichier et l’assistant te demande de confirmer le remplacement. Tu peux aussi jouer et faire cette mise à jour plus tard si le jeu est à jour.
- **Installer** apparaît au premier téléchargement. Choisis un dossier, puis lance l’installation.
- **Mettre à jour** apparaît quand le lanceur détecte une nouvelle version. Il vérifie les fichiers téléchargés avant de les installer.
- **Jouer** apparaît quand le jeu est prêt. Si la connexion est indisponible lors de la recherche, tu peux lancer ta version locale vérifiée ou réessayer.
- **Quitter** ferme le jeu et rouvre le lanceur. Pour terminer, ferme aussi sa fenêtre. En cas d’arrêt forcé ou de plantage, il faut rouvrir le raccourci.
- **Notes de version** résume les changements. Les flèches affichent les notes précédentes ou suivantes sans modifier la version installée. [Voir un exemple](images/notes-lanceur.png).

La recherche des mises à jour est indépendante du partage des rapports de bêta.

## Mesures de performance

[Configurations PC visées pour la bêta](README.md#configuration-pc)

### Bêta 0.1.11 en forte charge

Sur Minuit sur Vesta, 376 tours et 524 à 532 unités participent au combat. Chaque mesure couvre 720 images après 90 images de chauffe. Le rendu de combat est calculé hors écran en 1 920 × 1 080 sous Direct3D 12, sans interface complète, sans son et sans V-Sync. Configuration utilisée pour les deux séries, Core i7-14700KF, GeForce RTX 4070 Ti SUPER et 32 Go de mémoire.

| Profil | FPS moyens | Temps par image au 99ᵉ centile | FPS avec 4 processeurs logiques | 99ᵉ centile avec cette limite |
| --- | ---: | ---: | ---: | ---: |
| Performance | 108,0 | 11,97 ms | 98,5 | 11,28 ms |
| Équilibré | 89,7 | 13,07 ms | 84,6 | 13,65 ms |
| Élevé | 80,2 | 14,20 ms | 74,2 | 16,06 ms |

La seconde série limite les ressources CPU du programme de test. Les deux séries utilisent la même carte graphique. Les performances sur un PC plus ancien restent à mesurer.

### Comparaison des bêtas 0.1.8 et 0.1.9

Sur **Minuit sur Vesta**, le test suit le même scénario sur les deux versions. Il commence avec 376 tours et 522 unités, puis compte entre 524 et 532 unités en jeu pendant la mesure. Chaque profil tourne sur 720 images après 90 images de chauffe, en 1 920 × 1 080 sous Direct3D 12, sans V-Sync ni son. La caméra rend la scène hors écran sans l’interface complète. La simulation avance à pas fixe et les FPS sont mesurés en temps réel.

| Profil | FPS 0.1.8 | FPS 0.1.9 | Temps par image au 99ᵉ centile en 0.1.9 | FPS 0.1.9 avec 4 processeurs logiques | 99ᵉ centile avec cette limite |
| --- | ---: | ---: | ---: | ---: | ---: |
| Performance | 75,0 | 110,8 | 10,33 ms | 96,4 | 12,03 ms |
| Équilibré | 65,2 | 89,4 | 13,23 ms | 83,4 | 14,45 ms |
| Élevé | 59,7 | 80,4 | 14,31 ms | 76,8 | 17,19 ms |

Le PC de test utilise un Core i7-14700KF, une RTX 4070 Ti SUPER et 32 Go de RAM. Les deux dernières colonnes limitent uniquement le processus du jeu à quatre processeurs logiques et deux threads de travail Unity sur cette même machine. Les essais sur une carte graphique plus modeste restent à effectuer. Les résultats varient selon la carte, l’angle de vue, l’interface et les autres applications.

### Bêta 0.1.7 en forte charge

Sur **Minuit sur Vesta**, le scénario automatisé déploie 376 tours et 522 unités. Pendant la mesure, l’effectif passe de 524 à 532 unités. Chaque profil est mesuré sur 720 images après 90 images de chauffe, en 1 920 × 1 080 sous Direct3D 12, V-Sync désactivée. La caméra rend la scène hors écran sans l’interface complète. La charge et le cadrage diffèrent de ceux des anciens tests.

| Profil | FPS moyens | Temps par image au 99ᵉ centile | FPS moyens avec 4 processeurs logiques | 99ᵉ centile avec cette limite |
| --- | ---: | ---: | ---: | ---: |
| Performance | 72,4 | 16,04 ms | 65,8 | 17,24 ms |
| Équilibré | 60,0 | 19,43 ms | 58,0 | 19,89 ms |
| Élevé | 56,7 | 19,98 ms | 54,3 | 22,13 ms |

Le 99ᵉ centile correspond au temps que 99 % des images respectent ou améliorent. À 60 FPS, chaque image dispose d’environ 16,67 ms. **Performance** offre le plus de marge dans cette scène. Une moyenne de 60 FPS peut masquer des ralentissements ponctuels.

Les deux séries utilisent le même Core i7-14700KF, une GeForce RTX 4070 Ti SUPER et 32 Go de mémoire. Pour la seconde série, seul le processus de test a été limité à quatre processeurs logiques et deux threads de travail Unity. Les performances sur les configurations minimales restent à vérifier sur le matériel concerné.

### Mesures historiques de la 0.1.3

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

### Lire les niveaux des tours

Le chiffre au-dessus du canon indique le niveau actuel. Il apparaît à la fin du chantier, y compris après une amélioration. Les barrières restent sans numéro. En vue soldat et en vol libre, les chiffres disparaissent.

La peinture de la tour indique le camp. Les couleurs du chiffre indiquent le niveau. En multijoueur, le **1** est blanc argenté, le **2** vert menthe et le **3** rose pour les deux camps. En solo, une teinte de remplacement distingue le chiffre de ta livrée.

[![Trois Vigies bleues et trois Vigies jaunes, du niveau 1 au niveau 3](images/niveaux-0112.png)](images/niveaux-0112.png)

Si deux chiffres se superposent de loin, le jeu réduit leur taille ou en masque un. Rapproche la caméra pour les séparer. En construction, survole une de tes tours pour donner la priorité à son chiffre.

### Construire et améliorer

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

**Profil et arsenal → Statistiques** affiche le taux de victoire, la meilleure série, les éliminations et la durée moyenne sur tes 60 derniers bilans. Choisis Tous, Solo, Coop, Versus amical ou Classé. Chaque barre indique le taux de victoire sur les cinq dernières parties du filtre, ou moins au début. Clique sur une barre puis sur **Ouvrir le bilan** pour voir la partie correspondante. Ces chiffres personnels sont indépendants du Top 100.

**Profil et arsenal → Historique** affiche les 60 derniers bilans sur ce PC. Ouvre une ligne pour les statistiques et le replay des 12 parties les plus récentes. La lecture tactique 2D montre les positions enregistrées, les constructions, les cibles, les PV et l’or. Utilise la barre de temps, la pause et les vitesses ×1, ×2, ×4 ou ×8. Les échantillons s’espacent pour les très longues parties. La conversation et les identifiants de service ne sont pas enregistrés. Le tutoriel, le mode spectateur et les abandons ne donnent pas de progression.

## Jouer à plusieurs

Le **Salon multijoueur** affiche séparément les personnes dans le salon et les **parties en cours**. L’onglet **Publiques** liste les parties ouvertes qui attendent des joueurs. Le compteur s’actualise avec la liste du salon.

1. Choisis 2 ou 4 joueurs avant de créer une partie. Utilise **Coopération**, **Versus** ou **Toutes** pour filtrer les annonces. Le chargement de la carte commence dès que le groupe est complet.
2. À quatre, J1 et J3 forment le binôme bleu, J2 et J4 le jaune. Chaque binôme partage son budget, son drone et son secteur. Le premier pilote de chaque binôme personnalise son drone. En coop, tout le monde protège la même base. En versus, les deux binômes s’affrontent.
3. Chaque joueur valide sa préparation. Utilise **Entrée** pour ouvrir le chat de partie. Hors classement, l’hôte peut y copier un code de spectateur une fois la partie commencée. Ce code est différent du code qui sert à rejoindre le groupe de joueurs.
4. Pour observer, utilise **Rejoindre avec un code** et sélectionne **Spectateur · lecture seule**. Deux places d’observation sont prévues par partie amicale. Un spectateur ne construit pas, ne valide pas les vagues et ne reçoit aucun point. Après un premier départ en cours de partie, le code n’accepte plus de nouvel observateur.
5. Dans le salon, **Classé · 1v1** choisit l’adversaire disponible le plus proche de ta cote. La saison change chaque trimestre. La cote commence à 1 000 points. Une victoire rapporte 20 points et une défaite en retire 20. Un nul ne change rien. Le Top 100 permanent compte les versus validés avec un barème distinct de +24 pour une victoire, +4 pour un nul et −12 pour une défaite.

### Recherche, chat et déconnexions

Une déconnexion ne déclenche plus de reconnexion automatique. Après le début de la partie, une place de joueur libérée ne peut pas être reprise par code.

- **Groupe privé.** Les joueurs attendent dans Unity Lobby. Le jeu ouvre la liaison Relay quand le groupe est complet. Le chat de partie utilise le groupe privé, avec un retour automatique sur Relay en cas de panne du canal de discussion. Les commandes, les vagues et les résultats restent synchronisés en temps réel.
- **Duel classé.** Le jeu recherche la cote de saison la plus proche, au-dessus ou en dessous. À écart égal, le joueur qui attend depuis le plus longtemps est prioritaire. Il n’y a pas de limite d’écart. Si peu de joueurs cherchent un duel, les niveaux peuvent donc être très différents.
- **Départ de l’hôte.** La partie s’arrête et les autres joueurs retournent au salon. En coopération, la partie est interrompue. En versus, l’équipe de l’hôte peut perdre par forfait.
- **Départ d’un invité en coopération.** Les autres continuent sans attendre sa validation. Ses tours, ses chantiers et sa part des ennemis présents ou à venir sont retirés. Ce retrait ne rapporte ni or ni élimination. Tes propres défenses restent en place.
- **Forfait en versus.** Quitter un match enregistré fait perdre son équipe, en 1 contre 1 comme en 2 contre 2. Après une coupure, garde le jeu ouvert jusqu’au verdict du serveur. Le départ d’un spectateur ne décide jamais du résultat.
- **Latence élevée.** Si tu rejoins une partie et que ta latence dépasse 500 ms pendant 5 secondes, un décompte apparaît. Si elle reste au-dessus de ce seuil pendant **15 secondes au total**, tu retournes au salon. Les règles de départ de ton mode s’appliquent. Le décompte s’annule si ta latence retombe à 500 ms ou moins.

## Bêta et données

Le profil, les récompenses et les replays restent sur le PC. Le choix de partage des rapports de bêta est distinct. Lis l’écran de consentement avant de rejoindre la bêta. Les rapports servent au diagnostic et à l’équilibrage.

Si un ami utilise une autre version, invite-le à télécharger la même bêta avant de rejoindre le salon. Pour signaler un problème, ouvre [un ticket](https://github.com/jeck911/Bor-al-Maze-TD/issues/new/choose). Masque les pseudos et les codes de partie sur les captures. Garde les rapports et les journaux privés.


## Classement du versus

Les versions 0.1.8 à 0.1.12 utilisent les mêmes salons. Pour les tests à plusieurs, installez tous la 0.1.12. Les salons de la 0.1.7 et des versions antérieures restent séparés. Ton profil, ton expérience et ton historique restent disponibles. Les points et la cote acquis en 0.1.7 sont conservés. Un nouveau joueur débute à 1 000 points.

| Résultat validé | Top 100 permanent | Cote de saison du duel classé |
| --- | ---: | ---: |
| Victoire | +24 | +20 |
| Égalité | +4 | 0 |
| Défaite | −12 | −20 |

Seul le duel classé modifie la cote de saison. Elle repart à 1 000 au début de chaque trimestre, en temps universel. Le Top 100 permanent inclut aussi les rencontres amicales et le 2 contre 2. Il conserve les joueurs déconnectés et s’ouvre depuis le salon multijoueur.

Le serveur vérifie les participants et compare les bilans. Le camp ayant le plus de PV gagne. En cas d’égalité de PV, le camp qui a subi le moins de brèches l’emporte. Si les deux mesures sont égales, la partie est nulle.

- **Pendant le chargement**, chaque participant dispose de trois minutes pour confirmer sa présence. Une alerte isolée peut être levée si tous les joueurs sont encore joignables, que le combat continue et qu’aucun bilan final n’a été déposé.
- **Validation en attente** indique que le serveur attend encore un ou plusieurs résultats. Laisse le jeu ouvert quelques secondes, puis actualise le Top 100.
- **Résultats divergents** indique que les joueurs ont envoyé des bilans différents. La partie ne rapporte aucun point.
- **Victoire ou défaite par forfait** applique le barème habituel. Le serveur doit avoir enregistré tous les participants au début du match. Quitter par le menu vaut abandon dès réception par le serveur, même pour l’hôte.
- **Alt + F4, plantage ou panne Internet individuelle** peuvent entraîner la même défaite. Le serveur vérifie au moins 60 secondes d’absence à partir du dernier contact. La vérification peut donc se terminer un peu avant ou après une minute sur ton écran. **Garde le jeu ouvert jusqu’au verdict**, même si tu es déjà revenu au salon. La manche ne peut pas être rejointe.
- Si les deux camps perdent le contact, si le service ne peut pas établir la continuité de la connexion des joueurs restants ou si le duel n’a pas été enregistré, il n’y a pas de victoire automatique.
- Si ta cote est indisponible, utilise **Actualiser ma cote** avant de relancer la recherche.

La validation enregistre les identifiants de jeu, le pseudo, les statistiques de versus, les heures des derniers signaux de présence et les confirmations de manche nécessaires au calcul du classement. Le Top 100 affiche les pseudos et les statistiques. Le partage facultatif des rapports de bêta reste indépendant du classement.
