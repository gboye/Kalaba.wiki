Ce fichier décrit les propriétés morphosyntaxiques et quelques autres paramètres divers. Les différentes parties donnent des informations :
* VER donne le format de la liste des formes verbales dans Stems.yaml
* Attributs définit les propriétés flexionnelles de chaque catégorie
* Defauts permet de donner la valeur par défaut de chaque attribut quand il n'y a pas de contrôleur
* Cas spécifie pour les fonctions principales et les prépositions, les cas correspondants  
    * le signe + permet de cumuler la préposition avec le cas (sans +, on obtient juste un GN avec le cas en question)
```yaml
VER:
    FormesBase: [INF,PRS,PRS,PST,PST,PST,PST]
    FormesPers: ["","TroisSg","TroisPl","TroisSg","TroisPl","TroisSg","TroisPl"]
Attributs:
    NOM: [Genre,Nombre,Cas]
    VER: [Trans,Temps,Pers,Genre]
    ADJ: [Genre,Nombre,Cas]
    DET: [Genre,Nombre,Cas]
Defauts:
    Cas: Abs
    Genre: A
    Nombre: Sg
    NbPers: Sg
Cas: 
    SUJ: Erg
    OBJ: Abs
    IND: Dat
    PREP: +Obl
    POUR: +Dat
    AVEC: +Dat
    À: +Abs
    DE: +Abs
```