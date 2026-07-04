# Conso Paris

Carte de la performance énergétique des immeubles parisiens, immeuble par immeuble.
Données réelles : DPE de l'ADEME (open data), bâtiments OpenStreetMap.

## Contenu

- `index.html` : page d'accueil
- `carte.html` : la carte interactive

Site 100 % statique : pas de serveur, pas de clé API, pas de base de données.

## Déployer sur GitHub Pages

1. Créer un nouveau repo sur GitHub (ex : `conso-paris`)
2. Pousser les deux fichiers HTML à la racine :
   ```
   git init
   git add index.html carte.html README.md
   git commit -m "Conso Paris v1"
   git branch -M main
   git remote add origin https://github.com/TON_COMPTE/conso-paris.git
   git push -u origin main
   ```
3. Sur GitHub : Settings > Pages > Source : branche `main`, dossier `/ (root)` > Save
4. Le site est en ligne sous 2 minutes sur `https://TON_COMPTE.github.io/conso-paris/`

## Tester en local

Double-cliquer sur `index.html` suffit (tout passe en HTTPS vers des API publiques).
Attention : l'aperçu intégré de Claude bloque les appels réseau externes, il faut
tester dans un vrai navigateur ou sur GitHub Pages.

## Sources et limites

- DPE : jeu de données ADEME `dpe03existant` (licence ouverte), diagnostics déposés
  depuis juillet 2021. Un DPE = un logement, pas un immeuble entier.
- Bâtiments : OpenStreetMap via 4 serveurs Overpass publics (bascule automatique).
- Adresses : Nominatim (usage léger, conforme à leur politique).
- Limites d'usage anonymes ADEME : 600 requêtes / minute, largement suffisant.
