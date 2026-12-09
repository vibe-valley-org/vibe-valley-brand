# 05. Typographie

## Trois familles

| Usage | Police | Graisses | Licence |
|---|---|---|---|
| Titres, logo, écrans d'acte | Bricolage Grotesque | 700, 800 | OFL 1.1 |
| Texte, UI, boutons | Inter | 400, 500, 600 | OFL 1.1 |
| Chiffres, stats, code | JetBrains Mono | 500, 600 | OFL 1.1 |

Liens :

- https://fonts.google.com/specimen/Bricolage+Grotesque
- https://fonts.google.com/specimen/Inter
- https://fonts.google.com/specimen/JetBrains+Mono

Les trois polices sont sous licence SIL Open Font License 1.1. L'incorporation dans un jeu commercial est autorisée. Le fichier `OFL.txt` doit être conservé dans `assets/fonts/`.

## Pourquoi ces polices

- **Bricolage Grotesque** : grotesque contemporain, légèrement irrégulier, parfait pour un ton absurde et sérieux à la fois. Elle donne une personnalité de marque sans être illisible.
- **Inter** : excellente lisibilité à petite taille, très bonne en interface, disponible partout.
- **JetBrains Mono** : chiffres tabulaires, code, statistiques. Elle évite les tremblements de texte quand les ressources changent.

## Hiérarchie écran

| Style | Taille / interligne | Graisse | Tracking | Usage |
|---|---|---|---|---|
| Display XL | 72 / 72 | 800 | -2 % | Écran de titre, carte d'empire |
| Display | 56 / 60 | 800 | -2 % | Titre d'acte, victoire |
| H1 | 40 / 44 | 700 | -1 % | Titre de menu |
| H2 | 28 / 32 | 700 | 0 | Titre de panneau |
| H3 | 22 / 28 | 600 | 0 | Sous-section |
| Body L | 18 / 28 | 400 | 0 | Texte d'introduction |
| Body | 16 / 24 | 400 | 0 | Texte courant |
| Small | 14 / 20 | 400 | 0 | Tooltips, aide |
| Caption | 12 / 16 | 500 | +2 % | Mentions, crédits |
| Overline | 12 / 16 | 600 | +8 %, majuscules | Labels de HUD |

## HUD du jeu

| Élément | Police | Taille | Détail |
|---|---|---|---|
| Valeur de ressource | JetBrains Mono 600 | 24 / 28 | Chiffres tabulaires |
| Label de ressource | Inter 600 | 12 / 16 | Majuscules, tracking +6 % |
| Variation (+12 %) | JetBrains Mono 500 | 14 / 20 | Vert ou rouge sémantique |
| Bouton | Inter 600 | 16 / 20 | Pas de majuscules |
| Tooltip | Inter 400 | 14 / 20 | Maximum 3 lignes |
| Titre de panneau | Bricolage Grotesque 700 | 24 / 28 | Pas de majuscules |
| Toast d'event | Inter 500 | 16 / 22 | Phrase courte |

## Règles d'usage

- Maximum trois graisses par écran.
- Maximum deux familles par écran, plus JetBrains Mono pour les chiffres.
- Jamais de Bricolage Grotesque pour un paragraphe de plus de trois lignes.
- Jamais de texte justifié.
- Jamais de majuscules sur plus de six mots.
- Largeur de ligne idéale : 60 à 70 caractères.
- Les nombres de ressources sont toujours en chiffres tabulaires.
- Les unités sont collées au chiffre : `12,4 k$`, `340 ⚡`, `18 %`.
- En français, espace insécable avant `%`, `:`, `!` et `?`.
- En anglais, pas d'espace avant `%`.

## Chargement dans Godot

- Placer les fichiers `.ttf` ou `.otf` dans `assets/fonts/`.
- Créer une `FontVariation` par graisse utilisée.
- Utiliser un thème global `Theme` pour les tailles et les couleurs.
- Ne pas importer 9 graisses. Trois par famille maximum.
- Activer le rendu MSDF pour les tailles variables.
- Vérifier le rendu à 100 %, 125 % et 150 % de mise à l'échelle.

## Fallbacks

```text
Bricolage Grotesque -> Arial Black -> sans-serif
Inter -> Segoe UI -> system-ui -> sans-serif
JetBrains Mono -> Consolas -> monospace
```

Les fallbacks servent aux documents et aux captures, pas au jeu.

## Interdits

- Une quatrième famille.
- Une police payante ou sans licence claire.
- Un texte en italique pour l'ambiance.
- Un contour épais sur du texte courant.
- Une ombre portée sur les titres de HUD.
- Le tiret cadratin dans les textes.
