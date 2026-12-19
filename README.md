# CforCode Adventure

![CforCode Adventure](https://img.shields.io/badge/Game-RPG-brightgreen)
![HTML5](https://img.shields.io/badge/HTML5-Canvas-orange)
![License](https://img.shields.io/badge/License-MIT-blue)

Un petit RPG en pixels, jouable directement dans le navigateur. Aide les villageois, écrase les bugs, ramasse des trésors et deviens le **Maître du Code** !

## 🎮 Jouer

Ouvre simplement `index.html` dans ton navigateur, ou joue en ligne : **[GitHub Pages](https://progra31.github.io/jeu-rpg-cforcode/)**

## 🎯 Fonctionnalités

- **Monde ouvert** : 8 biomes uniques (Prairie, Désert, Toundra, Volcan, Marais, Cavernes, Montagnes, Zone Matrix)
- **Cycle jour/nuit** : Le temps passe, l'ambiance change (activable dans le menu debug)
- **Combat en temps réel** : Attaque, esquive, utilise des potions et des compétences d'armes
- **8 boss épiques** : Roi Bug, Dragon Segfault, Sphinx, Yéti, Seigneur Lava, Hydre Putride, Golem de Cristal, Glitch Prime
- **Quêtes** : Quête principale en 8 étapes + quêtes secondaires dynamiques chez 15+ PNJ
- **Équipement & Craft** : 7 armes évolutives, armures, bottes, anneaux, amulettes, flacons
- **Arène** : 5 vagues de difficulté croissante pour l'or et l'XP
- **Sauvegarde complète** : localStorage + export/import JSON + code de sauvegarde copiable
- **Accessibilité** : Contrôles clavier (WASD/flèches) + tactile (pad à l'écran), thèmes clair/sombre auto

## ⌨️ Commandes

| Touche | Action |
|--------|--------|
| `Flèches` / `WASD` / `ZQSD` | Se déplacer |
| `Espace` / `J` | Attaquer |
| `E` / `Entrée` | Parler / Interagir / Boutique |
| `H` | Boire une potion |
| `1` `2` `3` | Grande potion / Élixir / Potion de rage |
| `I` | 🎒 Sac (inventaire, équipement, vente) |
| `Q` | 📜 Quêtes (principales + secondaires) |
| `B` | 👾 Bestiaire |
| `M` | 🗺️ Carte du monde |
| `Échap` | ⏸ Pause / Menu |
| `F` | 👻 Mode Fantôme (si débloqué) |

*Sur mobile : pad directionnel à gauche, ⚔️ attaquer, 🧪 potion, E parler*

## 🛠️ Menu Debug (secret)

Tape `DEBUG` pendant la partie pour ouvrir le panneau debug :
- Modifier stats, inventaire, position
- Téléportation instantanée
- Débloquer tout (armes, bateau, fantôme, zones, boss)
- **Cycle jour/nuit** : activer/désactiver le cycle automatique
- Éditer la sauvegarde en JSON brut

## 📦 Structure du projet

```
jeu-rpg-cforcode/
├── index.html    # Jeu complet (HTML + CSS + JS en un fichier)
└── README.md     # Ce fichier
```

Tout le jeu tient dans **un seul fichier HTML** (~1000 lignes), sans dépendances externes (sauf la police Google Fonts "Press Start 2P").

## 🔧 Développement

```bash
# Cloner et ouvrir
git clone https://github.com/progra31/jeu-rpg-cforcode.git
cd jeu-rpg-cforcode
# Ouvrir index.html dans un navigateur
```

Pas de build, pas de dépendances npm, juste du vanilla JS/HTML/CSS.

## 📜 Licence

MIT — Libre d'utilisation, de modification et de distribution.

---

*Fait avec ❤️ et beaucoup de `console.log`*