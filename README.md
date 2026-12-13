# tools

Page d'accueil d'outils de NYXOVER, façon menu de carte mémoire de console : intro animée, grille d'icônes, détail de chaque outil.

Adresse : https://tools.nyxover.ovh (et https://nyxover.github.io/tools/ par défaut).

## Navigation

- Souris : survol pour sélectionner, clic pour ouvrir.
- Flèches ou Z Q S D : se déplacer.
- Entrée ou Espace : ouvrir. Échap ou Retour arrière : fermer.
- Une touche ou un clic pendant l'intro la passe.

## Publier sur GitHub Pages

1. Créer un dépôt public nommé `tools` sur le compte `nyxover`. Le dépôt doit être public pour Pages sur un compte gratuit.
2. Pousser ce contenu sur la branche `main`.
3. Dans Settings > Pages : Source « Deploy from a branch », branche `main`, dossier `/ (root)`.
4. Dans Custom domain : `tools.nyxover.ovh`. Le fichier `CNAME` contient déjà ce nom. Une fois le DNS vérifié, activer « Enforce HTTPS ».

## DNS (registrar de nyxover.ovh)

Ajouter un enregistrement :

- Type : CNAME
- Nom : `tools`
- Valeur : `nyxover.github.io`

La propagation peut prendre quelques heures.

## Fichiers

- `index.html` : toute la page (HTML, CSS, JS). Les polices viennent de Google Fonts.
- `CNAME` : domaine personnalisé pour GitHub Pages.
- `.nojekyll` : désactive Jekyll sur GitHub Pages.

## Modifier les outils

Le tableau `ITEMS` au début du script contient les outils affichés. Les `url` relatives (ex. `./lafay/`) doivent exister dans le même dépôt ou sur le même domaine. Remplacer aussi `TON_EMAIL@exemple.fr` par une vraie adresse avant publication.

## Lancer en local

```bash
python3 -m http.server 8000
```

Puis ouvrir http://localhost:8000.
