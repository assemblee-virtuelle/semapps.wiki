_Retour vers [[Formation SemApps (en français)]]_

# Pré-requis

**Maitriser GIT** : <br>
* Formation GIT : [Présentation de GIT pour le projet Semapps](https://pad.lescommuns.org/rFTJQw55R-WTZUGRycb4sA#)
* Créer son compte sur le Github de l'AV : https://github.com/assemblee-virtuelle/semapps
* [Comment créer sa pair de clés de sécurité pour accéder au github](https://pad.lescommuns.org/PloYX2eLS-i3aTfd0h787w#)
* [Ma première Pull Request sur Semapps](https://pad.lescommuns.org/Xalc6G1jQgyKuPWdQxpFGw?view)

Voir aussi : <br>
* [git branch, checkout, merge, push sur une branche distante staging du dépot Flodio](https://pad.lescommuns.org/TqbqiYFuQN2Bpn2VmxrsXg#)

# Comprendre le fonctionnement et participer au code de Semapps
* [Comment lancer et participer à un projet Semapps (Archipel)](https://pad.lescommuns.org/njtB4M-NRtOkMSoToKAArw?view)
* [Comment déployer un serveur Semapps en prod ?](https://pad.lescommuns.org/JvnxccNVTbuNrEeXM5JVCQ#)
* [Comment ajouter des classes dans Semapps](https://pad.lescommuns.org/PoW1qZkNRe-Zdt98RtaFlQ#)
* [Comment repartir avec une base Jena/Fuseki vierge ?](https://pad.lescommuns.org/n-m-24WmRMy3TpigPcK-gQ?view)
* [Comment transférer le contenu d'un dataset d'un projet Semapps à un autre ?](https://pad.lescommuns.org/8XDZCm-oQUGtLStysXfPsA#)

# Les briques techniques à connaitre
## Javascript / JSON

Liste des "bonnes pratiques à connaitre" :
* Le JSON, ici un site pour trouver des exemples : https://jsonplaceholder.typicode.com/users
* [Les bases de JS](https://pad.lescommuns.org/_3EDcU_-TlOo9se-BXEnuQ#)
* La [destructuration](https://www.digitalocean.com/community/tutorials/understanding-destructuring-rest-parameters-and-spread-syntax-in-javascript-fr)
* [Callback / promises / async / await](https://grafikart.fr/tutoriels/promise-async-await-875#autoplay)
* [Fetch](https://grafikart.fr/tutoriels/fetch-1017)
* Les [fonctions "arrow"](https://www.w3schools.com/js/js_es6.asp#mark_arrow)
* En gros, il faut connaitre à minima la norme [ecmascript-2015/ES6](https://www.w3schools.com/js/js_es6.asp)
* Voir tuto de Grafikart : https://www.grafikart.fr/tutoriels/ecmascript-2015-757

## Reactjs

* https://fr.reactjs.org/tutorial/tutorial.html<br>
* https://www.grafikart.fr/formations/react
* [Note de la formation débutants du 19/04/2021 sur les hooks](https://pad.lescommuns.org/N1U6q8xDSHGXw5sj5bYk6g?view#)

## JSX + Babel
Syntaxe javascript plus lisible mais qui doit être traduit par un logiciel en JS (ici Babel).
Voir tuto ici : https://grafikart.fr/tutoriels/syntaxe-jsx-react-1314#autoplay
https://babeljs.io/

## Material UI
Framework de design sur lequel s'appuie React Admin. <br>
Implémentation pour React admin de material design.

https://material-ui.com/getting-started/supported-components/

## JSS
Material-ui utilise JSS, une solution "CSS-in-JS", pour apporter du style (CSS) à des composants.
https://github.com/cssinjs/jss

## Webpack
Nous n'utilisons pas directement webpack, mais une "sorte" de builder comme webpack. <br>
https://grafikart.fr/formations/webpack

## Boilerplate(s)

Nous retrouvons dans le dossier "Boilerplate", tous les projets/instances Semapps.<br>
On est plus dans notre cas sur le "concept" de boilerplate (littéralement "passe-partout"): https://en.wikipedia.org/wiki/Boilerplate_code <br>
Que sur l'utilisation du projet de template https://html5boilerplate.com/<br>
C'est une base de template sur laquelle on peut créer un projet.

## Redux
https://redux.js.org/

Dans Semapps, deux librairies ont été utilisées : une ancienne (avant react admin), un récente (depuis react admin). <br>
Les deux librairies sont une implémentation de Redux, mais **seulement la deuxième est maintenue**, car nous avons choisi d'utiliser react admin.

## React-Admin

- Tutoriel : https://marmelab.com/react-admin/Tutorial.html

- Ici, un tutoriel pour comprendre comment personnaliser un thème
https://marmelab.com/blog/2020/09/11/react-admin-tutorials-build-your-own-theme.html

- React-Admin se base sur Material-UI, pour créer des composants...
https://material-ui.com/customization/theming/

Présentation [aux débutants le 10/05/2021](https://pad.lescommuns.org/N1U6q8xDSHGXw5sj5bYk6g?view)

## Lerna
Lerna est un outil d'organisation des packages utilisant GIT et NPM.
https://github.com/lerna/lerna

## Jena - Fuseki
Jena est la base de donnée sémantique SPARQL utilisée dans Semapps.
https://jena.apache.org/documentation/fuseki2/

## Node JS

- https://oncletom.io/node.js/

## Moleculer
Framework pour faciliter le développement de microservice qui fonctionne par message (et sur différents serveurs).

- https://moleculer.services/docs/0.14/usage.html
- Outil dans la console pratique pour visualiser ce qu'il se passe dans Moleculer
https://moleculer.services/docs/0.14/moleculer-repl.html

[Tests dans Moleculer](https://pad.lescommuns.org/R-m9fpvpTCuaYFaht1FuwA#)

## ActivityPub

- https://fr.wikipedia.org/wiki/ActivityPub
- Rapport de stage en français d'un mec de Framasoft : https://frama.link/ActivityPubTech

## Vercel

Vercel est un logiciel de déploiement de projet Javascript. Il acceptent presque tous les frameworks JS existants.
Pour plus d'infos, voir : 
* [Comment déployer un serveur Semapps en prod ?](https://pad.lescommuns.org/JvnxccNVTbuNrEeXM5JVCQ#)

## Redis (Cache)
https://redis.io/

## Flodio

Flodio est une application qui peut se connecter à Semapps pour représenter ses données sous forme de graph en réseau.<br>
http://flod.io<br>
[Integration de Flodio dans Semapps](https://pad.lescommuns.org/SrBR_GvSQqK-cav9qM_Ebw?view) (Doc et formation en cours...)<br>

_Retour vers [[Formation SemApps (en français)]]_