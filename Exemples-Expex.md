Ce script modifie les fichiers [[Exemples.tex]] générés par [[Phrases2]] au format du module LaTeX gb4e pour les préparer au format du module expex.

gb4e utilise des ''\\'' pour marquer les fins de lignes et juste l'ordre pour différencier les lignes entre elles : 
> \ex  
> \gloses  
> \etreVtPstTroisSgC{}\chefCSgAbs{}\DEFSgC{}\DE{}\villageCSgAbs{}\petitCSgAbs{}\INDSgC{}\DE{}\foretASgAbs{}\INDSgA{}\KalebASgErg{}\DEFSgA{}\\  
> \DEFSgAP{}\KalebASgErgP{}\INDSgAP{}\foretASgAbsP{}\DEP{}\INDSgCP{}\petitCSgAbsP{}\villageCSgAbsP{}\DEP{}\DEFSgCP{}\chefCSgAbsP{}\etreVtPstTroisSgCP{}\\  
> %\etreVtPstTroisSgCG{}\chefCSgAbsG{}\DEFSgCG{}\DEG{}\villageCSgAbsG{}\petitCSgAbsG{}\INDSgCG{}\DEG{}\foretASgAbsG{}\INDSgAG{}\KalebASgErgG{}\DEFSgAG{}\\  
> Kaleb était le chef d'un petit village de forêt.

expex utilise \ex, \xe pour encadrer les exemples, \begingl, \endgl pour délimiter une partie glosée et des marqueurs de lignes de gloses \gla, \glb, \glc, la traduction non-alignée étant notée par \glft.
> \ex  
> \begingl  
> \gla \etreVtPstTroisSgC{}\chefCSgAbs{}\DEFSgC{}\DE{}\villageCSgAbs{}\petitCSgAbs{}\INDSgC{}\DE{}\foretASgAbs{}\INDSgA{}\KalebASgErg{}\DEFSgA{} //  
> \glb \DEFSgAP{}\KalebASgErgP{}\INDSgAP{}\foretASgAbsP{}\DEP{}\INDSgCP{}\petitCSgAbsP{}\villageCSgAbsP{}\DEP{}\DEFSgCP{}\chefCSgAbsP{}\etreVtPstTroisSgCP{} //  
> % \glc \etreVtPstTroisSgCG{}\chefCSgAbsG{}\DEFSgCG{}\DEG{}\villageCSgAbsG{}\petitCSgAbsG{}\INDSgCG{}\DEG{}\foretASgAbsG{}\INDSgAG{}\KalebASgErgG{}\DEFSgAG{} //  
> \glft Kaleb était le chef d'un petit village de forêt. //  
> \endgl  
> \xe

Ce script transforme les exemples du premier format au second.  
- [[Exemples.tex]] => [[Exemples-expex.tex]]
- [[Exemples-Corr.tex]] => [[Exemples-Corr-expex.tex]]
Il ajoute également une transformation supplémentaire du fichier [[Exemples-Corr.tex]] pour ajouter une ligne de découpages dans les gloses qui présente la phonologie découpée en morphes dans un fichier 
- [[Exemples-Corr.tex]] => [[Exemples-Corr-Decoupe-expex.tex]].