# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 02/12/2026 à 14:24 (heure de Paris). Derniers cours : 02/12/2026 14:09, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Airbus | +4,96 % |
| 2 | Société Générale | +3,98 % |
| 3 | Bouygues | +2,78 % |
| 4 | Engie | +2,12 % |
| 5 | Crédit Agricole | +2,08 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Stellantis | -2,40 % |
| 2 | Renault | -1,87 % |
| 3 | STMicroelectronics | -1,27 % |
| 4 | Edenred | -0,87 % |
| 5 | Accor | -0,18 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 241,35 Md€ |
| 2 | LVMH | 195,25 Md€ |
| 3 | TotalEnergies | 179,23 Md€ |
| 4 | Airbus | 157,72 Md€ |
| 5 | Schneider Electric | 136,80 Md€ |
| 6 | Hermès | 134,52 Md€ |
| 7 | Safran | 125,60 Md€ |
| 8 | Air Liquide | 122,95 Md€ |
| 9 | Sanofi | 120,76 Md€ |
| 10 | BNP Paribas | 103,74 Md€ |

### Rendements du dividende les plus élevés

| # | Société | Rendement |
|---:|---|---:|
| 1 | Crédit Agricole | 10,90 % |
| 2 | Renault | 7,51 % |
| 3 | BNP Paribas | 7,07 % |
| 4 | Carrefour | 7,05 % |
| 5 | Teleperformance | 7,02 % |
| 6 | Pernod Ricard | 6,82 % |
| 7 | Engie | 5,34 % |
| 8 | Edenred | 5,29 % |
| 9 | AXA | 5,07 % |
| 10 | Orange | 4,89 % |

### PER les plus bas (bénéfices positifs)

| # | Société | PER |
|---:|---|---:|
| 1 | Michelin | 3,07 |
| 2 | Orange | 3,77 |
| 3 | Carrefour | 6,47 |
| 4 | Crédit Agricole | 7,71 |
| 5 | BNP Paribas | 8,15 |
| 6 | Teleperformance | 8,17 |
| 7 | Société Générale | 8,24 |
| 8 | Unibail-Rodamco-Westfield | 8,69 |
| 9 | Renault | 8,79 |
| 10 | TotalEnergies | 9,50 |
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
