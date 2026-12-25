# État de MKRelister

L'extension lit `etat.json` avant de supprimer une annonce. Aucun code, seulement deux valeurs :

- `"suspendu": true` : toutes les suppressions sont bloquées. Les annonces restent intactes.
- `"versionMin": "0.2.0"` : les versions plus anciennes sont bloquées.

Délai : environ 10 minutes, plus la mise en ligne.

Après chaque modification, ouvrir https://chuckgith.github.io/mkrelister-status/etat.json et vérifier le contenu.
Une erreur d'écriture est ignorée en silence, et l'extension continue comme si de rien n'était :

- `true` et `false` sans guillemets ; aucune virgule en trop ;
- noms exacts : `suspendu`, `versionMin` ;
- version en chiffres et points seulement (`"0.3.0"`, pas `"v0.3"`).

La version de travail (mode développeur) n'est jamais bloquée : vérifier l'arrêt avec la version publique.
