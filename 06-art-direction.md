# 06. Direction artistique 3D

## Intention

Un diorama low-poly qu'on a envie de toucher. Des bâtiments trapus, des couleurs franches, des silhouettes qui se lisent à travers un écran de téléphone. Le jeu doit ressembler à une ville jouet posée sur un bureau, pas à une simulation réaliste.

Mots-clés : **toy city, low-poly, flat shading, néon doux, corporate absurde, sticker, légèrement maudit**.

## Formes et silhouettes

- Formes principales : cubes, cylindres, toits à un pan, auvents, cheminées, antennes.
- Silhouettes exagérées : un bâtiment large à la base, plus étroit en haut, avec un détail qui dépasse.
- Chaque bâtiment doit être identifiable en noir et blanc, sans texture.
- Éviter les formes trop fines, les câbles, les grilles, les détails de moins de 10 cm.
- Les angles sont adoucis par des biseaux de 2 à 5 cm.

## Échelle

| Élément | Taille |
|---|---|
| Tuile de grille | 2 m |
| Bâtiment de base | 4 x 4 m, 3 à 8 m de haut |
| Agent | 1,6 m |
| Prop | 0,3 à 1,2 m |
| Arbre | 2 à 4 m |
| Route | 2 m de large |

Règle : 1 unité Godot = 1 mètre.

## Matériaux

- Flat shading, normales par face.
- Roughness entre 0,7 et 0,9.
- Metallic à 0, sauf les racks de GPU, à 0,2 maximum.
- Pas de textures PBR, pas de normal maps, pas d'occlusion en temps réel.
- Couleurs en aplats, 3 à 5 couleurs par asset.
- Les écrans et les LED sont émissifs, mais restent sous 2,0 d'intensité.

## Lumière

- Une lumière directionnelle chaude, angle de 45°, intensité 1,2.
- Une lumière d'appoint froide, intensité 0,3.
- Ambient de 0,25 à 0,35, teinté par l'acte.
- Ombres statiques ou blobs sous les bâtiments.
- Pas d'ombres dynamiques sur tous les objets.
- Pas de ray tracing, pas de SSAO coûteuse, pas de brouillard volumétrique.

## Caméra

- Orthographique, inclinaison de 35°.
- Azimut de 45°, rotation par paliers de 90°.
- Taille orthographique de 20 à 30 unités selon le zoom.
- Pas de FOV, pas de distorsion, pas de caméra libre.
- Léger décalage de parallaxe au zoom, jamais au point de désorienter.

## Environnement par acte

### Acte 1, Garage

- Sol béton clair, herbe jaune, ciel bleu pâle.
- Bâtiments beiges, toits orange, néons absents.
- Props : cartons, canapé éventré, pizza, câbles apparents mais lisibles.
- Ambiance : fin d'après-midi, ombres longues.

### Acte 2, Open Space

- Sol blanc cassé, moquette violette, plantes vertes.
- Bâtiments blancs, vitres turquoise, enseignes Purple.
- Props : bean bags, babyfoot, affiches de motivation ridicules.
- Ambiance : lumière blanche, saturation haute.

### Acte 3, Datacenter

- Sol sombre, grilles, câbles épais.
- Bâtiments noirs, LED Teal, écrans Purple.
- Props : racks, ventilateurs, extincteurs, panneaux danger.
- Ambiance : nuit, contraste fort, néons.

### Acte 4, Slop City

- Sol bitume chaud, buildings corail et or.
- Bâtiments empilés, enseignes géantes, grues.
- Props : panneaux publicitaires, drones, statues de licorne.
- Ambiance : coucher de soleil, magenta et orange.

## Personnages

- Capsule de 1,6 m, tête sphérique, pas de bras détaillés.
- Trois variantes de corps, cinq chapeaux, quatre couleurs.
- Pas de rig, pas d'animation squelettique.
- Animation par code : rebond, rotation, oscillation.
- Les agents portent un accessoire qui indique leur métier : casque, casquette, cravate, tablier.
- Pas de visages réalistes, pas de bouches, pas d'yeux détaillés.

## Props

- Toujours lisibles à 20 mètres.
- Maximum 1 000 triangles par prop.
- Pas de props purement décoratifs qui masquent la grille.
- Les props de synergie doivent être visuellement distincts.
- Les objets interactifs ont un contour ou un halo au survol.

## VFX

| Effet | Durée | Usage |
|---|---|---|
| Pièces | 0,6 s | Vente, contrat |
| Confettis | 1,0 s | Level up, victoire |
| Fumée | 0,8 s | Panne, burnout |
| Glitch | 0,4 s | Hallucination, bad buzz |
| Secousse | 0,2 s | Event majeur |
| Halo | boucle | Bâtiment sélectionné |

Les effets ne doivent jamais masquer le HUD ou empêcher un clic.

## UI dans le monde

- Les icônes de bâtiment flottent au-dessus, en billboard.
- Les jauges de production sont des barres fines, 4 px.
- Les textes de monde utilisent Inter 600, 14 px, avec un fond Ink à 70 %.
- Pas de texte 3D en Bricolage, trop difficile à lire en petit.

## Budget technique

| Élément | Budget |
|---|---|
| Bâtiment | 5 000 triangles |
| Prop | 1 000 triangles |
| Agent | 800 triangles |
| Texture bâtiment | 1024 x 1024 |
| Texture prop | 512 x 512 |
| Matériaux par bâtiment | 1 à 2 |
| Draw calls visibles | 300 maximum |
| Triangles visibles | 100 000 maximum |

## Sources d'assets

| Source | Licence | Usage |
|---|---|---|
| Kenney | CC0 | Buildings, props, UI |
| KayKit | CC0 | Personnages, environnement |
| Quaternius | CC0 | Nature, ville |
| Poly Pizza | CC0 et CC-BY | Props variés |
| Sketchfab | Variable | Uniquement CC0, vérifier chaque asset |

Règles :

- Chaque asset est noté dans `CREDITS.md` avec auteur, licence et URL.
- Pas d'asset dont la licence est inconnue.
- Pas d'asset généré par IA sans vérification visuelle et sans mention.
- Pas de logo ou de marque réelle dans un asset.

## À faire et à ne pas faire

| À faire | À ne pas faire |
|---|---|
| Silhouettes trapues et lisibles | Formes fines et détaillées |
| 3 à 5 couleurs par asset | Dégradés partout |
| Ombres douces et statiques | Ombres dynamiques coûteuses |
| Décor qui raconte une vanne | Décor générique de ville |
| Couleurs saturées mais contrastées | Néons qui bavent |
| Unités cohérentes | Échelles fantaisistes |

## Checklist de revue d'un asset

- [ ] La silhouette est lisible en noir et blanc.
- [ ] L'asset respecte l'échelle.
- [ ] Le pivot est en bas au centre.
- [ ] Le nombre de triangles est dans le budget.
- [ ] Le nombre de matériaux est dans le budget.
- [ ] La licence est notée dans `CREDITS.md`.
- [ ] L'asset ne contient pas de marque réelle.
- [ ] L'asset ne jure pas avec la palette de l'acte.
