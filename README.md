# Site hors-ligne — Textures & Fonds de Pascal Delfosse

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « Texture_Rare_4000X400_Et_Mini_D »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Texture_Rare_4000X400_Et_Mini_D/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · code : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | sous-dossiers (non versionnés) : 16 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Site web statique (HTML/CSS/JS pur, sans framework) navigable **hors-ligne** depuis le systeme de fichiers (`file://`). Genere automatiquement a partir des dossiers de medias.

## Ouverture locale

Double-cliquez sur **`index.html`** a la racine. Aucune installation, aucun serveur requis.

## Structure

```
index.html                     <- accueil racine
image/<collection>/index.html  <- une galerie par collection
image/<collection>/page-N.html <- pagination (>50 images)
image/<collection>/_thumbs/    <- vignettes generees (legeres)
musique/index.html             <- lecteurs audio + fenetre « Musique »
```
## Fonctionnalites

- **Trois menus centres** (triple verrouillage CSS + style inline + JS one-shot) : menu principal (site Pascal Delfosse), menu social, barre d'outils.

- **Barre d'outils** : bouton Musique (fenetre separee, audio persistant), cycle de 5 polices (memorise), Accueil, bascule clair/sombre (memorisee).

- **Visionneuse plein ecran** (lightbox) : clic sur une vignette, fleches pour naviguer, Echap pour fermer.

- **Vignettes** generees (max 400px) pour un affichage rapide ; l'image pleine resolution s'ouvre uniquement dans la visionneuse.

- **Persistance** via `localStorage` (theme + police), protegee par try/catch pour `file://`.

- **Variation visuelle** : chaque page a une forme de tuile, un degrade d'en-tete et un motif de fond differents (theme grunge : kaki, gris, brun, noir).

## Ressources externes (echec silencieux)

Le `<head>` charge des feuilles de style distantes (style.css, basedusite.css), favicon et canonical depuis `filedn.eu`, toutes avec `onerror="this.remove()"` : hors-ligne elles disparaissent **sans casser** la page — tout le CSS/JS necessaire est **inline**.

Deux scripts distants sont **exclus** apres audit pre-flight (§4) :

- `menu.js` : executait `header.innerHTML = menu + header.innerHTML` (ecrasait la barre d'outils).

- `script.js` : installait un `MutationObserver` non borne appelant `enhanceAll()` qui reecrit `innerHTML` — donc se redeclenche en boucle et gele le rendu (interdit par §10).

## Menu principal — table de mapping (verifiee au pre-flight)

| Label | URL | HTTP | Source |
|-------|-----|------|--------|
| Accueil | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index.html | 200 | racine |
| Menu Rapide | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index.html | 200 | fallback racine |
| Aleatoire | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/sitealeatoire/index.html | 200 | match index_links.js |
| Mes Bannieres | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Bannieres_De_Pascal/index.html | 200 | match index_links.js |
| Musique Pascal | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/La_Musique_Libre/index.html | 200 | match index_links.js |
| Menu Sociaux | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/menusociaux/index.html | 200 | match index_links.js |
| Mon Arts | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Toiles_De_Pascal/index.html | 200 | match index_links.js |
| Video en ligne | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Video_En_Ligne/index.html | 200 | match index_links.js |
| Clips Video | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/clipenligne/index.html | 200 | match index_links.js |
| Folie De Pascal | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Index_De_Folie_De_Pascal/index.html | 200 | match index_links.js |
| Illution Optique | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/300_illusions_Optiques/index.html | 200 | match index_links.js |

_Source canonique : `index_links.js`. Verifie le 2026-06-01. `Menu Rapide` n'a pas d'equivalent reel -> fallback documente vers la racine._

## Recapitulatif chiffre

- Collections : **17**
- Medias indexes : **724** (717 images, 7 audio)
- Pages HTML produites : **22**
- Vignettes generees : **717**

### Detail par collection

| Collection | Type | Medias | Pages |
|------------|------|--------|-------|
| 20 Dark Seamless Vector | image | 10 | 1 |
| 33 Water Color | image | 31 | 1 |
| 34 Foil metal | image | 34 | 1 |
| 34 Fonds Etoiles | image | 34 | 1 |
| 36 Swirl | image | 36 | 1 |
| 39 Fonds Bleus | image | 39 | 1 |
| 40 Luxury | image | 40 | 1 |
| 40 Stone Wall | image | 40 | 1 |
| 43 Hallowen | image | 43 | 1 |
| 50 Gold | image | 50 | 1 |
| 50 Paper Set | image | 89 | 2 |
| 50 Rose Gold | image | 50 | 1 |
| 50 Sanet Stone | image | 50 | 1 |
| 55 Black Textures | image | 55 | 2 |
| 56 Fonds Bois | image | 56 | 2 |
| 60 Vintage Paper | image | 60 | 2 |
| musique | audio | 7 | 1 |
