# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 10/12/2026 à 11:20 (heure de Paris). Derniers cours : 10/12/2026 11:05, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Thales | +0,94 % |
| 2 | Orange | +0,94 % |
| 3 | Engie | +0,84 % |
| 4 | Hermès | +0,76 % |
| 5 | Legrand | +0,56 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Capgemini | -2,57 % |
| 2 | Dassault Systèmes | -2,46 % |
| 3 | Teleperformance | -2,43 % |
| 4 | Stellantis | -2,39 % |
| 5 | Air Liquide | -1,89 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 247,03 Md€ |
| 2 | LVMH | 193,48 Md€ |
| 3 | TotalEnergies | 175,27 Md€ |
| 4 | Airbus | 159,72 Md€ |
| 5 | Schneider Electric | 135,71 Md€ |
| 6 | Safran | 131,57 Md€ |
| 7 | Hermès | 131,43 Md€ |
| 8 | Air Liquide | 120,42 Md€ |
| 9 | Sanofi | 117,62 Md€ |
| 10 | BNP Paribas | 103,34 Md€ |

### Rendements du dividende les plus élevés

| # | Société | Rendement |
|---:|---|---:|
| 1 | Crédit Agricole | 10,77 % |
| 2 | Renault | 8,41 % |
| 3 | Carrefour | 7,01 % |
| 4 | BNP Paribas | 6,88 % |
| 5 | Teleperformance | 6,59 % |
| 6 | Pernod Ricard | 6,52 % |
| 7 | Edenred | 5,26 % |
| 8 | Engie | 5,15 % |
| 9 | AXA | 4,88 % |
| 10 | Orange | 4,85 % |

### PER les plus bas (bénéfices positifs)

| # | Société | PER |
|---:|---|---:|
| 1 | Michelin | 3,15 |
| 2 | Orange | 3,83 |
| 3 | Carrefour | 6,36 |
| 4 | Crédit Agricole | 7,67 |
| 5 | Renault | 7,92 |
| 6 | BNP Paribas | 8,17 |
| 7 | Société Générale | 8,27 |
| 8 | Teleperformance | 8,42 |
| 9 | Unibail-Rodamco-Westfield | 8,68 |
| 10 | TotalEnergies | 9,30 |
<!-- CLASSEMENT:FIN -->

## Tri d'un fichier CSV

```bash
python main.py exemple.csv --par rendement --top 3
python main.py exemple.csv --par per --croissant --min 5 --max 20
```

| Option | Rôle |
|---|---|
| `--par` | critère : `variation`, `capitalisation`, `per`, `rendement` |
| `--croissant` | du plus petit au plus grand (par défaut : du plus grand au plus petit) |
| `--min`, `--max` | ne garde que les actions dans cet intervalle |
| `--top N` | n'affiche que les N premières |

Une valeur absente s'affiche « — » et reste toujours en fin de liste.

## Données

Un fichier CSV avec les colonnes `nom,secteur,variation,capitalisation,per,rendement`. Le fichier `exemple.csv` contient des sociétés **fictives**, seulement pour essayer l'outil.

## Tests

```bash
python test_tri.py
```

Pour lancer le classement en direct sur ton ordinateur :

```bash
pip install -r requirements.txt
python classement.py
```

## Avertissement

Outil d'information uniquement, ce n'est pas un conseil d'achat ou de vente.

## Droits

© LEgfber. Tous droits réservés. Aucune licence n'est accordée : le code peut être lu, mais pas copié, modifié ni réutilisé sans autorisation écrite.
