# Sprint technique 12 mars 2021

Présent : Sébastien, Yannick, Jérémy (anim.), Simon

fin avant 15h30

## Review

Nouvelle info concernant Zoom : il est possible de donner à tous la possibilité de partager son écran...

Voir [Kanban](https://github.com/assemblee-virtuelle/semapps/projects/3)

**Attention** : liée à Vercel
Lorsqu'on merge sur Master, ce sont les données de prod qui sont utilisées.
Lors des PR sur la branches Next, ce sont les données de test (dev.) qui sont utilisées.

## Rétrospective

### Régalage

- Jérémy
    - Le wiki du Github qui se remplit, et tout le monde participe
    - Prestations qui arrivent, apporte de la fraîcheur
    - les avancées depuis un mois sont très très belles
- Yannick
    - Savoir que les choses avancent malgré tout
    - Compte-rendu de ce qu'a fait Mathilde
    - Amélioration de la formation SemApps
- Simon
    - les composants react admin de base sont assez puissants et exploitables dans le cas du show des relation réifié en cours
- Sébastien
  - le projet avance bien par les contribueurs, les nouvelles personnes
  - la possibilité d'avancer sur SemApps

### Râlage

- Jérémy:
    - Impact de l'incendie d'OVH sur nos canaux de communications
    - Flou sur besoin de certaines prestations
    - Je prends un peu de temps à installer ma configuration de travail sous Linux
- Simon
    - pas de nouvelle de CDLT pour le montage de ANCT
- Yannick
    - Ma relation au temps
    - Beaucoup de prérequis en Javascript (ES6+)
    - Lenteur des formations React
    - Point avec Gabriel, Simon, Mathilde, Benoît, difficile de savoir ce que font les personnes. Veut participer à l'amélioration de l'intégration.
    - Je n'ai toujours pas participé à une réunion du mercredi ni sur la pérénité éco
    - N'est pas certain d'incarner le rôle déploiement. En plus la carto des cartos n'avance pas (point avec Pierre repoussé 3x)
- Sébastien
    - cercle débutant où il n'y a personne le lundi : pertinence ?
    - oubli de dire aux non dev de venir en début de réunion du vendredi 
    - Mathilde et Capucine semblent en difficulté pour avancer sur les nouvelles instances de cercle (interface basique normalement mais trop difficile pour débuter après coup)
    - les besoins UX ne sont pas pris en compte par la communauté : 
    https://github.com/assemblee-virtuelle/semapps/labels/ux%20needed

### Amélioration
- Simon : [Pb avancement projet Cercles] Exemple avec un projet donné à Igor, qui a trainé : idée, mieux accompagner
- Jérémy : [OVH] ne pas oublier d'activer les backup automatiques sur les instances. Lancer une discussion AV sur le sujet.
- Yannick : communiquer sur le fait d'inviter les débutants au début de la review du vendredi
- Pour le flou sur les besoins des presta. : les informations vont arriver dans la semaine du 15 mars (qui paye et les spec.)
- Pour les réunions débutants, les débutants préviennent Sébastien sur le canal SemApps - Débutant avant le lundi matin 10h pour le sujet souhaité et la présence ou non.
- Ajouter le besoin UX https://github.com/assemblee-virtuelle/semapps/labels/ux%20needed dans le wiki Github pour les nouveaux
- D'une manière générale, que ce soit Simon et Seb (et Yannick plus tard), ils ne souhaitent plus s'occuper d'issue qui ne sont pas intégrées dans des prestations payantes. Simon va terminer son todo.

## Planning

Voir [Kanban](https://github.com/assemblee-virtuelle/semapps/projects/3)

Info. :

Ralentissement de l'implication bénévole de Simon pour SemApps pour aussi se concentrer sur son activité pro. et perso. Il reste disponible pour les questions et terminer les actions qu'il a commencées.
Idem pour Sébastien.

Ils restent motivés pour s'impliquer lors de prestations financées.

## Points techniques rapides

### Faire une librairie commune pour la carto

a voir avec Yannick et Simon (l'idée est plutôt de faire un tutoriel pour l'usage de la librairie)

### Grouped by 

utilisation d'un filtre de données pour faciliter l'affichage de relations réifiées ?
