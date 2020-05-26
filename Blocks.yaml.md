La flexion des différentes catégories est décrite avec une grammaire de blocs inspirée de PFM (Paradigm Function Morphology, Stump 2001).

Pour chaque catégorie, les blocs numérotés sont appliqués dans l'ordre. Pour chaque bloc, c'est la règle la plus spécifique en traits qui est appliquée si au moins une règle est applicable, sinon la forme courante traverse le bloc sans modification.

Par exemple, pour les adjectifs dans la description suivante, il y a trois blocs composés respectivement de 3, 8 et 3 règles.  
```yaml
ADJ:
    1: #gabarit du nombre
        Nombre=Sg : X+a
        CF=A1, Nombre=Du :  12A2a3a
        CF=A2, Nombre=Pl :  So1V12o3e
    2: #accord du genre:
        CF=A1, Genre=A :  pu+X+N
        CF=A1, Genre=B :  X+S
        CF=A1, Genre=C :  go+X+r
        CF=A1, Genre=D :  X+r
        CF=A2, Genre=A :  X+p
        CF=A2, Genre=B :  X+N
        CF=A2, Genre=C :  X+s
        CF=A2, Genre=D :  X+m
    3: #accord du cas:
        Cas=Erg :  X+i
        Cas=Dat :  X+o
        Cas=Obl :  X+a
```
Dans le bloc 1 la première règle définit la réalisation du nombre singulier par le suffixe a. La partie gauche donne la matrice de trait concernée par la règle et la partie droite donne l'opération phonologique qui s'applique à la représentation courante à l'entrée du bloc notée X. La deuxième règle correspond à l'application d'un gabarit pour la réalisation du Duel des adjectifs de la classe flexionnelle A2. Le gabarit est défini en utilisant 1, 2 et 3 pour référer aux trois consonnes du radical. Pour les voyelles lexicales, on note V la première voyelle du radical et A sa correspondante apophonique (i=>a=>u, e=>o).

Du fait du fonctionnement de PFM, il faut absolument qu'il existe une règle plus spécifique (ou pas de règle du tout) dans tous les cas de figure.