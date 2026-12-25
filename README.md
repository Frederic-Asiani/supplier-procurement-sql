![Supplier & procurement analytics — Freddy Asiani](docs/banner.svg)

# Performance fournisseurs & achats

**Comment distinguer les retards, les réceptions partielles et les engagements d'achat encore ouverts ?**

[Portfolio Studio 2027](https://frederic-asiani.github.io/index.html) · [Code SQL](analyses.sql) · [Résultats](resultats_valides.json) · [Profil GitHub](https://github.com/Frederic-Asiani) · [Travaux sélectionnés](https://frederic-asiani.github.io/index.html#selection)

> Étude de démonstration : toutes les données et tous les résultats ci-dessous sont synthétiques, sans affiliation à une institution réelle.

| 8 | 509 | 59,72 % |
| :---: | :---: | :---: |
| fournisseurs fictifs | lignes de commande | lignes intégralement livrées |

## Résultat et décision

304 lignes sur 509 sont intégralement livrées (59,72 %). Le service en quantité et le taux de lignes complètes mesurent deux choses différentes ; il faut les lire séparément.

## Approche analytique

CTE, LEFT JOIN, agrégations, JULIANDAY, gestion des réceptions partielles.

- [Schéma relationnel](schema.sql) : grain et intégrité des tables.
- [Requêtes SQL](analyses.sql) : 6 analyses métier exécutées.
- [Résultats calculés](resultats_valides.json) : éléments contrôlables et reproductibles.
- [Données CSV](data/) et [base SQLite](demo.sqlite) : réutilisation pédagogique.

## Reproduire

```bash
git clone https://github.com/Frederic-Asiani/supplier-procurement-sql.git
cd supplier-procurement-sql
sqlite3 demo.sqlite < analyses.sql
```

## English summary

Supplier service levels, delivery delays, open purchasing commitments and concentration. This is a reproducible educational case built with synthetic data. Results are not claims about actual client performance. 6 queries, schema, CSV exports and computed results are included.

<details><summary>Documentation technique d'origine / Original technical notes</summary>

# Performance des fournisseurs et approvisionnement

Étude SQL de pilotage des commandes d’achat d’un distributeur fictif : taux de service, livraisons en retard, volumes reçus, reste à livrer, concentration fournisseurs et fiabilité des commandes.

> **Projet de démonstration exécuté** : données entièrement **synthétiques**, aucun client ou commerce réel n'a fourni de données. Aucune réalisation client ni résultat en production n'est revendiqué.

## Livrables

- `demo.sqlite` : base SQLite fonctionnelle avec intégrité référentielle
- `schema.sql` : création des tables
- `analyses.sql` : 6 analyses métier exécutées
- `data/*.csv` : export intégral des tables
- `resultats_valides.json` : extraits reproduits des requêtes

## Utilisation

```bash
python -m sqlite3 demo.sqlite '.tables'
# Ouvrir demo.sqlite dans DB Browser for SQLite, puis exécuter analyses.sql
```

## Grain et taille
- `fournisseurs` : 8 lignes
- `produits` : 80 lignes
- `commandes` : 180 lignes
- `lignes_commande` : 509 lignes
- `livraisons` : 461 lignes

## Intérêt métier

Étude SQL de pilotage des commandes d’achat d’un distributeur fictif : taux de service, livraisons en retard, volumes reçus, reste à livrer, concentration fournisseurs et fiabilité des commandes.

## Indicateurs

Taux de service, Retards fournisseurs, Achats, Commandes ouvertes, Réception

Ce cas peut servir de base à un reporting Power BI ou Tableau après import des CSV.


</details>

---
**Freddy Asiani** · Finance & politiques publiques · [LinkedIn](https://www.linkedin.com/in/freddy-asiani/) · [Portfolio](https://frederic-asiani.github.io/index.html)
