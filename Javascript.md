__var__ le scope des variables définies par var est soit global, soit le scope d'une fonction. Mais pas du block dans lequel elle se trouve. 
Par exemple, une variable déclarée dans une boucle for, elle-même intégrée dans une fonction: la variable sera disponible dans toute la fonction, y compris dans une autre boucle for.

__function declaration__: ```function nomDeMaFonction() {}```
__function exression__: ```var maVariable = function() {}```
__arrow function__: ```var maVariable = (item) => {}