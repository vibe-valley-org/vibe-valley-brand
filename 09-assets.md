# 09. Pipeline des assets

## Arborescence

```text
game/assets/
├── 3d/
│   ├── buildings/
│   ├── props/
│   ├── characters/
│   └── environment/
├── audio/
│   ├── music/
│   └── sfx/
├── fonts/
├── textures/
├── ui/
│   ├── icons/
│   ├── panels/
│   └── logo/
└── vfx/
```

## Nommage

```text
[catégorie]_[nom]_[variante].[ext]
```

| Catégorie | Préfixe | Exemple |
|---|---|---|
| Bâtiment | `bld` | `bld_agent_desk_a.glb` |
| Prop | `prop` | `prop_bean_bag_a.glb` |
| Personnage | `chr` | `chr_agent_hat_a.glb` |
| Environnement | `env` | `env_tree_pine_a.glb` |
| Icône | `icon` | `icon_cash.svg` |
| Panneau UI | `ui` | `ui_panel_dark.png` |
| Musique | `mus` | `mus_garage_loop.ogg` |
| Effet sonore | `sfx` | `sfx_place_01.ogg` |
| Texture | `tex` | `tex_atlas_city_a.png` |
| Effet visuel | `vfx` | `vfx_coin_burst.tscn` |

Règles :

- Minuscules, underscores, pas d'espaces, pas d'accents.
- Variantes : `a`, `b`, `c`.
- Numéros d'effet : `01`, `02`, `03`.
- Pas de `final`, `final2`, `vraiment_final`.

## Formats

| Type | Format | Source |
|---|---|---|
| Modèle 3D | `.glb` | `.blend`, `.fbx` |
| Texture | `.png` | `.psd`, `.kra` |
| Icône | `.svg` | `.svg` |
| Audio | `.ogg` | `.wav` |
| Police | `.ttf` ou `.otf` | fichier original |
| Scène VFX | `.tscn` | Godot |

- Les sources lourdes (`.blend`, `.psd`, `.wav`) vont dans `assets/source/` ou dans un stockage externe.
- Les fichiers exportés vont dans le dossier final.
- Pas de `.fbx` dans le projet Godot, convertir en `.glb`.

## Échelle et orientation

- 1 unité Godot = 1 mètre.
- Grille de 2 mètres.
- Pivot au centre de la base, au niveau du sol.
- Axe avant : `-Z` dans Godot.
- Les bâtiments font face à la caméra par défaut, orientation `+Z` dans Blender avant export.
- Appliquer les transformations avant export : `Ctrl+A`, All Transforms.

## Optimisation

- Fusionner les matériaux quand c'est possible.
- Une texture atlas par famille de bâtiments.
- Pas de texture supérieure à 1024 px pour un bâtiment.
- Pas de texture supérieure à 512 px pour un prop.
- Pas d'animation squelettique.
- Les animations de prop sont des rotations ou des translations dans Godot.
- Utiliser `MultiMeshInstance3D` pour les props répétés.
- Activer la compression de texture sans perte pour les aplats.

## Git LFS

Les fichiers suivants passent par Git LFS :

```text
*.glb
*.gltf
*.blend
*.png
*.jpg
*.psd
*.wav
*.ogg
*.ttf
*.otf
```

Commande d'installation :

```text
git lfs install
git lfs track "*.glb"
git lfs track "*.png"
git lfs track "*.ogg"
git add .gitattributes
```

Règle : ne jamais committer un fichier de plus de 10 Mo sans LFS.

## Crédits

Chaque asset doit être inscrit dans `CREDITS.md` :

```text
| Asset | Auteur | Licence | URL | Modifications |
|---|---|---|---|---|
| bld_agent_desk_a | Kenney | CC0 | https://kenney.nl | Recoloré |
```

Sans cette ligne, l'asset ne rentre pas dans le jeu.

## Audio

- Musique : `.ogg`, 44,1 kHz, stéréo, 128 à 160 kbps.
- SFX : `.ogg`, 44,1 kHz, mono, 96 à 128 kbps.
- Normaliser les SFX à -16 LUFS, les pics à -3 dB.
- Les boucles doivent être sans blanc.
- Nommer les variantes : `sfx_place_01`, `sfx_place_02`, `sfx_place_03`.

## Fonts

- Trois familles maximum : Bricolage Grotesque, Inter, JetBrains Mono.
- Conserver `OFL.txt` à côté des fichiers.
- Ne pas modifier les fichiers de police.
- Utiliser des `FontVariation` pour les graisses.

## Checklist de revue

- [ ] Le nom respecte la convention.
- [ ] Le format est le bon.
- [ ] L'échelle est correcte.
- [ ] Le pivot est au sol, au centre.
- [ ] Les transformations sont appliquées.
- [ ] Le budget de triangles est respecté.
- [ ] Le budget de textures est respecté.
- [ ] La licence est notée dans `CREDITS.md`.
- [ ] Le fichier est en LFS si nécessaire.
- [ ] L'asset est cohérent avec la palette de l'acte.
