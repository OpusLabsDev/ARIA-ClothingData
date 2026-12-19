# ARIA-ClothingData

Images des vêtements, coiffures, barbes et tatouages du serveur **ARIA RP**, prises avec `aria_photostudio`.

## Adresse
```
https://bubulldev.github.io/ARIA-ClothingData/images/{model}/{collection}/{fichier}.webp
```
- `{model}` : `mp_m_freemode_01` (homme) ou `mp_f_freemode_01` (femme)
- `{collection}` : nom de la collection donné par le jeu (`base`, `mp_m_tuner`…), majuscules comprises

## Noms des fichiers
| Préfixe | Contenu | Exemple |
|---|---|---|
| `D_{composant}_{index}_{texture}` | Vêtement / coiffure | `D_11_4_0.webp` (haut n°4) |
| `P_{prop}_{index}_{texture}` | Accessoire | `P_0_3_0.webp` (chapeau n°3) |
| `O_{overlay}_{index}` | Barbe, sourcils, maquillage… (dossier `overlays/`) | `O_1_4.webp` |
| `T_{nom du tatouage}` | Tatouage (dossier de la collection de tatouages) | `T_mpBeach_Tat_000_F.webp` |

`index` est l'index **dans la collection** (pas l'index global du jeu).

## Contenu
`collections.json` donne le nombre d'images par dossier.

## Ajouter des photos
1. En jeu : `/photostudio` (vêtements), `/photostudio cheveux`, `/photostudio barbier`, `/photostudio tatouages`.
2. Envoyer le dossier `photos` pour le tri et le nettoyage.
3. Copier les dossiers triés dans `images/` puis pousser. GitHub Pages met à jour le site en quelques minutes.
