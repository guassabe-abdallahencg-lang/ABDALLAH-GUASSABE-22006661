# CI11 — Taux de change et recettes export (ENCG Settat, S7 CI, BD & DS)

**Étudiant :** Abdallah Guassabe · **Code Apogée :** 22006661 · **Groupe :** G1 commerce international
**Enseignant :** A. Larhlimi · **Épreuve :** Contrôle continu Partie B (2 h, individuel)

## Question
Un modèle de régression / séries temporelles construit sur l'historique récent des flux et des taux de change prévoit-il mieux les recettes d'exportation converties en dirhams (MAD) que la règle naïve « l'an prochain = cette année » ?

## Données
FMI — données macroéconomiques et de change (https://data.imf.org/) et Office des Changes — données marocaines (https://www.oc.gov.ma/) : recettes d'exportation converties en dirhams et taux de change. Procédure d'extraction : `docs/fiche_CI11.md`. Placer le CSV dans `data/raw/`. Date d'extraction : [à renseigner].

## Exécution
```bash
pip install -r requirements.txt
jupyter notebook notebooks/projet_CI11.ipynb   # ou Google Colab
```
Exécuter les cellules dans l'ordre (graine fixée à 42, chemins relatifs). Les figures sont enregistrées dans `figures/`.

## Contenu du dépôt
`notebooks/projet_CI11.ipynb` · `rapport/rapport.pdf` · `presentation/` (6 diapositives PDF + source) · `video/demonstration.mp4` (ou lien ci-dessous) · `figures/` · `docs/` · `DECLARATION_IA.md` · `requirements.txt`

Lien vidéo (si non déposée) : [à compléter]
