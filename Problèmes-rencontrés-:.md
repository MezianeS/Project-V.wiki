Les problèmes rencontrés seront exposés ici. 

## Problèmes liés à la hauteur du site mobile.

Lors du passage de la maquette à la version web, j'ai rencontré mon premier problème qui était de fixer un slider ayant une hauteur qui s'adapte à chaque appareil. Ayant toujours appris à rendre les éléments responsives à l'horizontal via width: xxx%; Définir une hauteur fixe était compliqué, je me suis résolu après plusieurs jours à utiliser une hauteur fixe de 900pixels pour les smartphones.. Cela convient aux smartphone ayant une excellente résolution ( en général sur les modèles milieux & haut de gamme ). Mais en suivant le 640*360 dicté par Google cela ne m'a pas convenu Essais : container: height: 100% J'ai compris par la suite que je devais aussi utiliser cette mesure pour le body. Suites à plusieurs recherches, le vh (viewport height) me semble convenir parfaitement à l'index du site car totalement responsive.


## Problèmes liés à la navbar.
test


## Problèmes liés aux images dans les articles.

Un problème rencontré lors de la création de posts/show étant qu'il était impossible de pouvoir placer un élément en tête de page possédant comme propriété `position: absolute`.
Car tous les containers postés en dessous ne pouvaient pas s'imbriquer en dessous du container possédant l'img en `position: absolute;`.
Ils ( les containers ) se glissaient tous en dessous du container de l'image et ayant auparavant utilisé la `class card` sur l'index des articles l'idée de l'utiliser aussi sur posts/show fut la meilleure idée et la plus optimale. 

