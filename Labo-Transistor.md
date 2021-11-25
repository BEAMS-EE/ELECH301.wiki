## Mon affichage en mode XY affiche un genre de parallélogramme bizarre, c'est normal ?

Si vous avez quelque chose qui ressemble davantage à une courbe d'hystérèse qu'à une courbe (ou droite) nette, c'est sans doute que vos signaux sont à un déphasage différent de 0 ou 180°.
Essayez d'augmenter la fréquence de votre signal d'entrée afin de vous éloigner un maximum de la fréquence de coupure du filtre passe-haut en entrée du montage.

***

## Comment choisir un bon point de fonctionnement ?

Un bon point de fonctionnement va généralement maximiser l'excursion en sortie du montage ([voir cette entrée à ce sujet](https://github.com/BEAMS-EE/ELECH301/wiki/Transistors#excursion-en-sortie-)).
On pourra dès lors choisir un point de fonctionnement dont `VDS` est au centre de la partie de la droite de charge se trouvant dans la zone de saturation de la caractéristique de **sortie**.
Connaissant ce point de fonctionnement, on peut en déduire

- `VGS` à l'aide de la caractéristique de sortie ayant une intersection avec la droite de charge, si cette caractéristique particulière est représenteé ;
- `ID` en se rapportant sur l'axe des ordonnées.

Une seule des deux informations suffit ensuite à poser le point de fonctionnement au repos équivalent sur la caractéristique de **transfert** du transistor, ce qui permet ensuite de dimensionner la polarisation du montage.

***

## Mon montage à source commune sature, pourquoi ? :disappointed: 

1. Si la tension `Vgs` à l'entrée du montage est plus basse que la tension de seuil du transistor, aucun courant `ID` ne circulera entre son drain et sa source. Dès lors, la tension de sortie `VDS` sera égale à la tension d'alimentation continue `E`.
Ceci explique la saturation positive.

2. Rappelons-nous que nous souhaitons rester dans la zone de saturation de la caractéristique de sortie du transistor.
Lorsque `Vgs` augmente, nous montons dans le faisceau de caractéristiques de sortie, remontant ainsi le long de la droite de charge et nous approchant dangereusement de la zone ohmique.
Si nos entrons dans la zone ohmique, l'amplification ne sera plus linéaire.
Toutes les caractéristiques de sortie pour un `VGS` plus élevé auront la même intersection sur la droite de charge, provoquant une saturation de la tension de sortie.
Ceci explique la saturation à une tension proche de zéro.

Ces explications sont détaillées [dans une vidéo YouTube](https://youtu.be/tXvG3Tp3CVg) réalisée pour l'occasion.
