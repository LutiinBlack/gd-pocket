# GD Pocket

<img src="icons/icon-192.png" alt="Logo de GD Pocket : une poche en jean avec le symbole du code" width="96">

Éditeur GDScript de poche pour modifier les scripts d'un projet Godot 4 depuis un téléphone ou une tablette, directement dans un dépôt GitHub.

<p align="center"><a href="https://lutiinblack.github.io/gd-pocket/"><img src="media/demo.gif" alt="Démo animée de GD Pocket v0.17 : coloration Godot 4, erreurs en direct, doc de Godot, aller à la définition, modèles, envoi sur GitHub, mode hors ligne, téléphone et tablette" width="720"></a></p>

- **Version actuelle : v0.17.0** (16/11/2026 : doc de Godot dans 🎯, mes touches, onglets déplaçables, plein écran) — v0.16.x validées sur le téléphone Android et l'iPad mini 2 (iOS 12)
- **Langues :** français et anglais (English)
- **Appli en ligne :** https://lutiinblack.github.io/gd-pocket/
- **Format :** application web installable (PWA), distribuée hors Google Play et App Store

## Installer

1. Ouvrir l'adresse de l'appli dans Chrome (Android) ou Safari (iPhone / iPad) : l'écran d'accueil présente GD Pocket.
2. « 📲 Installer l'appli » (Android : fenêtre d'installation ; iOS : bouton Partager › « Sur l'écran d'accueil »). L'appli installée s'ouvre directement sur l'éditeur.
3. Dans l'appli : 📁 › Réglages › Dépôts GitHub › ＋ Ajouter un dépôt (propriétaire, nom, branche, jeton existant ou nouveau).

Le jeton est un jeton GitHub *fine-grained* limité au(x) dépôt(s) voulu(s), avec la permission **Contents : Read and write**. Un même jeton peut servir à plusieurs dépôts (Réglages › 🔑 Jetons) ; le remplacer à son expiration met à jour tous ses dépôts. Il reste uniquement sur l'appareil et n'est envoyé qu'à `api.github.com`. Sur iOS, l'appli installée a son propre stockage : y recoller le jeton.

🔒 **Sécurité du jeton :** voir [SECURITE.md](SECURITE.md) ([English](SECURITY.md)).

## Fonctionnalités

