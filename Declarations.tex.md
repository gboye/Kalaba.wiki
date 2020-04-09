Dans les fichiers Declarations.tex, le vocabulaire est déclaré via des commandes LaTeX. Chaque élément est déclaré trois fois avec le même nom (lexemeClasseFlexionnelleTraitTraitTrait) suffixé différemment:

    écriture (sans suffixe)
    \newcommand{\revasserViPrsTroisSgA}{\strutgb{\graphoSkip}\grapho{NgiNkelI}}

    phonologie (suffixe P)
    \newcommand{\revasserViPrsTroisSgAP}{\textipa{mimparu}}

    glose (suffixe G) \newcommand{\revasserViPrsTroisSgAG}{\textGlose{rêvasser\cacherGloses{.VI.V1}\cacherGloses{xPRS}\cacherGloses{-VI.V1.A}}}

Ce sont ces commandes qui sont utilisés par Phrases2 pour assembler les phrases dans les fichiers [[Exemples.tex]]
