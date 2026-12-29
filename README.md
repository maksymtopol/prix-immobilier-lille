# Où acheter le plus de m² avec 200 000 € dans la métropole lilloise ?

Analyse des ventes immobilières de 2025 dans 10 villes de la métropole lilloise, avec Python, pandas et matplotlib.

## Résultats

![Maisons : surface achetable avec 200 000 €](images/maisons.png)

![Appartements : surface achetable avec 200 000 €](images/appartements.png)

- **Maisons :** avec 200 000 €, on peut acheter environ 144 m² à Roubaix contre 49 m² à Marcq-en-Barœul, soit presque 3 fois plus.
- **Appartements :** avec 200 000 €, on peut acheter environ 112 m² à Tourcoing contre 54 m² à Lille, soit environ 2 fois plus.
- **À Lille :** le m² d'un appartement coûte environ 1,3 fois plus cher que celui d'une maison (3 706 € contre 2 795 €).

Les villes sont comparées avec le prix médian au m², car la médiane résiste mieux aux prix extrêmes que la moyenne.

![Distribution des prix au m²](images/distribution.png)

## Nettoyage des données

| Étape                                                     | Lignes restantes |
| --------------------------------------------------------- | ---------------- |
| Fichier d'origine (département du Nord)                   | 106 217          |
| Maisons et appartements seulement                         | 40 243           |
| Ventes classiques seulement                               | 39 831           |
| Prix et surface renseignés                                | 39 756           |
| Sans doublons                                             | 36 210           |
| Une vente = un seul logement                              | 31 247           |
| Prix entre 500 et 10 000 €/m² et surface d'au moins 12 m² | 30 533           |
| 10 villes choisies                                        | 8 565            |

Quand plusieurs logements sont vendus ensemble, le fichier répète le prix total sur chaque ligne. Ces ventes ont été retirées, car le prix de chaque logement est inconnu.

## Limites

- L'état du logement et le quartier ne sont pas pris en compte.
- Le prix peut inclure un terrain ou un garage.
- L'analyse porte uniquement sur l'année 2025.

## Source

[Demandes de valeurs foncières géolocalisées (DVF)](https://www.data.gouv.fr/datasets/demandes-de-valeurs-foncieres-geolocalisees), data.gouv.fr