### Éditeur
- Coloration GDScript avec les couleurs de l'éditeur Godot 4 (thème Godot ou Dracula)
- Autocomplétion pendant la frappe (mots-clés, annotations, types, fonctions courantes, mots du fichier)
- Indentation par tabulations, automatique après une ligne finissant par `:`
- **Erreurs en direct, comme dans Godot** : ligne fautive en rouge, ● dans la marge et explication dans la barre d'état (« : » oublié, parenthèses / crochets / guillemets non fermés, indentation incohérente, bloc vide, `=` au lieu de `==`…)
- **⌨️ Mes touches** (Réglages) : choisir les symboles de la barre de touches (ajouter les siens, retirer, changer l'ordre)
- Barre de touches : 🧩 modèles de code, flèches ← ↑ ↓ → (appui long = déplacement continu), Tab (`"` `(` `[` `{` ouvrent la paire, comme le clavier), `:`, `(`, `)`, `_`, `"`, `$`, `@`, `=`, `.`, `[]`, `{}`, `->`, `#`
- **Modèles de code 🧩** : 25 modèles (func, _ready, _process, signal, @export, @onready, for, match, await…) insérés à la bonne indentation, et **⭐ mes modèles** enregistrés depuis une sélection ou des lignes choisies (renommer, supprimer, inclus dans la sauvegarde)
- **Sélection au doigt** : double toucher = un mot, triple toucher = une ligne, touche « Sél » + flèches pour agrandir la sélection
- **🎯 Aller à la définition** (barre de touches, F12 ou Ctrl + clic) : saute à la déclaration d'une fonction, variable, signal ou constante, dans le script (variable locale d'abord) ou dans un autre script du dépôt
- **📘 Doc de Godot dans 🎯** : sur un nom de Godot (méthode, propriété, signal, constante, classe), description, paramètres et type ; classe devinée (`var x: Type`, `Type.new()`, `extends`) ; fiches de la doc officielle gardées pour le hors ligne, lien vers la doc en français
- **Noms inconnus soulignés en orange** : un nom déclaré nulle part (ni dans le script, ni dans les autres scripts, ni parmi les noms Godot connus, autoloads compris) est signalé comme un doute ; désactivable
- ↶ Annuler, ↷ Rétablir, ☰ Plan du script (fonctions, signaux, constantes…)
- Recherche (Ctrl+F) et remplacer (Ctrl+H), avec respect des majuscules en option
- **Recherche dans tout le projet** (📁 › « 🔎 Chercher dans le contenu des scripts », ou « ⧉ Projet » dans la recherche) : résultats par fichier et par ligne, un toucher ouvre le script à la bonne ligne ; aussi hors ligne
- Onglets : plusieurs fichiers ouverts, point orange = modifié non envoyé, ⟳ = changé sur GitHub ; appui long puis glisser pour changer leur ordre
- **⛶ Plein écran** (à droite des onglets) : cache l'en-tête pour laisser toute la place au code
- Taille du texte réglable, retour à la ligne en option
- Lignes modifiées repérées dans la marge : ● orange (nouvelle ou modifiée), ▸ orange (lignes supprimées), jusqu'à l'envoi
- Messages dans un bandeau en haut de l'écran : ✔ vert qui disparaît seul, ⚠ / ⛔ qui restent jusqu'à « OK »
- Clavier ouvert : la barre de touches reste visible (au-dessus du clavier sur le téléphone, en haut sous les onglets sur l'iPad iOS 12)

### GitHub
- Liste des fichiers du dépôt : affichage « Tout » ou « Par dossier », tri (nom, type, récemment ouverts), filtre, types de fichiers (scripts, scènes et ressources, tous)
- « ↻ Actualiser » lit toujours la liste fraîche et marque les nouveaux fichiers
- **Envoyer** : fenêtre « Vérifier avant d'envoyer » avec les différences ligne par ligne, les erreurs restantes et le message du commit
- **Envoi groupé** : plusieurs onglets modifiés envoyés en un seul commit ; chaque fichier peut être consulté (différences, erreurs) avant l'envoi
- **Historique 🕘** : 30 dernières versions d'un fichier, comparaison avec l'onglet, restauration
- ↻ Recharger un onglet depuis GitHub ; mise à jour automatique des onglets sans modifications
- Créer un script (avec modèle `extends`), renommer / déplacer et supprimer, le fichier `.gd.uid` de Godot 4.4+ suivant le script ; « ＋ Nouveau dossier… » pour ranger un script dans un dossier qui n'existe pas encore
- Renommer / déplacer corrige les `preload()` / `load()` des autres scripts qui citent l'ancien chemin, dans le même commit
- Détection des conflits si le fichier a changé sur GitHub depuis son ouverture
- Plusieurs dépôts ; jetons partagés entre dépôts ou un jeton par dépôt

### Hors ligne
- Bouton « Hors ligne » (📁) : garde une copie des scripts sur l'appareil et montre l'état (✔ 26/26, « 3 à màj ») ; dans la liste ✔ copie à jour, ⬇ copie ancienne ; Réglages › ✈️ Hors ligne pour la place utilisée et l'effacement
- Sans Internet : ouvrir, modifier, créer, renommer, supprimer et envoyer (actions mises en attente ⏳) ; historique déjà consulté lisible
- Au retour d'Internet, fenêtre « Synchroniser » : pour chaque fichier, ↑ envoyer sa version ou ↓ reprendre celle de GitHub, avec comparaison ; conflits signalés ⚠ ; un seul commit par dépôt

### Appli
- **Écran d'accueil** dans le navigateur (présentation, Installer l'appli, présentation PDF, FR / EN) ; jamais dans l'appli installée, revisible dans Réglages › ❓ Aide
- **Réglages** : sur téléphone en portrait, colonne d'icônes seules (📦 🔑 🎨 ✈️ 💾 🐞 ❓) ; noms affichés sur tablette et en paysage
- **Tutoriel en bulles** au premier lancement, à revoir avec le bouton « ? » (📁) ou Réglages › ❓ Aide
- **Langue** : français ou anglais (Réglages › 🎨 Affichage), celle de l'appareil par défaut
- **🐞 Signaler un problème** (Réglages) : ouvre un signalement pré-rempli dans les [Issues](https://github.com/LutiinBlack/gd-pocket/issues) du dépôt, avec les infos techniques (jamais le jeton) ; brouillon gardé hors ligne
- **💾 Sauvegarde des réglages** (Réglages) : export des dépôts et réglages dans un fichier et import sur un autre appareil ; les jetons ne sont jamais exportés
- Fenêtre « Nouvelle version » avec les nouveautés : « Mettre à jour » ou « Plus tard »
- Compatible avec les navigateurs récents et Safari 12 (iOS 12)

## Flux de travail avec Godot

1. GD Pocket : ouvrir → modifier → Envoyer (commit direct sur la branche).
2. PC (GitHub Desktop) et autres applis Git (GitSync) : faire un *pull* avant de modifier.
3. Un nouveau script doit encore être attaché à un nœud dans l'éditeur Godot.
4. Un nouveau modèle `.glb` : ouvrir le projet dans Godot avant de synchroniser, pour que le fichier `.glb.import` soit créé et envoyé.

## Limites

- La vérification en direct regarde la forme du code ; les noms inconnus (v0.16) sont un doute signalé en orange, pas une certitude ; les erreurs de type et les appels de fonction mal écrits restent à voir dans Godot.
- « Aller à la définition » cherche par le nom, sans analyse des types ; pour la doc de Godot, la classe est devinée simplement (`x.nom` suivi sur un niveau seulement).
- Autocomplétion par mots, sans analyse des types.
- Hors ligne, le renommage ne corrige pas les `preload()` / `load()` qui citent l'ancien chemin ; les scènes (`.tscn`) sont retrouvées par Godot grâce au `.uid`.
- Hors ligne, seuls les fichiers préparés (⬇) ou déjà ouverts sont disponibles, et seules les versions d'historique déjà consultées.
- iPad iOS 12 : la place du clavier est estimée (Safari 12 ne la donne pas).

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | l'appli entière (interface, éditeur, GitHub) |
| `sw.js` | service worker : cache hors ligne et mises à jour |
| `changelog.json` | nouveautés affichées dans la fenêtre « Nouvelle version » |
| `manifest.webmanifest`, `icons/` | installation sur l'écran d'accueil (logo « la poche », écrans de démarrage iOS) |
| `presentation/` | présentation de GD Pocket en PDF (français, anglais) |
| `SECURITE.md`, `SECURITY.md` | sécurité du jeton (français, anglais) |
| `LICENSE` | licence MIT |

Publier une nouvelle version : changer `VERSION` dans `sw.js`, `APP_VERSION` dans `index.html`, ajouter une entrée en tête de `changelog.json`, puis pousser sur `main` (GitHub Pages met jusqu'à ~10 min à se mettre à jour).

## Historique

| Version | Date | Nouveautés |
|---|---|---|
| v0.17.0 | 16/11/2026 | Doc de Godot dans 🎯, ⌨️ mes touches, onglets déplaçables, ⛶ plein écran, exemple neutre du filtre |
| v0.16.3 | 15/11/2026 | Correctif iPad : plus de bande sombre à la place du clavier à l'ouverture d'un fichier |
| v0.16.2 | 14/11/2026 | Correctif : formulaire « Nouveau dépôt » vide pour les nouveaux utilisateurs, avec des exemples |
| v0.16.1 | 14/11/2026 | Correctif : touche « Sél » (les flèches agrandissent la sélection), choix des lignes sans sélection pour « Mes modèles », 🎯 sur un mot-clé |
| v0.16.0 | 14/11/2026 | Réglages en icônes sur téléphone, mes modèles de code, aller à la définition, noms inconnus en orange, logo « la poche » et écran d'accueil |
| v0.15.0 | 13/11/2026 | Recherche dans tout le projet, chemins corrigés au renommage, nouveau dossier, sauvegarde des réglages, traduction anglaise terminée |
| v0.14.0 | 09/11/2026 | Tutoriel en bulles, appli en anglais, 🐞 Signaler un problème, page sécurité du jeton, fenêtres ＋ et « Nouveau script » en blocs |
| v0.13.0 | 09/11/2026 | Bandeau de messages, « Aucun fichier à envoyer », lignes modifiées dans la marge, panneau 📁 en blocs, hors ligne plus clair |
| v0.12.1 | 08/11/2026 | Correctif clavier Samsung (saisie compatible Android), paires de la barre de touches |
| v0.12.0 | 04/11/2026 | Mode hors ligne et synchronisation, jetons partagés, différences fichier par fichier dans l'envoi groupé, flèches, barre de touches visible avec le clavier |
| v0.11.0 | 30/10/2026 | Erreurs en direct, vérification avant envoi, modèles de code, envoi groupé, historique d'un fichier, liste toujours à jour |
| v0.10.0 | 30/10/2026 | En-tête allégé (↶ ↷ ☰), recharger depuis GitHub, différences avant envoi, plan du script, taille du texte |
| v0.9.0 | 29/10/2026 | Plusieurs dépôts, réglages en deux colonnes, liste par dossier et tri |
| v0.8.0 | 29/10/2026 | Menu ＋, recherche et remplacer, barre du bas repliable, fenêtre « Nouvelle version » |
| v0.7.x | 28–29/10/2026 | Renommer / déplacer, compatibilité iOS 12, démarrage sur la liste |
| v0.1–v0.6 | 28/10/2026 | Prototype, PWA, connexion GitHub, couleurs Godot, onglets, création et suppression |

## Licence

GD Pocket est distribué sous licence [MIT](LICENSE) : chacun peut l'utiliser, le modifier et le partager, en gardant la mention de copyright.

Conçu, dirigé et testé par Lutiin Black, développé avec l'aide de Claude (IA).

Basé sur [CodeMirror 5](https://codemirror.net/5/) (licence MIT).
