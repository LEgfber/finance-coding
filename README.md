# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 07/12/2026 à 18:22 (heure de Paris). Derniers cours : 07/12/2026 17:39, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Société Générale | +2,87 % |
| 2 | Teleperformance | +2,09 % |
| 3 | Veolia | +1,76 % |
| 4 | Bouygues | +1,72 % |
| 5 | AXA | +1,64 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | STMicroelectronics | -4,90 % |
| 2 | Hermès | -2,50 % |
| 3 | Kering | -2,49 % |
| 4 | Capgemini | -1,41 % |
| 5 | Schneider Electric | -1,41 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 247,72 Md€ |
| 2 | LVMH | 195,76 Md€ |
| 3 | TotalEnergies | 177,35 Md€ |
| 4 | Airbus | 156,61 Md€ |
| 5 | Schneider Electric | 134,01 Md€ |
| 6 | Hermès | 132,69 Md€ |
| 7 | Safran | 127,33 Md€ |
| 8 | Air Liquide | 124,03 Md€ |
| 9 | Sanofi | 118,88 Md€ |
| 10 | BNP Paribas | 103,29 Md€ |

### Rendements du dividende les plus élevés

| # | Société | Rendement |
|---:|---|---:|
| 1 | Crédit Agricole | 10,78 % |
| 2 | Renault | 8,27 % |
| 3 | Carrefour | 7,01 % |
| 4 | BNP Paribas | 6,91 % |
| 5 | Teleperformance | 6,82 % |
| 6 | Pernod Ricard | 6,59 % |
| 7 | Edenred | 5,29 % |
| 8 | Engie | 5,13 % |
| 9 | AXA | 5,00 % |
| 10 | Orange | 4,95 % |

### PER les plus bas (bénéfices positifs)

| # | Société | PER |
|---:|---|---:|
| 1 | Michelin | 3,17 |
| 2 | Orange | 3,79 |
| 3 | Carrefour | 6,48 |
| 4 | Crédit Agricole | 7,70 |
| 5 | Renault | 8,18 |
| 6 | BNP Paribas | 8,24 |
| 7 | Teleperformance | 8,52 |
| 8 | Société Générale | 8,56 |
| 9 | Unibail-Rodamco-Westfield | 8,84 |
| 10 | TotalEnergies | 9,40 |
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
