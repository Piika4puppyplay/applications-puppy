# Applications PuppyOS

Dépôt officiel des applications `.puppy` signées de PuppyOS.

## Règles
- On n'y publie que des paquets **finis, testés et signés**.
- Ces applications ne sont pas livrées dans l'image ISO : on les installe depuis ce dépôt.
- L'installateur de PuppyOS **vérifie la signature** de chaque paquet avant de l'installer. Un paquet non signé ou modifié est refusé.
- Les applications tournent avec le moins de droits possible.

## Organisation
- `puppyos/` : les paquets `.puppy` pour PuppyOS. Plus tard, ce dossier contiendra aussi `catalogue.txt` (la liste des paquets) et `catalogue.sig` (sa signature).
- `android/` : les applications pour Android.

Pour l'instant, aucun paquet n'est publié : chaque application arrivera ici après un test réussi et sa signature.
