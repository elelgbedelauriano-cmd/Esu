# ÉSÚ — site immersif (HTML + GSAP + Lenis)

Contenu : `index.html` (tout le code) et `img/` (10 photos en WebP, 690 Ko).

**Version 3** (retours sur la v2) : trait/pastilles de gauche supprimés ; hero = « Ça pousse » seulement (les phrases qui suivaient sont retirées) avec, en fond, la photo du salon (`img/salon-esu.webp`, remplaçable) à la place du grand « ÉSÚ » ; textes qui s'enchaînent sans jamais se chevaucher ; 4 feuilles max (2 sur mobile), seulement dans 3 zones ; gamme et galerie horizontale épinglées aussi sur mobile (une scène centrée à l'écran, fond qui change de couleur) ; footer en verre dépoli.

## Lancer sur ton PC (Omarchy)
```bash
mkdir -p ~/Projects/esu-immersif && bsdtar -xf ~/Téléchargements/esu-site-anime.zip -C ~/Projects/esu-immersif
```
Crée le dossier et y extrait l'archive (`bsdtar` lit les zip sous Omarchy).

```bash
cd ~/Projects/esu-immersif && python3 -m http.server 8080
```
Sert le dossier sur http://localhost:8080 : les polices et les scripts se chargent comme en vrai, ce que `file://` ne garantit pas.

```bash
xdg-open http://localhost:8080
```
Ouvre le site dans ton navigateur (dans un 2e terminal).

## À vérifier au premier lancement (je n'ai pas pu le faire)
```bash
for u in https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js https://cdn.jsdelivr.net/npm/lenis@1.1.20/dist/lenis.min.js; do curl -sI "$u" | head -1; done
```
Contrôle que les 3 versions épinglées existent (attendu : `HTTP/2 200` ×3). Sinon, change le numéro de version dans les 3 balises `<script>` en bas de `index.html`.

## À renseigner (rien n'est inventé)
- WhatsApp : renseigné (`CONFIG.whatsapp`, fin de `index.html`, +229 96 73 32 41). Pour changer de numéro, modifie cette valeur (chiffres seuls). Vide = boutons désactivés.
- Logo officiel : le « ÉSÚ » affiché est un mot-symbole provisoire en texte.
- Prix, contenances, textes (marqués « texte provisoire »), mentions légales. Footer : seuls le téléphone, l'adresse (Porto-Novo) et le TikTok sont affichés pour l'instant ; l'adresse complète reste à préciser.
- Mentions reprises des étiquettes (« Favorise la pousse », « Accélère la pousse », « 100% naturel », ingrédients) et « 500mg » : à valider par la marque.
- Ajouter `canonical` et `og:image` après mise en ligne (commentaire dans `<head>`).

## Droits des images : à confirmer avant publication
- Photos 2 et 3 de l'ancien lot : filigrane « DRM Beauty » ; seul le baume est utilisé, recadré pour retirer le logo. L'huile en main n'est pas utilisée.
- Les 7 nouvelles photos (douche, huile de dos, salon ×2, pipette ×2, mèche tirée) : auteur et licence inconnus. Certaines ressemblent à des images de banque ou générées. À confirmer.

## Fond du hero
Je n'ai pas pu télécharger de photo de banque d'images (réseau bloqué ici), donc le fond utilise ta photo de salon. Pour en mettre une autre : remplace `img/salon-esu.webp` (la galerie l'utilise aussi) ou change `src` de `#heroBg` dans `index.html`. Vérifie la licence de toute image avant publication.

## Limites
- Non testé avec les vraies GSAP et Lenis (réseau bloqué ici) : timings, pins et transitions sont à valider chez toi.
- Testé : absence d'erreur JS avec des faux scripts, tenue de chaque produit de la gamme dans l'écran (390×844, 375×667, 1440×900), rendu statique desktop et mobile, mise en page des sections épinglées (desktop et mobile), pas de débordement horizontal.
- Si une animation te paraît trop lente ou trop rapide : les durées sont dans les `tl.to(...)` de `buildScroll()`, et la hauteur du scroll de chaque section est dans le CSS (`html.anim .hero`, `.story`, `.gam`, `.ges`, `.gal__wrap` via JS).
- Pas de détourage des produits (aucun fichier source propre) : les éléments « flottants » du brief ne sont pas faits.
- Polices Google Fonts (Instrument Serif, Hanken Grotesk) : non vérifiées ici.
