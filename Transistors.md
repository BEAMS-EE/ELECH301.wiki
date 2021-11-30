## Excursion en sortie ?
L'excursion maximale en sortie est la tension crête-à-crête maximale qu'il possible d'obtenir en sortie du montage sans déformation du signal.
Étant donné que nous travaillons généralement avec des sinusoïdes symétriques, l'excursion sera centrée sur le point de fonctionnement.
Elle sera ensuite limitée par le point le plus proche entre la tension d'alimentation (à droite) et la zone ohmique (à gauche).

![MOS-excursion](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH301/MOS-excursion.png)

***

## Comment Vin se transforme en Vout ?
Les deux caractéristiques (de transfert et de sortie) interagissent en partageant le même axe des ordonnées ID.
Pour le montage à source commune étudié, `Vin = VGS` et `Vout = VDS`.

![MOS-vin-vout](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH301/MOS-vin-vout.gif)

***

## Caractéristique de transfert et transconductance
Théoriquement, la relation ID(VGS) est quadratique. La transconductance étant la dérivée première de cette relation, gm(VGS) devrait être une droite.

Celle relation n'étant qu'idéale, on n'a pas exactement une droite dans les différentes fiches techniques que l'ont peut rencontrer.

***

## Qu'est-ce qu'un montage à source commune ?
On parle de montage à x commun.e quand cette patte n'est ni l'entrée, ni la sortie.

Pour un montage à source commune, la grille est l'entrée et le drain la sortie, laissant la source « commune » aux deux.

Les deux autres combinaisons existent aussi : drain commun (entrée sur la grille et sortie sur la source) et grille commune (entrée sur la source et sortie sur le drain).

***

## Je comprends rien au montage à source commune
[Cette vidéo](https://www.youtube.com/watch?v=a-GxR1m-gj8) pourrait vous aider en faisant une analyse complète du montage à source commune classique, depuis la polarisation jusqu'au petit signal.

***

## À quoi servent Cin et Cout dans le montage à source commune « complet » ?
* Cin a deux rôles :
  1. Le condensateur bloquant le continu et le courant ne pouvant entrer dans la grille du transistor, Cin assure que le courant continu circulant dans le diviseur résistif ne circule *que* dans ce dernier.
  2. Il forme un filtre passe-haut avec les résistances du diviseur résistif. Il bloque ainsi l'éventuelle composante *continue* dans le signal d'entrée afin qu'elle ne vienne pas perturber la polarisation de la grille savamment dimensionnée.

* Cout agit à nouveau comme un filtre passe-haut (avec RD et l'éventuelle charge résistive) afin de supprimer la composante continue de Vds, permettant ainsi d'avoir un signal de sortie à moyenne nulle. C'est par exemple souhaité dans les applications audio ; une composante continue dans le signal polariserait les haut-parleurs, pouvant les endommager.
