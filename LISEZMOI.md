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

Chaque application arrive ici après un test réussi et sa signature.

## Paquets publiés
| Application | Version | Fichier | SHA-256 | Droits |
|---|---|---|---|---|
| Pup Countdown | 1.0.0 | `puppyos/PupCountdown.puppy` | `623c3c413171926b2408e85050fc679933d8cb2594e2a5a942eec063d68504e0` | aucun réseau ; écrit seulement dans son dossier de données |
| Pup Pad | 1.0.0 | `puppyos/PupPad.puppy` | `20d148650aba14e82f9364377f25c04d7d96f373faebbe620a5a33137fe425a2` | aucun réseau ; écrit seulement dans son dossier de données ; son (libson) |

**Pup Countdown** : comptes à rebours d'événements avec tirelire (jour J, avancement, économies, « J'y étais ! », forfait,
argent perdu, palmarès). Sauvegarde automatique, export chiffré par mot de passe, import vérifié, compatible avec
l'appli du téléphone. Fenêtré ou plein écran. Signé avec la clé des paquets PuppyOS (éditeur « PuppyOS »).

**Pup Pad** : le launchpad de PupDown, 8 × 8 carrés à jouer avec un kit de départ (batterie, rythmes, basses,
accords, mélodies, effets), boucles calées au tempo, blanc par rangée, sons perso en WAV sur tout le pad.
Options « Couleurs » et « Mode fête » (désactivées par défaut). Fenêtré ou plein écran. Signé avec la clé des paquets PuppyOS.

Le catalogue signé (`catalogue.txt` + `catalogue.sig`) n'est pas encore publié : l'outil qui le fabrique n'existe pas encore.
