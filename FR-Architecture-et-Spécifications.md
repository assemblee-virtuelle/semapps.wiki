Entièrement basés sur des standards ouverts, les composants de SemApps sont conçus pour être indépendants, interopérables et  interchangeables, de telle sorte que la base de données, l’ontologie, le serveur ou les interfaces pourront être remplacés par d’autres briques logicielles respectant elles-mêmes ces standards.
SemApps est enfin construit sur une approche “Ontology Driven Architecture” permettant de construire “à la volée” des applications métiers à partir des ontologies qu’on lui fournit.


SemApps est composé de 3 briques : 
* Un back-office - base de donnée -> tripleStore + ACL
* Un middleware - qui fait l'interface -> Serveur Solid ( Authentification/identification, LDP, ActivityPub?)
* Un front-office - La visualisation de données sémantiques sous différentes formes


# Back-office
Technlogie: TripleStore Jenna

# Middleware
Technologie : node.js basé sur express.js

# Front-office
Technologie : REACT + web-component


* Une gestion des identités et des contrôles d’accès à l’aide des standards WebID-OIDC, et WebACL.
* Des connecteurs basés sur OpenAPI, ActivityPub OpenAPI sert uniquement à décrire les API LDP. 
