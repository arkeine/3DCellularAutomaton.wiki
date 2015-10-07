# But
Créer un automate cellulaire avec web-GL.
Le calcule de l'état suivant est à faire en Weg-GL ainsi que le rendu.

# Données de l'automate
* Dimension : 3
* Alphabet : binaire (0,1)
* Réseau : 6 connexions (cube)
* Voisinage : Voisin proche (face à face)
* Règles de transition : Basée sur l'état de la cellule et sur celui des voisins proches. 

# Interface et fonctionnalité
## Prioritaires
L'interface est minimaliste et comprend :
* Un bouton pour passer à l'état suivant
* Une entrée (format non défini) pour la règle
* Un bouton créer un nouvel automate de dimension n et rempli aléatoirement
* L'état d'une cellule est indiquée par une couleur

## Secondaire
* Permetre de charger sa propre configuration de départ (format non défini)
* Ajouter des textures spécifique suivant l'état d'une cellule
* Mouvement de l'automate dans l'espace à l'aide de la souris
* D'autre idée risque de s'ajouter!