# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 11/12/2026 à 11:03 (heure de Paris). Derniers cours : 11/12/2026 10:48, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Stellantis | +1,54 % |
| 2 | Danone | +0,75 % |
| 3 | Accor | +0,40 % |
| 4 | Orange | +0,39 % |
| 5 | Carrefour | +0,19 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | TotalEnergies | -4,26 % |
| 2 | ArcelorMittal | -4,01 % |
| 3 | STMicroelectronics | -3,55 % |
| 4 | Schneider Electric | -3,54 % |
| 5 | Société Générale | -3,46 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 242,18 Md€ |
| 2 | LVMH | 187,47 Md€ |
| 3 | TotalEnergies | 166,92 Md€ |
| 4 | Airbus | 155,73 Md€ |
| 5 | Schneider Electric | 129,54 Md€ |
| 6 | Safran | 128,37 Md€ |
| 7 | Hermès | 125,79 Md€ |
| 8 | Air Liquide | 115,70 Md€ |
| 9 | Sanofi | 115,56 Md€ |
| 10 | BNP Paribas | 99,00 Md€ |

### Rendements du dividende les plus élevés

| # | Société | Rendement |
|---:|---|---:|
| 1 | Crédit Agricole | 10,74 % |
| 2 | Renault | 8,45 % |
| 3 | Carrefour | 7,07 % |
| 4 | Teleperformance | 6,83 % |
| 5 | BNP Paribas | 6,82 % |
| 6 | Pernod Ricard | 6,51 % |
| 7 | Edenred | 5,32 % |
| 8 | Engie | 5,15 % |
| 9 | AXA | 4,88 % |
| 10 | Orange | 4,84 % |

### PER les plus bas (bénéfices positifs)

| # | Société | PER |
|---:|---|---:|
| 1 | Michelin | 3,09 |
| 2 | Orange | 3,85 |
| 3 | Carrefour | 6,28 |
| 4 | Crédit Agricole | 7,39 |
| 5 | Teleperformance | 7,49 |
| 6 | BNP Paribas | 7,90 |
| 7 | Renault | 7,91 |
| 8 | Société Générale | 7,97 |
| 9 | Unibail-Rodamco-Westfield | 8,60 |
| 10 | TotalEnergies | 8,86 |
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
