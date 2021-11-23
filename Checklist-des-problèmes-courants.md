## Protoboard
- [ ] Vérifier que les bonnes valeurs de composants sont utilisées
- [ ] Bien brancher toutes les masses des sondes au même nœud pour ne rien court-circuiter
- [ ] Se rappeler les travées latérales (le long des lignes de couleur) sont séparée en deux au centre.
- [ ] Vérifier qu'un fil ou patte de composant n'est pas connecté dans la mauvaise colonne.
- [ ] Vérifier qu'un même composant n'a pas plusieurs pattes dans la même colonne (qui sont donc court-circuitées).
- [ ] Vérifier que les composants actifs sont bien alimentés (transistor, ampli-op, portes logiques, etc.).

## Picoscope
- [ ] Vérifier que la case « Signal On » est cochée dans les options du générateur
- [ ] Vérifier les échelles des signaux
- [ ] Ne pas zoomer sur le signal, plutôt régler les échelles correctement
- [ ] Vérifier que le signal est en mode AC (c.a.) ou DC (c.c.) en fonction de ce qui est désiré. [Voir cette autre entrée du Wiki pour comprendre la différence](https://github.com/BEAMS-EE/ELECH301/wiki/G%C3%A9n%C3%A9ral#couplage-ac-ou-dc-)
- [ ] Correctement régler le trigger (« décl. ») pour éviter que le signal bouge sans arrêt. [Voir cette autre entrée du Wiki pour comprendre comment il fonctionne](https://github.com/BEAMS-EE/ELECH301/wiki/G%C3%A9n%C3%A9ral#comment-correctement-r%C3%A9gler-le-picoscope-pour-que-le-signal-ne-bouge-pas-dans-tous-les-sens)
- [ ] Si un canal math n'affiche pas ce qui est désiré, vérifier dans ses options que les limites de son échelles sont bien réglées. Dans le doute, décochez la case correspondante dans le dernier écran de configuration du canal math.