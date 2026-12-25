# 04 - Boss du pied

> Game Design Document › [WIP] Environnement de jeu › Les monstres
> Created by Mélodie KOUY , last modified on oct. 13, 2025

![image-20250928-232659.png](../../../00-attachments/12681247/19431597.png)

# Paramètres Atomiques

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
