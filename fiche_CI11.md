# Fiche du sujet CI11 — Taux de change et recettes export

- **Question (énoncé) :** prévoir les recettes converties en dirhams.
- **Modèles conseillés :** séries temporelles, régression. **Retenu :** Ridge (algorithme principal, famille régression, algorithmes 1 à 7 du cours), Random Forest en alternative.
- **Sources :** S8 (FMI — données macroéconomiques et de change), S9 (Office des Changes — données marocaines).

## Extraction des données (à faire avant le TP)
1. **Taux de change (FMI — S8) :** aller sur https://data.imf.org/, sélectionner les séries de taux de change du dirham marocain (MAD) face aux principales devises de facturation (EUR, USD), à fréquence annuelle (ou mensuelle/trimestrielle agrégée de façon cohérente).
2. **Recettes d'exportation (Office des Changes — S9) :** aller sur https://www.oc.gov.ma/, extraire les recettes d'exportation du Maroc (en dirhams et/ou en devises convertibles) sur la même période et à la même fréquence.
3. **Période :** 2010 à la dernière année disponible (au moins 9 années ; aligner strictement les dates entre S8 et S9 avant fusion).
4. **Déclarant et flux :** Maroc, flux *Export* (biens et/ou agrégats exportés selon la table retenue).
5. **Enregistrement :** fusionner ou déposer les exports CSV dans `data/raw/` (par exemple `data/raw/ci11_change_recettes_export.csv`). Consigner l'URL exacte, la **date d'extraction** et la **licence / conditions d'utilisation** affichées par chaque plateforme.

Si le téléchargement est volumineux ou soumis à restriction de redistribution, déposer dans `data/raw/` un script ou une notice de téléchargement reproductible.

## Colonnes attendues (jeu préparé pour le notebook)
`periode` (année ou date), `flux`, `devise`, `taux_change_mad`, `recettes_export_devise`, `recettes_export_mad` (cible convertie en dirhams), et éventuelles variables explicatives retardées construites uniquement à partir du passé (`t - 1`, `t - 2`) pour éviter toute fuite d'information.

## Références
- FMI — données macroéconomiques et de change (S8) : https://data.imf.org/
- Office des Changes — données marocaines (S9) : https://www.oc.gov.ma/
- scikit-learn, Ridge : https://scikit-learn.org/stable/modules/linear_model.html#ridge-regression
- Hoerl & Kennard (1970), *Ridge regression: biased estimation for nonorthogonal problems*, Technometrics.
