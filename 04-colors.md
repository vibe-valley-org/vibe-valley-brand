# 04. Couleurs

## Palette principale

| Nom | Hex | RGB | Rôle | Part |
|---|---|---|---|---|
| Ink | `#0B1026` | 11, 16, 38 | Fond sombre, texte sur clair | 40 % |
| Cloud | `#F4F1EA` | 244, 241, 234 | Fond clair, texte sur sombre | 30 % |
| Vibe Purple | `#7C4DFF` | 124, 77, 255 | Couleur primaire, actions, marque | 10 % |
| Slop Lime | `#C6FF00` | 198, 255, 0 | Accent, succès, argent, CTA | 5 % |
| Hype Coral | `#FF6B6B` | 255, 107, 107 | Hype, danger, alertes | 5 % |
| Compute Teal | `#00D9C0` | 0, 217, 192 | Compute, énergie, info | 5 % |
| Cash Gold | `#FFC53D` | 255, 197, 61 | Cash, récompenses, contrats | 5 % |

## Surfaces et texte

| Nom | Hex | Usage |
|---|---|---|
| Surface Dark | `#151B33` | Panneaux, cartes, HUD sur fond sombre |
| Border Dark | `#2A3352` | Bordures, séparateurs, grilles |
| Cloud | `#F4F1EA` | Texte principal sur fond sombre |
| Text Muted | `#9CA3AF` | Texte secondaire sur fond sombre |
| Ink | `#0B1026` | Texte principal sur fond clair |
| Muted Light | `#6B7280` | Texte secondaire sur fond clair |

## Sémantique

| État | Hex | Contraste sur Ink |
|---|---|---|
| Succès | `#3DDC97` | 10,64:1 |
| Danger | `#FF5C5C` | 6,21:1 |
| Info | `#4DA3FF` | 7,16:1 |
| Warning | `#FFC53D` | 11,92:1 |

## Contrastes vérifiés

| Combinaison | Ratio | Usage |
|---|---|---|
| Cloud sur Ink | 16,68:1 | Texte courant, AAA |
| Ink sur Cloud | 16,68:1 | Texte courant, AAA |
| Lime sur Ink | 15,86:1 | Accent, AAA |
| Gold sur Ink | 11,92:1 | Chiffres, AAA |
| Teal sur Ink | 10,47:1 | Chiffres, AAA |
| Muted sur Ink | 7,41:1 | Texte secondaire, AAA |
| Coral sur Ink | 6,78:1 | Alertes, AA |
| White sur Purple | 4,81:1 | Bouton primaire, AA |
| Purple sur Ink | 3,91:1 | Grand texte ou graphique uniquement |

Règles :

- Le texte courant doit être à 4,5:1 minimum.
- Le grand texte, 24 px et plus, peut descendre à 3:1.
- Le Purple sur Ink est interdit pour du texte courant.
- Ne jamais utiliser la couleur seule pour porter une information. Toujours ajouter une icône ou un libellé.

## Proportions

- 60 % de base : Ink ou Cloud selon l'écran.
- 25 % de surfaces : panneaux, cartes, HUD.
- 10 % de Vibe Purple.
- 5 % d'accents : Lime, Coral, Teal, Gold.

Un écran ne doit pas avoir plus de trois accents différents.

## Par acte

| Acte | Fond dominant | Accent 1 | Accent 2 | Ambiance |
|---|---|---|---|---|
| 1 Garage | Cloud, beige | Gold | Lime | Ensoleillé, modeste |
| 2 Open space | Cloud, blanc | Purple | Teal | Saturé, startup |
| 3 Datacenter | Ink | Teal | Purple | Nocturne, néon |
| 4 Slop City | Ink, Purple | Coral | Gold | Coucher de soleil, empire |

## Dégradés

Autorisés uniquement pour les fonds et les effets, jamais sur le wordmark.

```text
Sunset : #FF6B6B -> #7C4DFF -> #0B1026
Night  : #0B1026 -> #151B33 -> #00D9C0
Gold   : #FFC53D -> #FF6B6B
```

## Couleurs interdites

- Les gris bleutés génériques type `#1E1E1E`, `#333333`.
- Les dégradés arc-en-ciel.
- Le vert néon acide autre que Slop Lime.
- Le violet pastel, qui casse le contraste.
- Les couleurs de marque réelles d'entreprises tech.

## Accessibilité

- Tester chaque écran en niveaux de gris.
- Tester avec un filtre deutéranopie.
- Ne pas coder l'état d'un bâtiment uniquement par sa couleur.
- Prévoir un mode contraste élevé dans les options.
- Les tailles de texte doivent pouvoir augmenter de 30 % sans casser la mise en page.
