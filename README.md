# CI11 : Taux de change et recettes d'exportation

ENCG Settat, S7 Commerce international, module BD & DS

**Étudiant :** Abdallah Guassabe · **Code Apogée :** 22006661 · **Groupe :** G1 commerce international  
**Enseignant :** A. Larhlimi · **Épreuve :** Contrôle continu Partie B (individuel)

## Question

Les variations passées des taux MAD/USD et MAD/EUR améliorent-elles la prévision à un mois des recettes d'exportation en dirhams, par rapport à des références naïves (persistance et saisonnière) ?

## Données

Les données sont **simulées** par le notebook (graine 42) : 132 mois, de 2015-01 à 2025-12, avec des exportations en USD converties en dirhams et les taux MAD/USD et MAD/EUR. Elles ne proviennent ni du FMI ni de l'Office des Changes. Les résultats illustrent la méthode, pas l'économie réelle.

Les sources officielles à utiliser pour refaire l'étude sont indiquées dans [`docs/fiche_CI11.md`](docs/fiche_CI11.md).

## Résultats (test 2025, MAE en milliards de dirhams)

| Méthode | MAE |
|---|---|
| Persistance (t-1) | 0,224 |
| Saisonnière (t-12) | 0,214 |
| Ridge sans change | 0,145 |
| Ridge avec change | 0,157 |
| Forêt aléatoire avec change | 0,250 |

Le Ridge avec change fait mieux que les références naïves (26,4 % d'erreur en moins que la meilleure), mais moins bien que le Ridge sans change.

## Exécution

```bash
pip install -r requirements.txt
jupyter notebook Notebooks/projet_CI11.ipynb   # ou Google Colab
```

Exécuter les cellules dans l'ordre. Les figures sont enregistrées dans `figures/`.

## Contenu du dépôt
`notebooks/projet_CI01.ipynb` · `rapport/rapport.pdf` · `presentation/` (6 diapositives PDF + source) · `video/demonstration.mp4` (ou lien ci-dessous) · `figures/` · `docs/` · `DECLARATION_IA.md` · `requirements.txt`


- Lien vidéo (si non déposée) : [à compléter]
