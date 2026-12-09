# 07. UI et UX

## Principes

1. **Le jeu d'abord.** L'interface disparaît quand on joue. Pas de panneaux permanents inutiles.
2. **Un chiffre, une couleur, un label.** Chaque ressource est reconnaissable sans lire.
3. **Trois clics maximum** pour construire, améliorer ou accepter un contrat.
4. **Pas de modal sans issue.** Toujours un bouton clair pour fermer ou annuler.
5. **Le feedback avant l'animation.** Un clic doit produire un résultat immédiat, même si l'animation arrive après.

## Grille et espacement

- Grille de 12 colonnes, gouttière de 24 px.
- Unité de base : 8 px.
- Marges d'écran : 24 px en 1080p, 16 px en 720p.
- Rayon des cartes : 12 px.
- Rayon des boutons : 8 px.
- Bordure : 1 px, couleur `#2A3352`.
- Ombre : uniquement sur les modales, pas sur les cartes.

## Zones du HUD

```text
+--------------------------------------------------------------+
| RESSOURCES : cash | compute | hype | réputation | slopshare   |
+----------+---------------------------------------+-----------+
|          |                                       |           |
| BÂTIR    |              SCÈNE 3D                 | CONTRATS  |
|          |                                       | EVENTS    |
|          |                                       |           |
+----------+---------------------------------------+-----------+
| VITESSE 1x 2x 4x PAUSE                          | AIDE      |
+--------------------------------------------------------------+
```

- Barre supérieure : 64 px de haut.
- Panneau de gauche : 280 px de large, repliable.
- Panneau de droite : 320 px de large, repliable.
- Barre du bas : 56 px.
- En 1280 x 720, les panneaux se replient par défaut.

## Composants

### Bouton

| Taille | Hauteur | Padding | Texte |
|---|---|---|---|
| S | 32 px | 8 / 12 | Inter 500, 14 |
| M | 48 px | 12 / 20 | Inter 600, 16 |
| L | 56 px | 16 / 28 | Inter 600, 18 |

Variantes :

- **Primaire** : fond Purple, texte Cloud.
- **Secondaire** : fond Surface Dark, bordure Border Dark, texte Cloud.
- **Fantôme** : pas de fond, texte Cloud.
- **Danger** : fond Danger, texte Ink.
- **Désactivé** : opacité 40 %, pas de curseur pointer.

États : repos, survol, appui, focus, désactivé, chargement.

### Carte

- Fond Surface Dark.
- Padding 16 px.
- Titre Bricolage 700, 20 px.
- Description Inter 400, 14 px.
- Maximum 3 lignes, puis ellipsis.
- Coût aligné à droite, en JetBrains Mono.

### Tooltip

- Fond Ink à 95 %, bordure Border Dark.
- Padding 12 / 16.
- Largeur maximale 280 px.
- Apparition après 400 ms.
- Jamais sur un élément désactivé sans explication.

### Toast

- Largeur 320 px.
- Fond Surface Dark, bordure gauche de 4 px colorée.
- Titre Inter 600, 16 px.
- Texte Inter 400, 14 px.
- Durée 4 secondes, 8 secondes si action requise.
- Maximum 3 toasts empilés.

### Modale

- Voile Ink à 70 %.
- Largeur 560 px maximum.
- Titre Bricolage 700, 28 px.
- Deux boutons maximum.
- Fermeture avec Échap.
- Focus piégé dans la modale.

### Curseur Slop Meter

- Piste de 8 px, fond Border Dark.
- Remplissage dégradé Lime vers Coral.
- Poignée ronde de 20 px.
- Labels : Qualité à gauche, Volume à droite.
- Valeur affichée en JetBrains Mono.

### Jauge de ressource

- Hauteur 6 px.
- Fond Border Dark.
- Remplissage couleur de la ressource.
- Pas d'animation de remplissage supérieure à 300 ms.

## Icônes

- Style : contour 2 px, coins arrondis, grille 24 px.
- Bibliothèque : Lucide, licence ISC.
- Toujours accompagner d'un label dans le HUD.
- Les icônes de bâtiment sont des silhouettes pleines, pas des contours.
- Taille : 16, 20, 24, 32 px.

## Mouvement

- Durée standard : 150 à 250 ms.
- Courbe : ease-out.
- Rebond autorisé uniquement pour les récompenses.
- Pas d'animation qui bloque une action.
- Les nombres peuvent compter, mais jamais au-delà de 400 ms.
- Réduire les animations si l'option accessibilité est active.

## Accessibilité

- Contraste minimum 4,5:1 pour le texte.
- Taille de texte réglable de 100 % à 130 %.
- Mode daltonien : formes et icônes en plus des couleurs.
- Mode contraste élevé.
- Toutes les actions au clavier.
- Échap ferme toujours la couche supérieure.
- Pas de flash supérieur à 3 Hz.
- Sous-titres pour les sons importants.
- Possibilité de mettre le jeu en pause à tout moment.

## Écrans

1. **Titre** : logo, Jouer, Continuer, Options, Crédits, Quitter.
2. **Sélection de sauvegarde** : trois slots, date, acte, slopshare.
3. **Jeu** : HUD, scène, panneaux.
4. **Pause** : Reprendre, Options, Photo mode, Quitter.
5. **Fin de run** : victoire ou défaite, stats, carte d'empire, Rejouer.
6. **Options** : audio, langue, accessibilité, plein écran.
7. **Crédits** : équipe, assets, licences.
8. **Classement local** : 10 meilleures runs.

## Onboarding

Cinq étapes, moins de 90 secondes, aucune lecture longue.

| Étape | Action | Texte FR |
|---|---|---|
| 1 | Poser un bureau | « Commence petit. Un bureau, un agent, zéro scrupule. » |
| 2 | Poser un rack | « Ton agent a besoin de compute. Sinon il réfléchit. » |
| 3 | Poser un hub | « Vends le slop avant qu'il ne prenne de la valeur. » |
| 4 | Vendre | « Premier argent. Ça commence toujours comme ça. » |
| 5 | Contrat | « Accepte un contrat. Tu pourras regretter plus tard. » |

Règles :

- Un tooltip par étape, ancré sur l'élément.
- La scène ralentit pendant l'onboarding.
- Le joueur peut passer l'onboarding.
- L'onboarding est rejouable depuis les options.

## Gestion des erreurs

- « Pas assez de cash » : toast court, bouton de construction grisé.
- « Place occupée » : fantôme rouge, pas de son d'erreur agressif.
- « Compute insuffisant » : icône Teal clignotante, tooltip explicatif.
- « Sauvegarde corrompue » : proposer un backup, ne jamais écraser silencieusement.
- « Crash » : écran de récupération avec bouton Relancer et Envoyer le rapport.

## À faire et à ne pas faire

| À faire | À ne pas faire |
|---|---|
| Un HUD compact | Quatre barres de ressources géantes |
| Des tooltips courts | Des tutoriels de 10 écrans |
| Des couleurs sémantiques | Des couleurs décoratives pour les états |
| Des boutons larges | Des icônes seules sans label |
| Des animations courtes | Des transitions de 1 seconde |
| Un mode contraste élevé | Un texte gris sur gris |
