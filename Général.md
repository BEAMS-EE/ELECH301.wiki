## Couplage AC ou DC ?
Le couplage DC de l'oscilloscope vous restitue l'entièreté du signal, tandis que le couplage AC ne vous montre que la partie alternative ; la partie continue est filtrée.

***

## Comment mesurer le déphasage entre deux signaux ?
Vous pouvez créer un canal mathématique (Tools > Math Channels) et ajouter la fonction suivante :

```acos(integral(A*B)/(sqrt(integral(A*A))*sqrt(integral(B*B))))/Pi*180```

[Source : Forum Picotech](https://www.picotech.com/support/topic10569.html)

***

## Que se passe-t-il si on branche un condensateur polarisé à l'envers ?
Un condensateur « polarisé » est avant tout un condensateur électrolytique. Il se différencie des autres par sa fabrication permettant d'atteindre des valeurs de capacité très élevées dans un volume restreint. Cependant, cet avantage s'obtient au prix d'une polarisation des deux électrodes.

Si on applique une tension négative aux bornes d'un condensateur électrolytique polarisé, on risque de dégrader le diélectrique séparant les deux électrodes, pouvant aller jusqu'à créer un court-circuit, *claquant* le condensateur.
Un condensateur qui a claqué sera traversé par un courant bien plus important que prévu, verra sa température augmenter drastiquement et pourrait dégager des gaz provoquant son *explosion*.
Afin de contrôler cette explosion, le sommet du corps du condensateur est généralement rainuré pour forcer la rupture à cet endroit.

***

## Comment correctement régler le Picoscope pour que le signal ne bouge pas dans tous les sens.
Le premier réflexe serait de mettre l'acquisition en pause. Ce n'est pas un bon réflexe puisqu'on ne voit plus les éventuelles changements dans le signal.

La bonne méthode est de régler le mode de déclenchement pour synchroniser l'affichage.
Tout se passe dans la barre d'outil en bas de la fenêtre :

![trigger_full.png](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH301/trigger_full.png)

Par défaut, aucune (*None*) synchronisation n'est configurée. Le Picoscope récupère ses échantillons et les envoie sans se poser de question.
La plupart du temps, le configurer sur `Auto` devrait faire l'affaire.

Dans l'exemple suivant, le seuil de déclenchement a été réglé de sorte que le Picoscope synchronise l'affiche pour avoir le canal `A` ![canal A](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH301/trigger_config_canal.png) avec un `flanc montant` ![flanc montant](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH301/trigger_config_montant.png) qui passe par `100 mV` ![100 mV](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH301/trigger_config_seuil.png), tout en ayant `50 %` ![proportion pre-trigger](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH301/trigger_config_proportion.png) du signal se trouve *avant* le seuil de déclenchement.

![Barre d'outils configurée](https://raw.githubusercontent.com/wiki/BEAMS-EE/ELECH301/trigger_config.png)

***

## Le résultat de mon canal math semble être à l'envers

Il est possible qu'il faille forcer la main au Picoscope, par exemple en entrant ce genre de formule dans la configuration du canal : `5+(-A)/100`.
Remarquez le `+(-A)` au lieu de simplement `-A`.

***

## Je n'arrive pas à régler l'offset du générateur à la valeur que je veux.
1. Il faut utiliser une `,` (virgule) comme séparateur entier/décimales.
2. La somme de l'amplitude et de l'offset ne peut pas dépasser 2 V. Commencez donc par diminuer l'amplitude avant d'augmenter l'offset.

***

## Je n'arrive pas à régler le seuil de déclenchement du Picoscope à la valeur que je veux.
Le seuil de déclenchement ne peut pas être fixé à une valeur en-dehors de l'intervalle de tensions de l'échelle du canal désiré.
Par défaut, cette échelle est réglée sur 50 mV, veillez donc bien à l'augmenter si vous souhaitez régler un seuil plus élevé.

***

## Mon signal est bruité / J'ai des « pics » dans mon signal
1. Si le signal est à faible amplitude (<50mV), le Picoscope a du mal à le générer/lire précisément.
2. L'alimentation de +5V provenant de l'USB est bruitée. Vous pouvez ajouter un condensateur (10 µF par exemple) entre le 5V et la masse.