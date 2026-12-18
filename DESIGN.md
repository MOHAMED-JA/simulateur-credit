# Design : « Banque sobre »

Identité visuelle du simulateur (refonte de décembre 2026). Elle remplace l'ancien dégradé violet-rose-orange.

## Principes
- Un seul accent : **vert sapin** pour les actions (bouton principal, champ actif, curseurs, élément sélectionné).
- L'**encre bleu nuit** porte le texte et le bloc fort (mensualité, résumé de la barre latérale, logo).
- Les couleurs de **données** (capital, intérêts, assurance) ne servent qu'aux graphiques, barres et colonnes du tableau.
- Pas de dégradé, de halo, d'ombre colorée, de tuile d'icône colorée, d'inclinaison 3D ni d'animation en boucle.
- Filets d'un pixel, ombres quasi nulles, rayons de 6 à 14 px.
- Mouvement court (140 à 360 ms) et `ease-out`, uniquement pour informer (apparition, état, retour au toucher).

## Jetons (`:root` dans `index.html`)
| Rôle | Clair | Sombre |
|---|---|---|
| Fond | `#f6f7f9` | `#0c1218` |
| Surface | `#ffffff` | `#121a23` |
| Texte | `#0f1b2d` | `#e8edf3` |
| Texte secondaire | `#5b6676` | `#8d99a8` |
| Accent (`--primary`) | `#0f6e52` | `#4cbf94` |
| Bloc fort (`--kpi-fort`) | `#0f1b2d` | `#1a2736` |
| Capital (`--c-principal`) | `#284b78` | `#7ea6d8` |
| Intérêts (`--c-interet`) | `#c27a1a` | `#e0a347` |
| Assurance (`--c-assur`) | `#7c8fa3` | `#9fb1c4` |

## Typographie
- **Public Sans** pour le latin, de 400 à 800, avec les chiffres tabulaires activés.
- **IBM Plex Sans Arabic** pour l'arabe.
- Titres en 700, avec un interlettrage légèrement négatif.

## Composants
- **Champs** : cases blanches bordées, de 46 px de haut ; un anneau vert apparaît au focus.
- **Boutons** :
  - Le bouton principal est un aplat vert.
  - Tous les boutons secondaires partagent un même style neutre et bordé.
  - L'ambre est réservé à « Réduire le taux ».
- **Icônes** : trait de 2 px, sans pastille de couleur.

La couche finale « Banque sobre : couche finale », en fin de feuille de style, neutralise les styles hérités.

## Cadre et onglet (écran large, 900 px et plus)

- **Cadre** : la barre supérieure et le panneau de navigation sont posés sur un vert sapin profond (`--cadre`, #0d2a21 ; #0b1f18 en sombre). Textes et filets y sont clairs (`--cadre-txt`, `--cadre-ligne`), l'accent devient `--cadre-accent` (#6fd2a6).
- **Feuille** : le contenu (`.page`) est une feuille de la couleur du fond (`--feuille`), arrondie à 20 px, à 12 px du bord.
- **Onglet** : la rubrique en cours est un onglet de la couleur de la feuille, collé à elle par deux coins concaves (`--onglet-r`). Il est tenu par ses deux bords : le bord qui mène part vite (240 ms), l'autre suit (520 ms), ce qui l'étire pendant le trajet.
- **Mise au point** : les blocs qui apparaissent, le changement de scénario et la section atteinte depuis la navigation passent du flou au net (360 à 640 ms).
- Sur téléphone, le tiroir garde le style clair. Le mode « mouvement réduit » coupe flous et étirements.

## Les autres simulateurs

Un seul bloc de renvoi, en bas de page (`.apps`) : titre, ligne d'auteur avec lien LinkedIn, puis une liste encadrée d'une ligne par application (logo 36 px, nom, description sur deux lignes au plus, flèche). Quatre colonnes à partir de 1100 px, une colonne en dessous. Pas d'autre rappel des applications dans le panneau ni dans le pied de page.
