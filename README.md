# Histoires au fil de l’eau — Fraîcheur et mémoire du 5e

Carte interactive du 5e arrondissement de Paris : fontaines à boire, lieux frais, espaces verts, plaques commémoratives, rues et bâti protégé. Un outil permet de tracer un parcours (distance à vol d’oiseau, marche estimée, fontaines et plaques à moins de 100 m) et d’exporter le tracé en GeoJSON.

## Contenu du dossier
- `index.html` : la page (aucune dépendance, hors police Google Fonts facultative).
- `data5.json` : les données utilisées par la page (doit rester à côté de `index.html`).
- `README.md` : ce fichier.

## Publier le site (gratuit)
**Netlify (le plus simple)** : sur app.netlify.com, « Add new site » → « Deploy manually », puis glissez-déposez le dossier. Le site reçoit une adresse en `.netlify.app`.

**GitHub Pages** : créez un dépôt public, déposez les deux fichiers, puis Settings → Pages → « Deploy from a branch » → `main` / racine.

**Cloudflare Pages** : « Create a project » → « Direct upload », déposez le dossier.

Pour tester sur votre ordinateur, ouvrir `index.html` directement ne suffit pas (le navigateur bloque le chargement de `data5.json`). Lancez dans le dossier : `python3 -m http.server 8000`, puis ouvrez http://localhost:8000.

Un nom de domaine personnalisé se branche ensuite depuis les réglages de l’hébergeur. Un QR code vers l’adresse peut être placé sur une affiche ou un support de médiation.

## Sources et mentions à afficher
Données : Ville de Paris, Open Data (opendata.paris.fr) — fontaines à boire, plaques commémoratives, îlots de fraîcheur (équipements et espaces verts frais), arrondissements, filaire de voies, PLU bioclimatique (protections patrimoniales). Ces jeux sont en général publiés sous licence ODbL : vérifiez la licence sur la page de chaque jeu et conservez la mention de la source si vous republiez les données.

## Limites à connaître
- Les distances sont des lignes droites entre les arrêts ; la marche est estimée (×1,3, 4,5 km/h). Pas de calcul d’itinéraire sur les rues.
- Les fontaines décoratives (ex. fontaine Cuvier) ne sont pas dans les données.
- Les horaires des lieux frais ne sont pas inclus : à vérifier avant de s’y arrêter.
- Le bâti protégé (PLU) est une couche d’emprises sans noms de monuments.
- Les données sont un instantané (novembre 2026) : à rafraîchir depuis l’Open Data pour les mises à jour.
