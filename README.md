# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 04/12/2026 à 10:34 (heure de Paris). Derniers cours : 04/12/2026 10:19, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Teleperformance | +3,17 % |
| 2 | Capgemini | +2,77 % |
| 3 | Pernod Ricard | +1,69 % |
| 4 | L'Oréal | +1,56 % |
| 5 | Danone | +1,46 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | STMicroelectronics | -4,01 % |
| 2 | Stellantis | -3,29 % |
| 3 | Schneider Electric | -3,01 % |
| 4 | Legrand | -2,85 % |
| 5 | Renault | -1,65 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 247,64 Md€ |
| 2 | LVMH | 195,57 Md€ |
| 3 | TotalEnergies | 177,67 Md€ |
| 4 | Airbus | 159,84 Md€ |
| 5 | Hermès | 135,93 Md€ |
| 6 | Schneider Electric | 135,60 Md€ |
| 7 | Safran | 130,31 Md€ |
| 8 | Air Liquide | 124,69 Md€ |
| 9 | Sanofi | 120,66 Md€ |
| 10 | BNP Paribas | 102,31 Md€ |

### Rendements du dividende les plus élevés

| # | Société | Rendement |
|---:|---|---:|
| 1 | Crédit Agricole | 10,66 % |
| 2 | Renault | 7,91 % |
| 3 | Carrefour | 6,98 % |
| 4 | Teleperformance | 6,92 % |
| 5 | BNP Paribas | 6,84 % |
| 6 | Pernod Ricard | 6,65 % |
| 7 | Edenred | 5,30 % |
| 8 | Engie | 5,13 % |
| 9 | AXA | 4,94 % |
| 10 | Orange | 4,92 % |

### PER les plus bas (bénéfices positifs)

| # | Société | PER |
|---:|---|---:|
| 1 | Michelin | 3,14 |
| 2 | Orange | 3,71 |
| 3 | Carrefour | 6,37 |
| 4 | Crédit Agricole | 7,62 |
| 5 | Renault | 8,02 |
| 6 | BNP Paribas | 8,09 |
| 7 | Teleperformance | 8,16 |
| 8 | Société Générale | 8,44 |
| 9 | Unibail-Rodamco-Westfield | 8,82 |
| 10 | TotalEnergies | 9,42 |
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
