# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 09/12/2026 à 15:06 (heure de Paris). Derniers cours : 09/12/2026 14:51, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Safran | +1,96 % |
| 2 | Publicis | +1,59 % |
| 3 | EssilorLuxottica | +1,26 % |
| 4 | Schneider Electric | +1,21 % |
| 5 | Danone | +1,09 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Teleperformance | -2,61 % |
| 2 | Sanofi | -1,36 % |
| 3 | Carrefour | -1,27 % |
| 4 | Renault | -0,73 % |
| 5 | STMicroelectronics | -0,67 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 247,43 Md€ |
| 2 | LVMH | 195,64 Md€ |
| 3 | TotalEnergies | 176,19 Md€ |
| 4 | Airbus | 156,88 Md€ |
| 5 | Schneider Electric | 134,92 Md€ |
| 6 | Hermès | 131,54 Md€ |
| 7 | Safran | 128,86 Md€ |
| 8 | Air Liquide | 123,12 Md€ |
| 9 | Sanofi | 117,05 Md€ |
| 10 | BNP Paribas | 103,68 Md€ |

### Rendements du dividende les plus élevés

| # | Société | Rendement |
|---:|---|---:|
| 1 | Crédit Agricole | 10,66 % |
| 2 | Renault | 8,22 % |
| 3 | Carrefour | 6,96 % |
| 4 | BNP Paribas | 6,85 % |
| 5 | Teleperformance | 6,68 % |
| 6 | Pernod Ricard | 6,52 % |
| 7 | Edenred | 5,28 % |
| 8 | Engie | 5,09 % |
| 9 | AXA | 4,92 % |
| 10 | Orange | 4,88 % |

### PER les plus bas (bénéfices positifs)

| # | Société | PER |
|---:|---|---:|
| 1 | Michelin | 3,19 |
| 2 | Orange | 3,81 |
| 3 | Carrefour | 6,41 |
| 4 | Crédit Agricole | 7,58 |
| 5 | Renault | 8,12 |
| 6 | Teleperformance | 8,30 |
| 7 | BNP Paribas | 8,31 |
| 8 | Société Générale | 8,56 |
| 9 | Unibail-Rodamco-Westfield | 8,72 |
| 10 | TotalEnergies | 9,35 |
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
