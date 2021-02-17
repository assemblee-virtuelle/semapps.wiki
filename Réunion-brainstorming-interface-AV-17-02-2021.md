## Enjeu

Créer une instance SemApps permettant de visualiser les activités de l'AV, et notamment l'activités des rôles, projets et groupes de travail.

Contrairement à l'instance Archipel qui fonctionne plutôt comme un back-office pour laquelle nous n'avons pas l'intention de créer d'UX particulier, cette instance aurait un enjeu important d'UX, puisqu'il s'agit de permettre à la communauté AV de s'en emparer.

Il y a aussi eu l'idée de faire une instance dédiée aux chantiers, en mettant en valeur les opportunités de réalisation, mais aussi en valorisant le co-financement. Cependant il semble que c'est un autre objectif et qu'il est préférable de ne pas mélanger les deux.

## Nom de domaine

Plusieurs possibilités:
- cercles.assemblee-virtuelle.org
- orga.assemblee-virtuelle.org
- communauté.assemblee-virtuelle.org
- ...

## Organisation des pages

### Première itération

#### Page cercles

Liste tous les cercles classés par type:
- Rôle
- Projet
- Groupe de travail

#### Page cercle

Même page pour les `Group` et `Project`.

* Description (markdown)
* Liens (chat, drive, calendrier, repo Github...)
* Contributeurs
    * Action: Devenir contributeur
* Tâches en cours
    * Voir toutes les tâches
    * Ajouter une tâche
* Boîte à idées
    * Voir toutes les idées
    * Ajouter une idée
* Documents (compte-rendus, tutoriels...)
    * Voir tous les documents
    * Ajouter un document

### Itérations suivantes

A ajouter:
* Réunions liées à un cercle (calendrier)
* Commentaire sur une tâche ou une idée (via ActivityPub ?)
* Gestions des sous-tâches (une tâche peut être divisée en plusieurs sous-tâches)

## Données nécessaires

(Entre paranthèse ce qui concernera d'autres itérations)

* Group
    * Rôles (cercles) et groupes de travail de l'AV
    * Propriétés
        * `label`
        * `description`
        * `webPage` (liens drive, chat, github, etc)
    * Relations:
        * `partOf` -> AV
        * `hasType` -> GroupType
        * `membershipActor` -> MembershipAssociation
* Project
    * Projets portés par l'AV
    * Propriétés
        * `label`
        * `description`
        * `webPage` (liens drive, chat, github, etc)
    * Relations:
        * `supportedBy` -> AV 
        * `hasStatus` -> ProjectStatus
        * `involvementActivity` -> ProjectInvolvementAssociation
* Role (en cours d'implémentation par Simon)
    * Rôle dans un `Group` ou un `Project`
    * Valeurs possibles
        * Référent
        * Soutien
        * Contributeur
        * ... 
* Task
    * Propriétés:
        * `label`
        * `description`
        * `dueDate`
    * Relations:
        * `hasStatus` -> TaskStatus
        * `assignedTo` -> Person
        * `concerns` -> Project ou Group
        * (`hasPart` -> Task)
* Document (ou ConceptBasedResource)
    * Propriétés
        * `label`
        * `description`
    * Relation
        * `refers` -> Project ou Group
        * `documentedBy` -> Actor (par défaut celui qui a posté le document)
        * `hasType` -> DocumentType
* Idea
    * Propriétés:
        * `label`
        * `description`
    * Relations:
        * `brainstormedBy` -> Actor (par défaut celui qui a posté l'idée)
        * `concretizedBy` -> Task
        * (`hasType` -> IdeaType)

### Types

> Pour simplifier, tous les types seront mis dans le même container (/types)

* GroupType
    * Valeurs possibles:
        * Groupe de travail
        * Rôle
* DocumentType
    * Valeurs possibles
        * Compte rendu
        * Code social
        * Tutoriel
        * ...
* (IdeaType)
    * Valeurs possibles
        * Proposition
        * Feedback
        * Question
        * Objection

### Status

> Pour simplifier, tous les statuts seront mis dans le même container (/status)

* ProjectStatus
    * Valeurs possibles:
        * En cours
        * Terminé
        * ...
* TaskStatus
    * Valeurs possibles:
        * En cours
        * Terminé
        * ...


## Inspiration

* Alice a partagé:
    * https://contribuer.coopdescommuns.org/
    * https://www.rust-lang.org/governance


## Idées supplémentaires

* Les commentaires pourraient être gérés par ActivityPub (`as:Note`), pour faciliter les notifications. Il n'y a pas vraiment de notion de commentaire de PAIR.

* L'idée de cette instance est de n'inclure que les données qui ont du sens par rapport à l'objectif. Par exemple, cela n'aurait pas de sens d'inclure la liste de toutes les organisations qui sont sur Archipel. Par contre on peut très bien créer des liens vers ces données, en permettant, par exemple, à l'utilisateur d'aller consulter le profil d'une organisation présente sur Archipel.
