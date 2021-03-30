# Présentation

Bienvenu dans les formations SemApps.
L'objectif est de lister ci-dessous un contenu (ou des liens) permettant à un.e nouveau.elle dev de monter en compétence sur toutes les briques techniques de SemApps.

# Avant de commencer

Nous nous sommes donné une logique pour faire cette formation qui pourra être remise en cause à l'avenir ou être améliorée.
Nous conseillons aux nouveaux de s'inspirer de cela (dans l'ordre) : 
1. Avoir une vision de l'architecture globale de SemApps et du paradigme du web sémantique.
2. Savoir installer et utiliser SemApps
3. Installer son environnement de dev
4. Commencer à développper par la partie front, puis intermédiaire, pour terminer par le back et les données.
5. Faire chaque exercice spécifique à chaque brique (en cours de développement)
6. Essayer de répondre à une issue
7. Répondre aux questions des autres débutants :)

# Outils de communication

Pour faciliter les échanges entre les débutants qui rencontrent des problèmes et l'équipe SemApps, rendez-vous sur le [channel spécifique aux débutants](https://app.element.io/#/room/#semapps-debutants:matrix.virtual-assembly.org)

Pour la prise de note, c'est ici : 
[Notes des réunions pour débutants Semapps](https://pad.lescommuns.org/N1U6q8xDSHGXw5sj5bYk6g#)

# Suivi de la courbe d'apprentissage

Au fur et à mesure de votre formation, merci de renseigner le Semapps de l'Archipel au niveau des compétences : 
* https://archipel.assemblee-virtuelle.org/#/Skill<br>
Vous pourrez ensuite les visualiser sur la [CartoSemapps](https://fluidlog.gitlab.io/cartosemapps/#https://data.virtual-assembly.org/sparql/) en filtrant "Person" et "skill".

# Formation sur les briques SemApps

## Architecture globale de SemApps
* Voici une [présentation effectuée au SemWebPro en 2020](https://docs.google.com/presentation/d/17gOijhUaTqHybWh1ht72E65psVz1jRxqXKdIeACvI6Q/edit)
* [Vidéo du meetup Semapps du 20/03/2020](https://www.youtube.com/playlist?list=PLw8CdIbrt0JGevxI0q4iOwXWEgO-oHUwd)

## Le Web Sémantique / LDP / SPARQL / JSON-LD

* Petite [vidéo sur le Linked-data](https://www.youtube.com/watch?v=4x_xzT5eF5Q)
Pour comprendre le web sémantique, vous avez : 
* https://fr.wikipedia.org/wiki/Web_s%C3%A9mantique
* Le MOOC https://www.fun-mooc.fr/courses/course-v1:inria+41002+self-paced/about
* Les tutos de Yannick sur : 
  * [le Web sémantique / la sémantisation des données](https://pad.lescommuns.org/yKn4_-IOQKC7SZPErazTwQ?view#)
  * [le distribué / LDP](https://pad.lescommuns.org/EyjrWhRuSmCqjwlcawIzTA#)
  * [Vulgarisation de la spécification LDP pour Semapps](https://pad.lescommuns.org/9RpnwYZ6QaWoCPKG08iAUg#)
* [Tutoriel SPARQL](https://jena.apache.org/tutorials/sparql.html)
* [Cours sur le format OWL](https://www6.inrae.fr/mia-paris/content/download/4478/42224/version/1/file/cours+OWL.pdf)
* [Tuto sur le JSON/LD](https://pad.lescommuns.org/y3uedIYwSs-1K8FmZIoTHA#)

## Savoir installer et utiliser SemApps

Voir les différents guides sur : .
- [Create your first LDP server](https://semapps.org/docs/guides/ldp-server)
- [Add a Data Management System](https://semapps.org/docs/guides/dms)
- [Create an ActivityPub server](https://semapps.org/docs/guides/activitypub)
Et en français : 
- [Comment lancer Archipel en local avec le template Moleculer](https://pad.lescommuns.org/njtB4M-NRtOkMSoToKAArw?view)
- [Comment ajouter une nouvelle classe à Semapps ?](https://pad.lescommuns.org/PoW1qZkNRe-Zdt98RtaFlQ?view)

Pour info : 
- [PAD d'installation du serveur de la FabMob](https://pad.lescommuns.org/KnlQ8rQBSaqKi1YkkTdJAQ?view)
- [PAD d'installation du serveur Semapps en local pour Flodio](https://pad.lescommuns.org/YT5kSgLRRzSTRBKqlK5vmw#)
- [Doc complete de Simon qui intègre tout, mais qui est plus complexe à lire](https://website-git-419guidepourinitialiserconfigureretdp-90041e.vercel.app/docs/guides/your_project/main) (à améliorer dans le temps...)

## Installer son environnement de dev

Nous conseillons vivement d'**installer un Linux** pour ne pas perdre son temps avec des "windowseries" et surtout, pour partager le même environnement que les autres développeurs.<br>
En plus de l'installation de SemApps, vous aurez besoin d'un éditeur de code comme Atom (gratuit), VisualStudio, Sublimtext, WebStorm...

## Les exos/tutos (AV ou autres) des briques utilisées par SemApps

### Fonctionnement de Semapps
* [Comment ajouter des classes dans Semapps](https://pad.lescommuns.org/PoW1qZkNRe-Zdt98RtaFlQ#)

### Javascript / JSON

Liste des "bonnes pratiques à connaitre" :
* Le JSON, ici un site pour trouver des exemples : https://jsonplaceholder.typicode.com/users
* [Les bases de JS](https://pad.lescommuns.org/_3EDcU_-TlOo9se-BXEnuQ#)
* La [destructuration](https://www.digitalocean.com/community/tutorials/understanding-destructuring-rest-parameters-and-spread-syntax-in-javascript-fr)
* [Callback / promises / async / await](https://grafikart.fr/tutoriels/promise-async-await-875#autoplay)
* [Fetch](https://grafikart.fr/tutoriels/fetch-1017)
* Les [fonctions "arrow"](https://www.w3schools.com/js/js_es6.asp#mark_arrow)
* En gros, il faut connaitre à minima la norme [ecmascript-2015/ES6](https://www.w3schools.com/js/js_es6.asp)
* Voir tuto de Grafikart : https://www.grafikart.fr/tutoriels/ecmascript-2015-757

### Reactjs

https://fr.reactjs.org/tutorial/tutorial.html<br>
https://www.grafikart.fr/formations/react

### JSX + Babel
Syntaxe javascript plus lisible mais qui doit être traduit par un logiciel en JS (ici Babel).
Voir tuto ici : https://grafikart.fr/tutoriels/syntaxe-jsx-react-1314#autoplay
https://babeljs.io/

### Material UI
Framework de design sur lequel s'appuie React Admin. <br>
Implémentation pour React admin de material design.

https://material-ui.com/getting-started/supported-components/

### Webpack
Nous n'utilisons pas directement webpack, mais une "sorte" de builder comme webpack. <br>
https://grafikart.fr/formations/webpack

### Boilerplate(s)

On est plus dans notre cas sur le "concept" de boilerplate (littéralement "passe-partout"): https://en.wikipedia.org/wiki/Boilerplate_code <br>
Que sur l'utilisation du projet de template https://html5boilerplate.com/<br>
C'est une base de template sur laquelle on peut créer un projet.

### Redux
https://redux.js.org/

Dans Semapps, deux librairies ont été utilisées : une ancienne (avant react admin), un récente (depuis react admin). <br>
Les deux librairies sont une implémentation de Redux, mais **seulement la deuxième est maintenue**, car nous avons choisi d'utiliser react admin.

### React-Admin

- https://marmelab.com/react-admin/Tutorial.html

- Ici, un tutoriel pour comprendre comment personnaliser un thème
https://marmelab.com/blog/2020/09/11/react-admin-tutorials-build-your-own-theme.html

- React-Admin se base sur Material-UI, pour créer des composants...
https://material-ui.com/customization/theming/

### Jena - Fuseki

### Node JS

- https://oncletom.io/node.js/

### Moleculer
Framework pour faciliter le développement de microservice qui fonctionne par message (et sur différents serveurs).

- https://moleculer.services/docs/0.14/usage.html
- Outil dans la console pratique pour visualiser ce qu'il se passe dans Moleculer
https://moleculer.services/docs/0.14/moleculer-repl.html

[Tests dans Moleculer](https://pad.lescommuns.org/R-m9fpvpTCuaYFaht1FuwA#)

### ActivityPub

- https://fr.wikipedia.org/wiki/ActivityPub
- Rapport de stage en français d'un mec de Framasoft : https://frama.link/ActivityPubTech

### Vercel

### Flodio

Flodio est une extention pour représenter les données sous forme de graph en réseau.<br>
http://flod.io<br>
[Integration de Flodio dans Semapps](https://pad.lescommuns.org/SrBR_GvSQqK-cav9qM_Ebw?view) (Doc et formation en cours...)<br>
