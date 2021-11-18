## Couplage AC ou DC ?
Le couplage DC de l'oscilloscope vous restitue l'entièreté du signal, tandis que le couplage AC ne vous montre que la partie alternative ; la partie continue est filtrée.

***

## Comment mesurer le déphasage entre deux signaux ?
Vous pouvez créer un canal mathématique (Tools > Math Channels) et ajouter la fonction suivante :

```acos(integral(A*B)/(sqrt(integral(A*A))*sqrt(integral(B*B))))/Pi*180```

[Source : Forum Picotech](https://www.picotech.com/support/topic10569.html)

***

## Que se passe-t-il si on branche un condensateur polarisé à l'envers ?