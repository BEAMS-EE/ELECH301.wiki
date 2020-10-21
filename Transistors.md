### Excursion en sortie ?
L'excursion maximale en sortie est la tension crête-à-crête maximale qu'il possible d'obtenir en sortie du montage sans déformation du signal.
Étant donné que nous travaillons généralement avec des sinusoïdes symétriques, l'excursion sera centrée sur le point de fonctionnement.
Elle sera ensuite limitée par le point le plus proche entre la tension d'alimentation (à droite) et la zone ohmique (à gauche).

![MOS-excursion](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH301/MOS-excursion.png)

### Comment Vin se transforme en Vout ?
Les deux caractéristiques (de transfert et de sortie) interagissent en partageant le même axe des ordonnées ID.
Pour le montage à source commune étudié, `Vin = VGS` et `Vout = VDS`.

![MOS-vin-vout](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH301/MOS-vin-vout.gif)

### Caractéristique de transfert et transconductance
Théoriquement, la relation ID(VGS) est quadratique. La transconductance étant la dérivée première de cette relation, gm(VGS) devrait être une droite.

Celle relation n'étant qu'idéale, on n'a pas exactement une droite dans les différentes fiches techniques que l'ont peut rencontrer.