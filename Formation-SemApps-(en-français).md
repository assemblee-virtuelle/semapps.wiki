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

Pour faciliter les échanges entre les débutants qui rencontrent des problèmes et l'équipe SemApps, rendez-vous sur le salon spécifique aux débutants sur Hubl [AV SemApps Débutants](https://virtual-assembly.hubl.world/circles/@https%3A//api.virtual-assembly.hubl.world/circles/34/@) ; toutes les informations de connexion sont [ICI](https://github.com/assemblee-virtuelle/semapps/wiki/Je-decouvre-SemApps-par-ou-commencer#les-canaux-de-discussion).

Pour la prise de note, c'est ici : 
[Notes des réunions pour débutants Semapps](https://pad.lescommuns.org/N1U6q8xDSHGXw5sj5bYk6g#)

# Suivi de la courbe d'apprentissage

Au fur et à mesure de votre formation, merci de renseigner le Semapps de l'Archipel au niveau des compétences : 
* https://archipel.assemblee-virtuelle.org/#/Skill<br>
Vous pourrez ensuite les visualiser sur la [CartoSemapps](https://fluidlog.gitlab.io/cartosemapps/#archipel) en filtrant "Person" et "skill".

# Présentation de semapps (vue utilisateur + Architecture technique globale)
* Voici une [présentation effectuée au SemWebPro en 2020](https://docs.google.com/presentation/d/17gOijhUaTqHybWh1ht72E65psVz1jRxqXKdIeACvI6Q/edit)
* [Vidéo du meetup Semapps du 20/03/2020](https://www.youtube.com/playlist?list=PLw8CdIbrt0JGevxI0q4iOwXWEgO-oHUwd)

# Les concepts fondateurs autour de Semapps

**Le Web Sémantique / LDP / SPARQL / JSON-LD**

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

# Pré-requis GIT

**Il est impératif de maitriser GIT pour installer Semapps** : <br>
* Formation GIT : [Présentation de GIT pour le projet Semapps](https://pad.lescommuns.org/rFTJQw55R-WTZUGRycb4sA#)
* Créer son compte sur le Github de l'AV : https://github.com/assemblee-virtuelle/semapps
* [Comment créer sa pair de clés de sécurité pour accéder au github](https://pad.lescommuns.org/PloYX2eLS-i3aTfd0h787w#)
* [Ma première Pull Request sur Semapps](https://pad.lescommuns.org/Xalc6G1jQgyKuPWdQxpFGw?view)

Voir aussi : <br>
* [git branch, checkout, merge, push sur une branche distante staging du dépot Flodio](https://pad.lescommuns.org/TqbqiYFuQN2Bpn2VmxrsXg#)

# Installer SemApps

Voir les différents guides sur : .
* [Installer les pré-requis pour Semapps (Nodejs et docker](https://pad.lescommuns.org/q2CSehk5QT-VXyHNe0qzgw#)
* Pour avoir un serveur Semapps "vide" fonctionnel en local de votre machine : [https://semapps.org/](https://semapps.org/)
> - [Create your first LDP server](https://semapps.org/docs/guides/ldp-server)
> - [Add a Data Management System](https://semapps.org/docs/guides/dms)
> - [Create an ActivityPub server](https://semapps.org/docs/guides/activitypub) <br>
* Pour installer rapidement un serveur ou un post local en utilisant le [Semapps-workbench](https://pad.lescommuns.org/CduVbOoETv2do_7G-G_4tA#)

Dans la suite des exos/tutos, nous expliquerons comment contribuer au code de Semapps.

Autres prises de notes autour de l'installation d'un serveur Semapps : 
- [PAD d'installation d'un serveur de prod Flodio](https://pad.lescommuns.org/KnlQ8rQBSaqKi1YkkTdJAQ?view)
- [PAD d'installation du serveur en local pour Flodio](https://pad.lescommuns.org/YT5kSgLRRzSTRBKqlK5vmw#)
- [Doc complete de Simon qui intègre tout, mais qui est plus complexe à lire](https://website-git-419guidepourinitialiserconfigureretdp-90041e.vercel.app/docs/guides/your_project/main) (à améliorer dans le temps...)

# Comprendre le fonctionnement et participer au code de Semapps

## Installer son environnement de dev

Nous conseillons vivement d'**installer un Linux** pour ne pas perdre son temps avec des "windowseries" et surtout, pour partager le même environnement que les autres développeurs.<br>
En plus de l'installation de SemApps, vous aurez besoin d'un éditeur de code comme Atom (gratuit), VisualStudio, Sublimtext, WebStorm...

## FAQ technique / tutoriels
* [Comment lancer et participer à un projet Semapps (Archipel)](https://pad.lescommuns.org/njtB4M-NRtOkMSoToKAArw?view)
* [Comment déployer un serveur Semapps en prod ?](https://pad.lescommuns.org/JvnxccNVTbuNrEeXM5JVCQ#)
* [Comment ajouter des classes dans Semapps](https://pad.lescommuns.org/PoW1qZkNRe-Zdt98RtaFlQ#)
* [Comment repartir avec une base Jena/Fuseki vierge ?](https://pad.lescommuns.org/n-m-24WmRMy3TpigPcK-gQ?view)
* [Comment transférer le contenu d'un dataset d'un projet Semapps à un autre ?](https://pad.lescommuns.org/8XDZCm-oQUGtLStysXfPsA#)

## Les briques techniques indispensables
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

### Node JS
La partie Middleware de Semapps tourne sous Node JS.
- https://oncletom.io/node.js/

### Reactjs
* https://fr.reactjs.org/tutorial/tutorial.html<br>
* https://www.grafikart.fr/formations/react
* [Note de la formation débutants du 19/04/2021 sur les hooks](https://pad.lescommuns.org/N1U6q8xDSHGXw5sj5bYk6g?view#)

### React-Admin
- Tutoriel : https://marmelab.com/react-admin/Tutorial.html
- Ici, un tutoriel pour comprendre comment personnaliser un thème
https://marmelab.com/blog/2020/09/11/react-admin-tutorials-build-your-own-theme.html
- React-Admin se base sur Material-UI, pour créer des composants...
https://material-ui.com/customization/theming/
Présentation [aux débutants le 10/05/2021](https://pad.lescommuns.org/N1U6q8xDSHGXw5sj5bYk6g?view)

### JSX + Babel
Syntaxe javascript plus lisible mais qui doit être traduit par un logiciel en JS (ici Babel).
Voir tuto ici : https://grafikart.fr/tutoriels/syntaxe-jsx-react-1314#autoplay
https://babeljs.io/

### Material UI
Framework de design sur lequel s'appuie React Admin. <br>
Implémentation pour React admin de material design.

https://material-ui.com/getting-started/supported-components/

### JSS
Material-ui utilise JSS, une solution "CSS-in-JS", pour apporter du style (CSS) à des composants.
https://github.com/cssinjs/jss

### Moleculer
Framework pour faciliter le développement de microservice qui fonctionne par message (et sur différents serveurs).

- https://moleculer.services/docs/0.14/usage.html
- Outil dans la console pratique pour visualiser ce qu'il se passe dans Moleculer
https://moleculer.services/docs/0.14/moleculer-repl.html

[Tests dans Moleculer](https://pad.lescommuns.org/R-m9fpvpTCuaYFaht1FuwA#)

### Jena - Fuseki
Jena est la base de donnée sémantique SPARQL utilisée dans Semapps.
https://jena.apache.org/documentation/fuseki2/

### ActivityPub
- https://fr.wikipedia.org/wiki/ActivityPub
- Rapport de stage en français d'un mec de Framasoft : https://frama.link/ActivityPubTech

# Autres briques/notions annexes
### Webpack
Nous n'utilisons pas directement webpack, mais une "sorte" de builder comme webpack. <br>
https://grafikart.fr/formations/webpack

### Boilerplate(s)
Nous retrouvons dans le dossier "Boilerplate", tous les projets/instances Semapps.<br>
On est plus dans notre cas sur le "concept" de boilerplate (littéralement "passe-partout"): https://en.wikipedia.org/wiki/Boilerplate_code <br>
Que sur l'utilisation du projet de template https://html5boilerplate.com/<br>
C'est une base de template sur laquelle on peut créer un projet.

### Redux
https://redux.js.org/

Dans Semapps, deux librairies ont été utilisées : une ancienne (avant react admin), un récente (depuis react admin). <br>
Les deux librairies sont une implémentation de Redux, mais **seulement la deuxième est maintenue**, car nous avons choisi d'utiliser react admin.

### Lerna
Lerna est un outil d'organisation des packages utilisant GIT et NPM.
https://github.com/lerna/lerna

### Vercel
Vercel est un logiciel en ligne de déploiement de projet Javascript. Il acceptent presque tous les frameworks JS existants.
Pour plus d'infos, voir : 
* [Comment déployer un serveur Semapps en prod ?](https://pad.lescommuns.org/JvnxccNVTbuNrEeXM5JVCQ#)

### Redis (Cache)
https://redis.io/

### Flodio

Flodio est une application qui peut se connecter à Semapps pour représenter ses données sous forme de graph en réseau.<br>
http://flod.io<br>
[Integration de Flodio dans Semapps](https://pad.lescommuns.org/SrBR_GvSQqK-cav9qM_Ebw?view) (Doc et formation en cours...)<br>
