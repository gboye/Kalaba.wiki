Dans les fichiers Exemples.tex, les phrases sont écrites à partir du vocabulaire défini dans les fichiers [[Declarations.tex]] sous forme de commandes LaTeX. Elles sont préparées pour être mise en page avec le module gb4e (\ex et \gloses) avec une ligne d'écriture, une ligne de transcription phonétique, une ligne de glose et une ligne pour la traduction de la phrase en français. Dans l'exemple ci-dessous, les mots sont collés les uns contre les autres sans espaces pour l'écriture et la phonétique, la ligne de glose est neutralisée (% en début de ligne).
> \ex  
> \gloses  
> \etreVtPstTroisSgC{}\chefCSgAbs{}\DEFSgC{}\DE{}\villageCSgAbs{}\petitCSgAbs{}\INDSgC{}\DE{}\foretASgAbs{}\INDSgA{}\KalebASgErg{}\DEFSgA{}\\  
> \DEFSgAP{}\KalebASgErgP{}\INDSgAP{}\foretASgAbsP{}\DEP{}\INDSgCP{}\petitCSgAbsP{}\villageCSgAbsP{}\DEP{}\DEFSgCP{}\chefCSgAbsP{}\etreVtPstTroisSgCP{}\\  
> %\etreVtPstTroisSgCG{}\chefCSgAbsG{}\DEFSgCG{}\DEG{}\villageCSgAbsG{}\petitCSgAbsG{}\INDSgCG{}\DEG{}\foretASgAbsG{}\INDSgAG{}\KalebASgErgG{}\DEFSgAG{}\\  
> Kaleb était le chef d'un petit village de forêt.  

Pour les langues où le module expex est utilisé, ces fichiers doivent être transformés par le script [[Exemples-Expex]] pour transformer les exemples prévus pour gb4e au format attendu par expex.