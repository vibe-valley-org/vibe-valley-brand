# 03. Logo

## Objectif

Un logo lisible à 32 px dans un favicon, à 200 px dans un screenshot, et à 2 mètres sur un stand. Il doit dire « ville », « tech » et « jeu » sans être générique.

## Trois directions

### Direction A, le wordmark vallée

Le mot **VIBE** est posé au-dessus de **VALLEY**. Le V de VIBE est tracé comme une vallée, avec un soleil rond en négatif. Typographie grotesque épaisse, légèrement irrégulière.

- Forces : très lisible, intemporel, facile à décliner en favicon.
- Faiblesses : moins instantanément « jeu ».
- Usage : logo principal.

### Direction B, le badge low-poly

Un carré arrondi sombre, trois montagnes low-poly, un soleil jaune, une petite skyline de bâtiments. Le wordmark est placé à côté ou en dessous.

- Forces : raconte la ville et le jeu en un coup d'œil, très bon avatar.
- Faiblesses : plus chargé en petit format.
- Usage : icône d'application, avatar social, sticker.

### Direction C, le monogramme VV

Deux V imbriqués forment une vallée et un toit de bâtiment.

- Forces : minimal, mémorable, parfait en favicon.
- Faiblesses : ne dit pas « slop » ni « jeu » sans le wordmark.
- Usage : variante compacte, watermark.

## Recommandation

- **Logo principal** : direction A, wordmark.
- **Icône** : direction B, badge.
- **Favicon** : direction C ou badge simplifié.

Le fichier `assets/logo/vibe-valley-concept.svg` contient une piste de travail pour la direction A et B. Ce n'est pas un fichier de production.

## Construction

- Grille de 8 px.
- Hauteur de capitale du wordmark : 100 unités.
- Interligne entre VIBE et VALLEY : 20 unités.
- Épaisseur de trait : 12 unités pour les contours, 0 pour les aplats.
- Le soleil est un cercle de diamètre égal à la hauteur du V.
- Les montagnes sont des triangles à 45° et 60°.
- Le badge a un rayon de coin égal à 18 % de sa largeur.

## Espace de protection

- Autour du logo, laisser un espace vide égal à la hauteur du V.
- Ne jamais coller un texte, un bord d'image ou un autre logo dans cet espace.

## Tailles minimales

| Support | Taille minimale |
|---|---|
| Écran, wordmark | 120 px de large |
| Écran, badge | 32 px de côté |
| Favicon | 16 px, version simplifiée |
| Impression | 30 mm de large |
| Vidéo | 200 px de large |

## Variantes

1. **Wordmark couleur** : Cloud sur Ink, avec V Purple et point Lime.
2. **Wordmark mono clair** : Cloud sur fond sombre.
3. **Wordmark mono sombre** : Ink sur fond clair.
4. **Badge couleur** : Ink, Purple, Teal, Lime, Gold.
5. **Badge mono** : une couleur, pour gravure ou filigrane.
6. **Icône seule** : montagnes et soleil, sans texte.

## Fonds autorisés

- Ink `#0B1026`.
- Cloud `#F4F1EA`.
- Vibe Purple `#7C4DFF` uniquement avec le wordmark Cloud et un contour Ink.
- Photo ou capture de jeu : ajouter un voile Ink à 40 % ou un rectangle de protection.

## Usages interdits

- Étirer, compresser, incliner ou faire pivoter le logo.
- Ajouter une ombre portée, un contour ou un dégradé sur le wordmark.
- Changer les couleurs hors variantes.
- Poser le logo sur un fond chargé sans voile.
- Utiliser le badge comme wordmark dans un titre.
- Écrire `VibeValley` ou `VIBE VALLEY` en texte courant.
- Ajouter `™` ou `®` sans dépôt effectif.

## Déclinaisons

| Fichier | Usage |
|---|---|
| `vibe-valley-wordmark-color.svg` | Communication principale |
| `vibe-valley-wordmark-mono-light.svg` | Fond sombre |
| `vibe-valley-wordmark-mono-dark.svg` | Fond clair |
| `vibe-valley-badge-color.svg` | Avatar, icône |
| `vibe-valley-badge-mono.svg` | Filigrane |
| `vibe-valley-icon-1024.png` | Icône d'application |
| `vibe-valley-icon-512.png` | Store, Discord |
| `vibe-valley-icon-256.png` | Steam, itch.io |
| `vibe-valley-favicon.ico` | Site web |
| `vibe-valley-wordmark.png` | Fallback |

## Nommage des fichiers

```text
vibe-valley-[type]-[variante]-[taille].[ext]
```

Exemples :

```text
vibe-valley-wordmark-color.svg
vibe-valley-badge-color-512.png
vibe-valley-icon-mono-256.png
```

## Checklist avant publication

- [ ] Le logo est lisible à 32 px.
- [ ] Le contraste est supérieur à 4,5:1 pour le texte.
- [ ] L'espace de protection est respecté.
- [ ] La variante correspond au fond.
- [ ] Le fichier est nommé selon la convention.
- [ ] Le logo n'est pas étiré.
