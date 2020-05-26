Le fichier Phonology.yaml définit l'inventaire phonologique et des paramètres de correspondance : 
* consonnes : la liste des consonnes
* voyelles : la liste des voyelles
* translations : des correspondances
     * ipa : symboles utilisés dans Stems.yaml => les symboles API
     * grapho : codage kalaba => symboles graphiques de l'alphabet choisi
     * deaccent : ligatures en français => symboles déligaturés
     * monogrammes : symbole unique => symboles multiples
     * bigrammes : symboles multiples => symbole unique
```yaml
consonnes: ptkbdgmnNfsSvzZrljw
voyelles: iueoa
translations:
    ipa:
        in: SZNTD
        out: ʃʒŋθð
    grapho:
        in:  ptkbdgmnNfsSvzZrljwiueoa
        out: kptgLTNmnSfsRjqlraAiIuOe
    deaccent:
        in:  àâçéèêîùôÀÂÇÉÈÊÎÙÔ
        out: aaceeeiuoAACEEEIUO
    deligatures:
        œ: oe
    monogrammes:
    bigrammes:
```
Phonology.yaml permet aussi de définir des correspondances apophoniques, des mutations consonantiques, des mappages syllabiques.
```yaml
gabarits: []
derives:
    A: V
    D: C
nom_classe:
    A: Ø
    B: i
    C: a
    D: u
apophonies:
    Ø: i
    i: a
    a: u
    u: u
    e: o
    o: o
mutations:
    p: t
    t: p
    k: t
    b: d
    d: t
    g: d
    m: n
    n: n
    N: n
    f: s
    s: s
    S: s
    v: z
    z: z
    Z: z
    r: r
    l: r
    j: w
    w: w
syllabes: #ATTENTION no, No et NO sont interprété comme False
    syllabePhon: syllabeGraph 
    Na: Nga
    Ni: Ngi
    Nu: Ngu
    Ne: Nge
    No: Ngo
```