### Qu'est-ce qu'une diode polarisée positivement ?
Une diode est **polarisée** lorsqu'on lui applique une différence de potentiel.
Si cette ddp est positive, la diode est polarisée positivement et *vice versa* si elle est négative.

***

### Comment développer son intuition sur l'état d'une diode ?
Afin de gagner du temps dans l'analyse d'un circuit composé de diode, on peut essayer de poser les hypothèses les plus probables en premier.
Pour rappel, une fois la bonne combinaison d'hypothèses trouvée, il n'est pas nécessaire de démontrer que toutes les autres sont incorrectes.

Nous vous présentons ici quelques indicateurs pouvant vous aider.

#### Deux diodes en séries
Si deux diodes *idéales* sont en série et dans le même sens, elles sont probablement dans le même état.

Si deux diodes *idéales* sont en série et dans des sens opposés, elles sont probablement dans des états opposés.

#### Diodes en parallèle
Des diodes en parallèle et dans le même sens auront le même comportement, puisqu'on leur applique la même différence de potentiel.

Si elles sont dans des sens opposés, elles auront probablement des comportements opposés.

#### Diode polarisée positivement
Une diode *idéale* polarisée positivement est probablement passante.
Ce sera sans doute le cas lorsqu'une source de tension positive est connectée à son anode.

#### Diode polarisée négativement
Une diode *idéale* polarisée négativement est probablement bloquante.
Ce sera sans doute le cas lorsqu'une source de tension négative est connectée à son anode.

***

## Redresseur double alternance
Le comportement du pont redresseur est différent en fonction du signe de Vin.

Lorsque Vin > 0, les diodes en bleu sont passantes et la charge est parcourue par un courant positif, entraînant une tension positive en sortie.

Lorsque Vin < 0, les diodes en vert sont passantes et la charge est à nouveau parcourue par un courant **positif**, entraînant à nouveau un tension positive en sortie, malgré la tension négative en entrée.


![Redresseur-double-alternance](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH301/Diodes_double_alternance.png)

On peut se poser la question de quelle diode est passante lorsque Vin > 0.
Le courant sortant de la charge voit en effet deux anodes dans lesquelles il pourrait circuler.
Cependant, la diode en bas à gauche est déjà polarisée négativement : sa cathode est à la tension de Vin tandis que son anode est à Vin - Vout (chute de potentiel dans la charge), c'est-à-dire VD < 0. Elle est donc bloquante et le courant s'engage dans la diode en bas à droite qui n'est pas encore polarisée.

On peut suivre le même raisonnement lorsque Vin < 0, mais les rôles des diodes sont inversés.