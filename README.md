# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 17/12/2026 à 16:10 (heure de Paris). Derniers cours : 17/12/2026 15:55, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | STMicroelectronics | +7,66 % |
| 2 | Legrand | +4,37 % |
| 3 | Schneider Electric | +3,75 % |
| 4 | Société Générale | +2,97 % |
| 5 | Capgemini | +2,08 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Pernod Ricard | -2,10 % |
| 2 | L'Oréal | -1,86 % |
| 3 | Carrefour | -1,77 % |
| 4 | EssilorLuxottica | -1,31 % |
| 5 | Danone | -1,14 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 237,81 Md€ |
| 2 | LVMH | 177,68 Md€ |
| 3 | TotalEnergies | 163,77 Md€ |
| 4 | Airbus | 154,34 Md€ |
| 5 | Schneider Electric | 134,80 Md€ |
| 6 | Safran | 127,79 Md€ |
| 7 | Hermès | 122,04 Md€ |
| 8 | Sanofi | 115,91 Md€ |
| 9 | Air Liquide | 114,77 Md€ |
| 10 | BNP Paribas | 99,10 Md€ |

### Rendements du dividende les plus élevés

| # | Société | Rendement |
|---:|---|---:|
| 1 | Crédit Agricole | 11,22 % |
| 2 | Renault | 8,00 % |
| 3 | Teleperformance | 7,32 % |
| 4 | Carrefour | 7,23 % |
| 5 | BNP Paribas | 7,17 % |
| 6 | Pernod Ricard | 6,64 % |
| 7 | Edenred | 5,43 % |
| 8 | Engie | 5,15 % |
| 9 | AXA | 5,04 % |
| 10 | TotalEnergies | 4,87 % |

### PER les plus bas (bénéfices positifs)

| # | Société | PER |
|---:|---|---:|
| 1 | Michelin | 3,09 |
| 2 | Orange | 4,10 |
| 3 | Carrefour | 6,14 |
| 4 | Crédit Agricole | 7,33 |
| 5 | Teleperformance | 7,73 |
| 6 | BNP Paribas | 7,98 |
| 7 | Société Générale | 8,13 |
| 8 | Renault | 8,37 |
| 9 | TotalEnergies | 8,71 |
| 10 | Unibail-Rodamco-Westfield | 8,74 |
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
