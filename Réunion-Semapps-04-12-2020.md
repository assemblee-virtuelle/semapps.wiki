# Réunion Semapps 04/12/2020

## Relevée de décisions

 - Nous sommes motivés à proposer à Mathilde Sauvage le service civique.
 - Des tags spécifiques peuvent être ajoutés pour chaque cas d'usage dans la page Chantier
 - Seb. assure pour le moment la veille de la page Chantier (s'assurer que le kanban ne dorme pas)
 - Réunion gouvernance : début janvier lors de la résidence + identifier un rôle sur le suivi de l'implémentation ontologie PAIR dans SemApps
 - ADEME OSEONS : phase de clarification de besoin par Pierre, soutien Gabriel
 - Résidence : faire une constellation autour de SemApps : OK
 - Prochaine réunion Revue de sprint:
     - 1. Revue de sprint rapide
     - 2. 6 chapeau de De Bono sur le format de la revue de sprint
     - 3. continuer la question de la stratégie de financement du coeur
     - 4. appel à projet ADEME OSEONS si le temps et pas déjà géré dans un espace dédié

## Notes d'étonnements

 - Pierre a échangé avec Julien Valini en espérant réussir à le motiver à entrer dans l'équipe SemApps
- trouver un nom pour la carto en réseau sur Semapps ? avant fin 2020 : sondage de Yannick
    - https://pad.lescommuns.org/H4X8mPaYREOOUs-24h6YUw#
- point sur les chantiers non évoqué

**Présents**:

 - Guillaume (scribe)
 - Jérémy (animateur)
 - Yannick
 - Valentine
 - Simon
 - Seb
 - Gabriel
 - Guillaume 
 - Pierre

## Détails

Ordre du jour 
-  Point sur les services civiques
    -  Mathilde semble être une bonne candidate, seul bémol elle aimerait faire un stage dans un autre domaine en parallèle du SC (à partir de février). Elle travaillerait néanmoins sérieusement sur le SC.
- Revue de sprint 
    - Simon : 
        - Correction de bugs
        - Documentation sur l'installation d'un projet SemApps (toujours en cours)
    - Sébastien : 
        - Authentification:
            - https://archipel.assemblee-virtuelle.org/
        - Pagination & cache ActivityPub:
            - Ex: https://colibris.social/actors/lafabrique/outbox
        - Création d'une page chantier 
            - https://github.com/assemblee-virtuelle/semapps/projects
            - Référent du kanban : Seb
            - Créer des tags par cas d'usage : CdlT, Passerrelle etc. pour identifier qui a besoin de quoi, qui peut financer quoi. 
    - Yannick: CartoSemapps 
        - [Lien vers la démo](https://fluidlog.gitlab.io/cartosemapps/#https://data.virtual-assembly.org/sparql/)
        - [Cherche nom](https://pad.lescommuns.org/H4X8mPaYREOOUs-24h6YUw#)
        - Moteur de recherche
        - Vue Graphe ou focus+context
        - Possibilité de (dé)sélection des classes ou relations
        - Flod (concept): Vue graphe + page compbinée
        - Projets en cours : [FabMob](http://frama.link/cartofabmob) & [UTT](http://frama.link/cartoutt)
        - Point prévu avec David et Adrien pour voir les convergences sur les 3 projets de carto en réseau.
    - Valentine: travaux sur le logo SemApps
        - https://pad.lescommuns.org/FVoMMJ89TPKYqC8FkXza5w?both
    - Simon : A documenter


- réunion à prévoir sur la gouvernance
    - On l'organise début janvier pendant la résidence
- point sur l'ontologie PAIR
    - il y a eu réunions, vidéos qui ont déjà présenté ce sujet
    - https://www.youtube.com/watch?v=Rk_DcmmI9p0
    - implémentation PAIR dans SemApps https://github.com/assemblee-virtuelle/semapps/issues/452

- stratégie pour financer le coeur (c'est lié)
    - Pas suffisamment d'énergie sur le coeur de SemApps
    - Pas mal de projets basés sur SemApps
    - La réalité : Pour l'instant peu d'énergie sur & vers le coeur
    - Très peu d'argent est rebasculé sur le coeur de SemApps
        - Ce ne serait pas un problème si les projets commerciaux aboutissaient sur le développement de nouvelles fonctionnalités
    - Problématique de notre organisation
        - Quid de la stratégie produit 
            - Passerelle Normandie a besoin de la fédération, Seb doit-il développer bénévolement la fédération. 
    - **D'où l'intérêt de construire une stratégie de financement du coeur !** Chantier fédération : Qui le finance, comment on le finance ?
        - On est tous d'accord que c'est important. Le problème c'est de passer à l'action. Qui quand comment. 
        - 26 000 d'apport d'affaires à répartir par le CA de l'AV + 34 000 € pour SemApps dans Prats : Des sous sont à venir. 
        - 
    - Document de travail pour le financement : https://docs.google.com/spreadsheets/d/11JgxO8-icvSFXVxqSEx9i7O9W5QFOYAL/edit#gid=51473485
    - **Solutions**
        - Chiffrer les fonctionnalités / chantiers 
        - Clarifier la répartition de l'argent
            - De l'AV vers SemApps
        - Clarifier la répartition des besoins
            - De SemApps vers l'AV
        - Travailler sur la SCIC
-  appel à projet ADEME OSEONS:
    -  16000 € de budget pour livrer plusieurs SemApps connectées entre elles
    -  En gros, la mission est la suivante (copié collé issu du fichier sur les livrables")

    L2.c.AV.1 : 3 ateliers colaboratifs de conception du "modèle sémantique des concepts" (MSC) de l'écosystème low tech
    L2.c.AV.2 : Réalisation de l'ontologie passerelle entre le MSC et le logiciel SemApps
    L2.c.AV.3 : Intégration de l'ontologie dans SemApps configuration du logiciel et déploiement d'une plateforme de test.
    L2.c.AV.4 : 3 ateliers de feedback et itérations de la plateforme
    L2.c.AV.5 : Déploiement d'une instance par terrain d'expérimentation et d'une instance d'agrégation à l'échelon macroscopique.
    L2.c.AV.6 : Support et amélioration continue
    L2.c.AV.7 : Documentation : Code source, Modèle sémantique de concepts, ontologie, usages, bonnes pratiques.


    -  A priori il n'y a pas de budget déjà dédié au coeur SemApps
    -  OSEONS porte le projet en sous-traitance à AV qui sous-traite. Trouvons les prestataires dans notre périmètre.
    -  Prochaine étape : clarifier le besoin => cahier des charges plus approfondi
    -  **Pierre et Gabriel se chargent de clarifier le besoin.** 
- ~~6 chapeau de De Bono sur le format de la revue de sprint~~
- résidence : faire une constellation autour de SemApps : OK
- ~~point sur les chantiers~~


## Réaction de Yannick

Pour ne pas gêner la discussion, je colle là mon retour a chaud.

J'ai envie de partager que je prends un grand plaisir à vous écouter, mais je me méfie de ces grandes réunions (que j'ai souvent déjà vécu pendant mes 10 ans d'AV) dans laquelle il y a beaucoup de monde et trop de sujets.
Je m'attendais à un point plus technique, et je n'avais pas prévu de passer du temps à écouter des échanges émotionnels (même si j'aime ça).

Je comprends qu'un sprint doit contenir cela, et donc actuellement, ce n'est pas le type de réunion dont j'ai besoin.

Je préfère (et c'est personnel) aller chercher les infos au moment où j'en ai besoin, pour avancer dans mon projet.

C'est le SI de l'AV qui devrait à l'avenir me permettre de savoir "qui sait quoi et qui fait quoi" qui pourra répondre à mes besoins sans dépenser trop de temps à chercher l'info (d'ou le besoin de carto). 
A mon sens, pour que tout le monde ait toutes les infos, il faut une réunion de type "daily", ou chacun présente : 
- ce qu'il a fait
- ce qu'il va faire
- ses problèmes et besoins, en 3 min sans entrer dans les détails.
C'est ce que j'attendais, mais je sais que tout ce qui est dit est juste.

Je suis navré de ne pas prendre le temps de participer à toutes ces discussions émotionnelles nécessaires pour réaliser un commun.

Pour le moment, j'ai besoin, pour avancer dans mon projet de carto, de "consommer" Semapps (même si je n'aime pas ce mot), techniquement, sans entrer dans les détails.
Et je pense que l'AV a tout intérêt à créer un "SAS" pour les individus, qui comme moi, sur un moment de leur vie, ne souhaitent plus entrer dans ces longues discussions.

Ce ne sera peut-être pas toujours le cas, mais c'est comme ça aujourd'hui pour moi.

Merci de votre compréhension, je vous aime et j'aime ce que vous faites, et j'espère revenir à un moment dans le moov'. Je passerai vous voir en Normandie.

Je continuerai de venir tous les vendredis a 14h pour les points Semapps.

Des bisous.