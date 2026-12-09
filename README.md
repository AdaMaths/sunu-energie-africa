# SUNU ÉNERGIE AFRICA — démarrage

Prototype de site vitrine public pour présenter le projet. Il ne s'agit pas encore de l'application métier connectée à une base de données ni d'une IA opérationnelle.

## Contenu
- `index.html` : page d'accueil publique
- `assets/styles.css` : design responsive
- `assets/app.js` : interactions minimales
- `robots.txt` et `sitemap.xml` : base SEO
- `database/schema.sql` : première proposition de schéma PostgreSQL

## Tester localement
Ouvrir `index.html` dans un navigateur, ou lancer un serveur statique depuis ce dossier :

```bash
python -m http.server 8000
```

Puis visiter `http://localhost:8000`.

## Avant publication
1. Acheter et configurer un nom de domaine disponible.
2. Remplacer `https://example.com/` dans `index.html`, `robots.txt` et `sitemap.xml`.
3. Remplacer l'adresse `contact@example.com` par une adresse professionnelle réellement créée.
4. Déployer le dossier sur un hébergeur statique (par exemple Vercel).
5. Ajouter le domaine dans Google Search Console et soumettre le sitemap.
6. Vérifier les pages, liens, mentions légales et politique de confidentialité.

## État des fonctionnalités
Le site vitrine décrit la vision et les modules prévus. Les chiffres de la maquette sont explicitement fictifs. Aucun équipement réel n'est connecté et aucune fonction de diagnostic ou d'IA n'est activée dans ce prototype.

## Prochain chantier
Construire l'application privée : authentification, organisations, sites, équipements, mesures, interventions et moteur de diagnostic. Les clés API et secrets ne doivent jamais être placés dans le JavaScript du navigateur.
