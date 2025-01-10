Ce guide est destiné aux développeurs qui auront à maintenir le code dans le futur. 
Vous pouvez consulter le guide d'utilisation pour des informations plus générales. 

## Organisation du programme 

Le programme est organisé en plusieurs fichier distincts : 
- **caporalCli.js** est le fichier principal qui permet de faire le lien entre l'utilisateur qui rentre des lignes de commandes et les actions réalisées sur les collections et sur les questions. 
- **collectionQuestions.js** est le fichier qui permet la gestion des collections de questions. Ce fichier est appelé par caporalCli.js pour afficher les collections, compter les questions, modifier la collection... 
- **giftParser.js** est le fichier qui permet de Parse les collections c'est à dire d'extraire les informations des fichiers gift. Il est appelé dans collectionQuestions.js. 
- **vCard.js** est le fichier qui permet la gestion des VCards, il est appelé par caporalCli.js lorsqu'un enseignant veut créer sa VCard. 
- **examen.js** est le fichier encore en cours de création qui permet de simuler le passage d'un examen. 

## Maintenance réalisée
Avant l'étape de maintenance, il a été nécessaire d'effectuer des tests et d'identifier les bugs a corriger grâce à différents scénarios de tests tous recensés dans une cahier de recette disponible [ici](https://docs.google.com/document/d/1xo-h9RcGza3b5L224hoWEJoxuyB6RY3DBEBRE0tO_fU/edit?usp=sharing). 

Lors de notre maintenance, nous avons rectifié quelques bugs et apporté quelques améliorations dans le projet. 

Premièrement, nous avons fait en sorte que lors de la création de VCard, le nom du fichier ne soit pas toujours le même et n'écrase pas le précédent. 

Nous avons également réparé l'affichage de l'histogramme Vega_Lite des statistiques de collections. 

Puis, nous avons rajouté des conditions dans la création des collections, si elles ne respectent pas les contraintes (nombre de questions, unicité...) elles ne seront pas créées. 

Finalement, nous avons rectifié l'affichage lorsqu'un type demandé n'existe pas lors de l'affichage des questions. 

En terme d'amélioration, nous avons permis a l'utilisateur de saisir le nom de la collection après avoir run la ligne de commande si jamais il ne l'a pas mis dans la ligne de commande. 
Nous avons rajouté cette option également pour l'ID de la question et pour le mot clé recherché. 

Finalement, lors de la création de VCard, l'utilisateur devait rentrer ses données dans l'ordre dans la ligne de commande. Désormais, le programme lui demande de les saisir après. 

## Pistes d'évolution à moyen terme 
Nous avons remarqué plusieurs pistes d'évolution. 
Premièrement il faudrait finir et connecter à caporalCli le fichier examen.js afin de pouvoir simuler le passage d'examen. Ensuite, il faudrait développer la dernière fonctionnalité qui est de pouvoir comparer un collection avec le profil moyen. 
Enfin, nous pensons également à mettre en place un menu plus fluide et plus simple à utiliser qui permettrait de manipuler ce logiciel plus facilement. 

