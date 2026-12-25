# Les monstres

> Game Design Document › [WIP] Environnement de jeu
> Created by Mélodie KOUY , last modified on oct. 05, 2025

Des monstres vont attaquer le joueur lorsque celui-ci s’approche trop près.

Le système de combat s’active lorsque le monstre entre en contact avec le personnage joueur. (voir [\[WIP\] Système de combat](WIP-Système-de-combat) )

Lorsqu’un joueur vainc un monstre, il obtient de l’expérience. (voir [https://docs.google.com/spreadsheets/d/1NmuP1ArasnQFTpleJSAU2O9dx7T4G04AIIhVuGhOvok/edit?usp=sharing](https://docs.google.com/spreadsheets/d/1NmuP1ArasnQFTpleJSAU2O9dx7T4G04AIIhVuGhOvok/edit?usp=sharing) )

Nomenclature Confluence : ID - Nom de l’espèce

Pour voir l’ensemble des paramètres atomiques : [https://docs.google.com/spreadsheets/d/1NmuP1ArasnQFTpleJSAU2O9dx7T4G04AIIhVuGhOvok/edit?usp=sharing](https://docs.google.com/spreadsheets/d/1NmuP1ArasnQFTpleJSAU2O9dx7T4G04AIIhVuGhOvok/edit?usp=sharing)

# Paramètres Atomiques

Ci-dessous l’ensemble des paramètres possibles, lorsqu’elle est sélectionnée, elle est indiquée par une autre couleur

## Narratif

|                         |        |      |                                     |        |      |                 |        |      |                  |               |                     |
|-------------------------|--------|------|-------------------------------------|--------|------|-----------------|--------|------|------------------|---------------|---------------------|
| QTE apparition interval |        |      | Shrinking speed of timing indicator |        |      | Quantity of QTE |        |      | Position of QTEs |               |                     |
| Easy                    | Normal | Hard | Easy                                | Normal | Hard | Easy            | Normal | Hard | Easy             | Normal        | Hard                |
| 1.5s                    | 1s     | 0.4s | 1s                                  | 0.8s   | 0.5s | 4               | 6      | 10   | Centered         | Specific zone | All over the screen |

## Poétique

|                       |        |      |                                    |        |      |                    |        |      |                                                 |          |           |                                                  |          |           |
|-----------------------|--------|------|------------------------------------|--------|------|--------------------|--------|------|-------------------------------------------------|----------|-----------|--------------------------------------------------|----------|-----------|
| Quantity of obstacles |        |      | Quantity of gaps between obstacles |        |      | Speed of obstacles |        |      | Position of damage orb relative to anterior gap |          |           | Position of damage orb relative to posterior gap |          |           |
| Easy                  | Normal | Hard | Easy                               | Normal | Hard | Easy               | Normal | Hard | Easy                                            | Normal   | Hard      | Easy                                             | Normal   | Hard      |
| 8                     | 16     | 32   | 3                                  | 2      | 1    | Slow               | Medium | Fast | In front                                        | One line | Two lines | In front                                         | One line | Two lines |

## Lyrique

|                    |        |       |                    |        |         |                 |        |      |
|--------------------|--------|-------|--------------------|--------|---------|-----------------|--------|------|
| Size of the circle |        |       | Complexity of path |        |         | Speed of circle |        |      |
| Easy               | Normal | Hard  | Easy               | Normal | Hard    | Easy            | Normal | Hard |
| Large              | Medium | Small | Simple             | Medium | Complex | Slow            | Medium | Fast |

## Argumentative

|              |        |      |                          |        |      |                                   |                |                  |
|--------------|--------|------|--------------------------|--------|------|-----------------------------------|----------------|------------------|
| Timer length |        |      | Length of argument chain |        |      | Complexity of arguments modifiers |                |                  |
| Easy         | Normal | Hard | Easy                     | Normal | Hard | Easy                              | Normal         | Hard             |
| 3m           | 2m     | 1m   | 2                        | 4      | 6    | One condition                     | Two conditions | Three conditions |
