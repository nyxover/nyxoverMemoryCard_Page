# tools

Page de NYXOVER façon menu de carte mémoire de console : intro animée, grille d'icônes, détail de chaque dépôt. Elle affiche **tous les dépôts publics** du compte GitHub `nyxover`, lus via l'API GitHub à chaque visite (cache navigateur 30 minutes).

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

## Quels dépôts sont affichés

- Tous les dépôts publics de `nyxover`, forks et archivés compris (badge `FORK` / `ARCHIVÉ`).
- Les dépôts portant le topic `nyxoverlab` sont mis en avant en tête de grille avec un badge `OUTIL`, sans doublon.
- Tri ensuite par mise à jour récente (`pushed_at`), pagination API au-delà de 100 dépôts.
- Détail : description (ou texte par défaut), langage, topics, étoiles, lien démo/homepage si renseignée, plus lien GitHub.
- En cas de limite API GitHub, le dernier cache navigateur est réutilisé ; sans cache, un message d'erreur propre s'affiche.
- `STATIC_ITEMS` au début du script ajoute des entrées fixes à la fin (Contact). Remplacer `TON_EMAIL@exemple.fr` par une vraie adresse.

## Lancer en local

```bash
python3 -m http.server 8000
```

Puis ouvrir http://localhost:8000.
