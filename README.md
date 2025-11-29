# KinMousse – Analyse prix & promos (Jumia CI)

Mini projet data : scraping (Jumia CI), nettoyage, features, et tableau de bord Power BI
pour suivre prix, remises, marques et produits.

## 🎯 Objectifs

- Construire un **pipeline simple** : *scraping → nettoyage → features → dashboard*.
- **Mesurer** : prix moyen/net, % d’articles en promo, remise moyenne pondérée.
- **Comparer** par marque/segment, visualiser la **distribution des prix** et les **tops promos**.
- Offrir un **drillthrough** fiche-produit (image + lien source cliquable).

> ⚠️ **Usage responsable** : ce projet est à but d’étude/démonstration. Respect des conditions d’utilisation des sites sources. Pas d’usage commercial sans autorisation.

---

## Contenu
- `notebooks/01_scraping_cleaning.ipynb` — scraping + cleaning + features
- `data/matelas_features_clean.csv` — dataset propre (prix, old_price, discount_pct, rating, brand, urls)
- `powerbi/matelas_dashboard.pbix` — rapport Power BI (2 pages, drillthrough produit)
- `exports/` — PDF / images du dashboard

## DAX (mesures clés)
- **Produits** = COUNTROWS(matelas_features_clean)
- **Prix moyen** = AVERAGE(matelas_features_clean[price])
- **Prix net moyen** = AVERAGEX(matelas_features_clean, [price] * (1 - DIVIDE([discount_pct],100)))
- **% articles en promo** = DIVIDE([Nb articles en promo],[Produits])
- **Remise moyenne %** = DIVIDE(AVERAGE(matelas_features_clean[discount_pct]),100)

## Rejouer le notebook
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
