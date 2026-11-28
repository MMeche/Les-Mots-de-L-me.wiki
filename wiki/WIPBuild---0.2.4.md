# [WIP][Build] - 0.2.4

> Tuto Jira › Comptes rendu de réunion › 5 - Prototypage Playtest
> Created by Mélodie KOUY on nov. 09, 2026

# Title Screen

- P0 : le sous menu de Jouer est affiché avant qu'on ne clique sur le bouton

&nbsp;

- P1 : griser le bouton quitter quand on sélectionne la touche Jouer

# Combat

- P0 : rajouter l'UV du monstre (remettre le monstre)
- P0 : masquer la selection des mini-jeux dès qu'on en a sélectionné un
- P0, BUG : il peut arriver qu'on ne puisse pas sélectionner de mini-jeu
- le 1er perso considéré comme sélectionné

&nbsp;

- P0 : changer la typo des boutons des mini-jeux -\> Macondo
  - Utiliser des symboles à la place ?
- P0 : typo tuto -\> Numans
- P0 : réduire la taille du texte tuto
- P1 : changer couleur de la bande

&nbsp;

- P0 : sélection perso + mini jeu à la souris
- P0 : indicateur visuel sélection perso -\> animation de fatigue ?

&nbsp;

- P1 : intégration animation monstre mort (plutôt dans l'overworld ?)
- test : pendant la transition vers l'overworld
- P1 : renforcer l'indicateur visuel quand un personnage a déjà été sélectionné -\> via la transparence ? la couleur ?

&nbsp;

- P2 : afficher les pv de tous les joueurs, celui (pré)sélectionné serait mis en avant (les autres sont grisés ?)

&nbsp;

- P0 : design environnement de combat
- P2 : ajouter la réintégration des monstres dans l'île quand ils sont vaincus
- P1 : définir le workflow quand on vainc un monstre

# Argumentatif

## Tuto

- P0 : la vidéo ne se lance plus
- P0 : intégration vidéo tuto

## Dans le mini jeu

- P0 : mettre les cartes neutres à part, pour indiquer que c'est normal qu'on peut en sélectionner autant qu'on veut

&nbsp;

- P1 : si on spam le bouton de validation, ça fait varier les mots (un effet à implémenter ?)
- P1 : revoir le choix des couleurs du hover ?
- P1 : parfois la pré sélection ne fonctionne pas =\> la 1re à gauche, problème réglé lorsqu'on clique sur l'écran
- P1 : donner un effet lors d'un clic de souris

&nbsp;

- P2 : disparition de la plateforme en fondu

# Poétique

## Tuto

- P0 : intégration vidéo tuto
- P0 : réintégrer les touches sur la vidéo
- P1 : touches à retravailler pour s'adapter à la DA

## Jeu

- P0 : BUG : parfois impossible d'accéder aux colonnes situées aux extrémités

=\> hypothèse : le bug arrive si on essaie de bouger avant que les voies arrivent mais je ne sais absolument pas pk

- P1 : agrandir les colonnes -\> collision entre le cube et le joueur
- P1 : faire varier l'indicateur sonore en fonction de qui prend le dégât
- P1 : idem pour l'indicateur visuel ?
- P1 : l'apparition des cubes et des sphères à partir du monstre et non derrière
- P1 : centrer la plateforme par rapport à la caméra ?

&nbsp;

- P0 : animation joueur prise de dégâts
- P0 : animation monstre prise de dégâts
- P2 : animation slide sur le côté

&nbsp;

- P0 : travailler le design visuel

# Narratif

- P0 : capture video
- P2 : proposer des touches piégées ?

choix des couleurs (rouge / vert) pas forcément intuitif ?

# Lyrique

- P0, Bug : euh j'ai cassé le jeu ???

# Stèles

# Overworld

(reprise générale des remarques de Casey durant la 0.2.1)

test : appliquer un flou sur le fond au niveau du post processing

réduire la taille des touches WASD

anti-aliasing présent

possibilité de voir à travers les rochers quand notre cam est à l'intérieur

collider rochers & cie

---

# Animation

rectifier le perso au niveau du cou arrière pour le déplacement et idle

# Level art

lumière

volumétrie et particule, pour ajouter un peu de chaos

plus de volume pour la skybox ?

# UI

commencer à réfléchir sur le design visuel

idem pour les placeholer des mini-jeux =\> le contexte

test vfx : fireball -\> poetique

# Reprise des commentaires de Thomas sur la 0.2.2

## Control

Navigation clavier à discuter, Gamepad vs M&K qui est votre target audience ?

WASD pour ce type d'écran ne me semble pas inuitif, avec quel controler avez vous jouer vos derniers RPG ?

Problème de Fit law (Mouvement souris pour selectionner les options

## Camera

Quel intention derrière garder la caméra générale de tranche ?

en combat on a changé la cam pour qu'elle soit derrière les personnages. On comprend plus ce qu'il se passe mais on va un peu moins l'ennemi

## Game design

Le système de combat : Comment justifier l'existence de tous les mini-jeu

Soyez prudent quantité VS Qualité.

# Sauvegarde

- P1 : mettre le texte placeholder + saisie input sur le même alignement vertical
- P1 : prendre en compte le système de stat
- monstres ?

&nbsp;

- P2 : prendre en compte le système d'inventaire
- P2 : proposer de retourner au menu d'accueil après ça ?

# Pause

- P1 : Mettre le restart scene dans une fenêtre à part ? =\> un menu debug
