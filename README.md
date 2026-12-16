# Portfolio · Damien Habets

Site personnel de **Damien Habets**, Senior Data Engineer & Cloud Platform Engineer.

Le site présente le parcours, les missions, les compétences et les certifications, avec une page CV complète et imprimable.

## Structure du dépôt

- `index.md` — page d'accueil : profil, faits marquants, expérience, compétences, leadership, formation et contact.
- `cv.md` — CV complet, accessible sur `/cv/`.
- `404.md` — page d'erreur personnalisée.
- `_config.yml` — configuration Jekyll, métadonnées et coordonnées.
- `_layouts/default.html` — layout du site.
- `assets/css/custom.css` — styles personnalisés.
- `assets/favicon.svg`, `images/logo.svg` — favicon et monogramme.

## Développement local

Prérequis : Ruby et Bundler.

```bash
bundle install
bundle exec jekyll serve
```

Le site est alors disponible sur `http://localhost:4000/portfolio/`.

## Déploiement

Le site est publié avec **GitHub Pages** depuis la branche `master`.

La configuration utilise :

```yaml
url: "https://habetsdamien.github.io"
baseurl: "/portfolio"
```

Si le dépôt est renommé ou si un domaine personnalisé est ajouté, mettre à jour `url` et `baseurl` dans `_config.yml`.

## Mise à jour du contenu

Les informations de contact et les liens sont centralisés dans `_config.yml`. Le contenu éditorial se modifie dans `index.md` et `cv.md`.
