# Td_python_AICE-pluie-entre-les-batiments

# La pluie entre les bâtiments

Algorithme Python permettant de calculer la quantité totale d’eau retenue entre des bâtiments après une forte pluie.

## Énoncé

On observe une rangée de bâtiments de côté.

La liste `hauteurs` contient la hauteur de chaque colonne, exprimée en cubes identiques :

- une valeur positive représente un bâtiment ;
- `0` représente un espace vide ;
- l’eau peut être retenue entre deux bâtiments suffisamment hauts ;
- l’eau s’écoule librement par les deux extrémités de la rangée.

La fonction demandée est :

```python
solution(hauteurs)
