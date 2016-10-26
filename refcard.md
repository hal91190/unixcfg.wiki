# Carte de référence Vim

## Command Mode
### Commandes
* p : place le texte du buffer après le curseur
* r : remplace le caractère sous le curseur
* u : annule la dernière commande
* CTRL-R : refaire
* U : annule les modifications de la ligne
* x : efface le caractère sous le curseur

### Mouvements
Taper un nombre _n_ avant un mouvement le répète _n_ fois.

* e : fin du mot
* h, j, k, l : un caractère (gauche, bas, haut, droite)
* w : avant le début du mot suivant
* 0, $ : début, fin de ligne

### Opérateurs
* c : changement
* d : suppression (dd : ligne complète)

### Bascules vers le mode _Insert_
* i : avant le curseur
* A : en fin de ligne

### Bascules vers le mode _Command Line_
* :

## Command Line Mode
### Commandes
* w : écrit le fichier sur disque
* q : quitte Vim