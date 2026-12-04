# Calque AR

Appli web pour **décalquer une image à travers la caméra du téléphone**. L'image s'affiche par-dessus ce que filme la caméra, avec une opacité réglable : tu poses ton téléphone au-dessus de ta feuille et tu dessines en suivant le modèle.

Un **assistant** peut aussi analyser l'image et la découper en étapes, du global au détail : masses, proportions, grandes formes, valeurs, contours, détails.

L'appli fonctionne dans Safari et s'installe sur l'écran d'accueil comme une vraie app (PWA), sans passer par l'App Store.

---

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Installation sur iPhone](#installation-sur-iphone)
- [Premier lancement](#premier-lancement)
- [Bien installer son téléphone](#bien-installer-son-téléphone)
- [La barre d'outils](#la-barre-doutils)
- [Les gestes](#les-gestes)
- [Préparer l'image](#préparer-limage)
- [Dessiner par étapes](#dessiner-par-étapes)
- [Repères et Figer](#repères-et-figer)
- [Comparer](#comparer)
- [Galerie](#galerie)
- [Réglages d'affichage](#réglages-daffichage)
- [Conseils](#conseils)
- [Confidentialité](#confidentialité)
- [Limites connues](#limites-connues)
- [Dépannage](#dépannage)
- [Structure du projet](#structure-du-projet)

---

## Fonctionnalités

- Image superposée à la caméra arrière, avec une **opacité de 0 à 100 %**
- Déplacement, zoom et rotation au doigt, avec un bouton **Annuler**
- **Repères d'alignement** à recopier sur la feuille
- **Figer** pour bloquer la position, le zoom et la rotation
- **Préparation de l'image** : recadrage, rotation, noir et blanc, luminosité, contraste, saturation
- **Analyse à la demande** et dessin **par étapes** (7 étapes), avec un niveau de détail réglable
- **Comparer** : photo figée de ton dessin, avec une ligne à faire glisser pour voir le dessin avec et sans le modèle
- **Galerie** des 12 dernières images, enregistrées sur le téléphone
- Filtres : Normal, N&B, Contraste, Inversé, Contours
- Grille (3×3, 4×4, 6×6) et couleur du trait (noir, rouge, bleu, blanc)
- L'écran reste allumé pendant l'utilisation
- Tutoriel au premier lancement, à revoir quand tu veux
- Fonctionne **hors ligne** après une première ouverture

---

## Installation sur iPhone

L'appli fonctionne dans **Safari, Brave, Chrome, Firefox**… Sur iPhone, ils utilisent tous le même moteur que Safari. L'ajout à l'écran d'accueil passe par le bouton **Partager** du navigateur (iOS 16.4 ou plus pour les navigateurs autres que Safari).

1. Ouvre le lien de l'appli dans ton navigateur.
2. Touche **Démarrer la caméra**, puis **Autoriser**.
3. Touche le bouton **Partager** (le carré avec une flèche), puis **Sur l'écran d'accueil**.
4. L'icône **Calque** apparaît : l'appli s'ouvre désormais en plein écran, comme une app classique.

> L'appli doit être ouverte depuis une adresse en **https** (GitHub Pages par exemple). Ouvert directement depuis l'app Fichiers, le fichier `index.html` n'a pas accès à la caméra.

**Pour ne plus avoir à autoriser la caméra à chaque fois :** dans Safari, touche **aA** dans la barre d'adresse, puis **Réglages du site web › Caméra › Autoriser**.

L'appli utilise **uniquement la caméra**, jamais le micro.

---

## Premier lancement

1. **Démarrer la caméra** : la caméra arrière s'affiche.
2. **Tutoriel** : 8 écrans qui présentent l'essentiel. Tu peux le passer avec **Passer**, et le revoir plus tard avec **bulle ••• › Aide**.
3. **Choix d'une image** : la galerie s'ouvre, touche **Ajouter**. Un rond de chargement « Import de l'image… » s'affiche le temps de l'import.
4. **« Préparer et analyser cette image ? »**
   - **Oui** : tu passes par la préparation (recadrage, contraste…), puis l'analyse en étapes.
   - **Plus tard** : l'image s'affiche telle quelle. Tu pourras l'analyser plus tard avec **Étapes**.

Aux lancements suivants, si la caméra est déjà autorisée, l'appli démarre directement avec ta dernière image, à la même position.

---

## Bien installer son téléphone

- Utilise le téléphone **à la verticale** (le mode paysage n'est pas disponible).
- Pose-le sur un **support stable** à **20–30 cm** au-dessus de la feuille : un verre retourné, une pile de livres, un support de téléphone…
- Garde-le **le plus parallèle possible à la feuille**, sinon le dessin sera déformé.
- Éclaire bien la feuille : une lumière franche améliore beaucoup la netteté de la caméra.

---

## La barre d'outils

| Bouton | Rôle |
|---|---|
| **Images** | Ouvre la galerie : choisir, ajouter ou supprimer une image |
| **Étapes** | Affiche ou masque l'assistant. Si l'image n'est pas encore analysée, ouvre la préparation puis lance l'analyse |
| **Figer** | Bloque ou débloque la position, le zoom et la rotation de l'image |
| **Comparer** | Fige la caméra pour comparer ton dessin au modèle |
| **Annuler** | Annule le dernier déplacement, zoom, rotation, Miroir ou Centrer (jusqu'à 40 actions) |

Au-dessus des boutons, tu trouves aussi les chips **Grille**, **Trait** (couleur des traits) et **Repères**.

### La bulle « ••• »

La bulle semi-transparente **en bas à droite** ouvre un menu en arc : **Préparer**, **Filtre**, **Miroir**, **Centrer**, **Aide** (revoir le tutoriel), et **Lampe** si le téléphone le permet.

### L'opacité

L'opacité a son propre curseur, **sur la droite de l'écran** : fais un **appui long** n'importe où sur l'image, puis glisse vers le haut ou le bas. Tu peux aussi glisser directement sur le curseur tant qu'il est affiché.

### Replier le panneau

Touche la **flèche** en haut de la barre, ou **glisse vers le bas** sur la barre, pour la replier et libérer l'écran. Touche-la à nouveau, ou glisse vers le haut, pour la rouvrir. L'appli se souvient de ton choix.

Quand le panneau est replié :
- **« Figé »** s'affiche si l'image est bloquée ;
- de **petites flèches** en haut de l'écran permettent de changer d'étape.

---

## Les gestes

| Geste | Action |
|---|---|
| 1 doigt | Déplacer l'image |
| 2 doigts | Zoomer et tourner |
| Appui long, puis glisser vers le haut ou le bas | Régler l'opacité (le curseur apparaît à droite) |
| Glisser depuis le bord droit vers la gauche | Afficher aussi le curseur d'opacité |

Le curseur d'opacité vertical disparaît tout seul après quelques secondes. Il fonctionne même quand l'image est figée.

---

## Préparer l'image

Accessible après l'ajout d'une image (**Oui**), avec **Étapes** avant la première analyse, ou à tout moment avec la **bulle ••• › Préparer**.

- **Recadrer** : fais glisser les **coins** pour redimensionner, ou le **cadre** pour le déplacer. Une grille des tiers t'aide à composer.
- **Pivoter ↻** : rotation de 90° (le recadrage suit).
- **Contraste auto** : étire automatiquement les niveaux, du noir au blanc. Idéal pour une photo terne.
- **Noir et blanc** : retire les couleurs.
- **Luminosité** (50–150 %), **Contraste** (50–250 %), **Saturation** (0–200 %).
- **Réinitialiser** : revient à l'image d'origine.

Puis :
- **Analyser** (ou **Refaire l'analyse** si l'image a déjà été analysée) : applique la préparation et lance l'analyse en étapes ;
- **Sans analyse** : applique seulement la préparation ;
- **Annuler** (en haut à gauche) : ferme sans rien changer.

La préparation est enregistrée avec l'image : l'originale est toujours conservée, et tu peux revenir sur tes réglages quand tu veux.

> Augmenter le contraste avant l'analyse donne souvent des étapes plus lisibles, surtout sur les photos un peu ternes.

---

## Dessiner par étapes

L'analyse se fait **directement sur le téléphone**, sans connexion. Pendant le calcul, un rond de chargement s'affiche avec le message « Analyse de l'image en cours… ».

Passe d'une étape à l'autre avec **‹ ›**. Chaque étape affiche un conseil.

| # | Étape | Ce que tu vois | Ce que tu fais |
|---|---|---|---|
| 1 | **Masses** | Les grandes zones sombres, en 2 tons (sombre, très sombre) | Les esquisser très légèrement, sans détail |
| 2 | **Enveloppe** | Rectangle du sujet, axes, repères au tiers, silhouette du sujet en lignes droites, et le rapport hauteur / largeur | Poser les proportions générales |
| 3 | **Grandes formes** | Seulement les grands contours, sans les petits traits | Simplifier en formes géométriques |
| 4 | **Valeurs** | 4 niveaux, du plus foncé au blanc du papier | Placer les ombres et les lumières |
| 5 | **Contours** | Un trait plus précis | Affiner et corriger les proportions |
| 6 | **Détails** | Tous les petits traits | Finitions et textures |
| 7 | **Original** | L'image d'origine | Comparer et renforcer les contrastes |

**Alerte de qualité :** après l'analyse, si la photo manque de contraste ou si le sujet se détache mal du fond, une fenêtre te prévient. **Préparer l'image** ouvre la préparation avec le **Contraste auto** déjà activé : ajuste, puis touche **Refaire l'analyse**.

**Refaire l'analyse :** à tout moment, la chip **Contraste et réanalyse** du panneau des étapes ouvre la préparation. Change le contraste ou le recadrage, puis **Refaire l'analyse** : tu restes sur l'étape où tu étais.

**Options de l'assistant :**
- **Détail (1 à 9)** : plus ou moins de traits pour les étapes Grandes formes, Contours et Détails (et pour le filtre Contours).
- **Photo dessous** (activé par défaut) : la photo reste visible sous chaque étape, pour comprendre ce que montrent les traits. Désactive-le pour ne voir que l'analyse.

> L'analyse fonctionne au mieux quand le sujet se détache bien du fond et que la photo est contrastée. Sur une photo chargée ou terne, recadre au plus près du sujet et active le **Contraste auto** avant d'analyser.

---

## Repères et Figer

Le principal défaut du décalque à la caméra, c'est que **l'image est collée à l'écran, pas à la feuille** : si le téléphone bouge, tout se décale. Les repères règlent ce problème.

1. Place et dimensionne l'image comme tu veux.
2. Touche **Figer** : la position, le zoom et la rotation sont bloqués.
3. Recopie au crayon les **croix des coins** (et celle du centre) sur ta feuille.
4. Si le téléphone bouge, **défige**, réaligne les croix de l'écran sur tes traits, puis refige.

Les repères restent bien visibles quelle que soit l'opacité. Tu peux les masquer avec la chip **Repères**.

---

## Comparer

**Comparer** prend une photo figée de ta feuille et l'affiche en plein écran.

- Fais glisser la **ligne verticale** : à gauche, **ton dessin seul** ; à droite, **ton dessin avec le modèle**.
- **Modèle 100 %** : affiche le modèle sans transparence pour mieux voir les écarts.
- **Fermer** : retour à la caméra en direct.

C'est le meilleur moyen de repérer une erreur de proportion avant de passer aux détails.

---

## Galerie

- **Images** ouvre la galerie.
- **Ajouter** : choisir une nouvelle photo.
- Touche une vignette pour l'ouvrir.
- **×** puis **Supprimer ?** pour effacer une image.

Les **12 dernières images** sont conservées, chacune avec sa préparation. Au-delà, la plus ancienne est supprimée automatiquement. Une image déjà analysée est réanalysée automatiquement quand tu la rouvres.

---

## Réglages d'affichage

| Réglage | Où | Options |
|---|---|---|
| Opacité | Appui long sur l'image : curseur à droite | 0 à 100 % |
| Filtre | Bulle ••• › Filtre | Normal, N&B, Contraste, Inversé, Contours |
| Grille | Chip **Grille** | Aucune, 3×3, 4×4, 6×6 |
| Trait | Chip **Trait** | Couleur des traits dessinés par l'appli (étapes, contours, grille, repères) : noir, rouge, bleu, blanc |
| Repères | Chip **Repères** | Oui / Non |
| Miroir | Bulle ••• › Miroir | Retourne l'image horizontalement |
| Centrer | Bulle ••• › Centrer | Remet l'image au centre, à sa taille d'origine |

Tous ces réglages sont enregistrés et retrouvés au prochain lancement.

> Sur une feuille blanche, préfère le **rouge** ou le **bleu** pour les traits de l'assistant : ils se distinguent mieux de ton crayon. Le **blanc** sert pour les papiers foncés.

---

## Conseils

- **Opacité autour de 40–60 %** : tu vois à la fois le modèle et ton trait.
- Commence **léger** : les premières étapes servent à construire, pas à finir.
- **Fige** l'image dès que le placement te convient, pour éviter de la déplacer en touchant l'écran.
- **Replie le panneau** pendant que tu dessines pour voir toute la feuille.
- Utilise **Comparer** à la fin de chaque étape.

---

## Confidentialité

- Les images restent **uniquement sur ton téléphone**, dans le stockage du navigateur. Rien n'est envoyé sur Internet.
- L'analyse est faite **sur l'appareil**.
- Aucun micro, aucune géolocalisation, aucun compte, aucun suivi.

---

## Limites connues

- **Portrait uniquement** : le mode paysage n'est pas pris en charge.
- **L'image ne suit pas la feuille** : elle est fixée à l'écran. Les repères et le bouton Figer servent à compenser.
- **Lampe** : indisponible sur iPhone, Safari ne permet pas de commander le flash.
- **Stockage** : si tu effaces les données de Safari, ou si l'iPhone manque d'espace, la galerie peut être vidée.
- **Analyse** : elle est approximative sur les photos très chargées ou peu contrastées.
- **Perspective** : si le téléphone n'est pas parallèle à la feuille, le dessin sera déformé.

---

## Dépannage

**La caméra reste noire ou est refusée**
- Vérifie que l'adresse commence par **https://**.
- Dans Safari : **aA › Réglages du site web › Caméra › Autoriser**.
- Dans Brave ou Chrome : **Réglages de l'iPhone › Brave (ou Chrome) › Caméra** doit être activé.
- Ferme complètement l'appli, puis rouvre-la.

**L'écran se met en veille pendant que je dessine**
- Le maintien de l'écran allumé dépend de la version d'iOS. Si besoin, règle **Réglages › Luminosité et affichage › Verrouillage automatique** sur une durée plus longue pendant tes séances.

**L'appli n'a pas pris ma dernière mise à jour**
- Ferme complètement l'appli et rouvre-la. Si ça ne suffit pas, vérifie que le numéro de version a bien été changé dans `sw.js` (voir ci-dessous).

**Mes images ont disparu**
- Le stockage de Safari a sûrement été vidé (nettoyage des données, manque d'espace). Il n'y a pas encore d'export de la galerie.

**Grille, Trait, Repères ou Figer ne font rien**
- Ces réglages s'appliquent à une image : ajoute d'abord une image avec **Images**.

**Le tutoriel ne s'affiche plus**
- Touche la **bulle ••• › Aide**.

---

## Structure du projet

```
calque-ar/
├── index.html             L'appli complète (interface, caméra, analyse)
├── manifest.webmanifest   Nom, icônes et affichage de l'app installée
├── sw.js                  Mise en cache pour le fonctionnement hors ligne
└── icons/
    ├── apple-touch-icon.png   Icône d'écran d'accueil iPhone (180 px)
    ├── icon-192.png
    ├── icon-512.png
    └── maskable-512.png       Icône adaptative (Android)
```

Aucune dépendance, aucune bibliothèque externe : du HTML, du CSS et du JavaScript.
