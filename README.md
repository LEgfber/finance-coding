# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 29/12/2026 à 17:37 (heure de Paris). Derniers cours : 29/12/2026 17:22, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Teleperformance | +1,42 % |
| 2 | Capgemini | +1,11 % |
| 3 | TotalEnergies | +1,10 % |
| 4 | BNP Paribas | +0,79 % |
| 5 | Crédit Agricole | +0,76 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Danone | -1,37 % |
| 2 | Kering | -1,16 % |
| 3 | EssilorLuxottica | -1,13 % |
| 4 | L'Oréal | -1,00 % |
| 5 | Accor | -0,84 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 240,98 Md€ |
| 2 | LVMH | 183,08 Md€ |
| 3 | TotalEnergies | 175,40 Md€ |
| 4 | Airbus | 164,81 Md€ |
| 5 | Schneider Electric | 139,66 Md€ |
| 6 | Safran | 136,47 Md€ |
| 7 | Hermès | 126,06 Md€ |
| 8 | Sanofi | 121,23 Md€ |
| 9 | Air Liquide | 118,10 Md€ |
| 10 | BNP Paribas | 106,55 Md€ |

### Rendements du dividende les plus élevés

| # | Société | Rendement |
|---:|---|---:|
| 1 | Crédit Agricole | 10,76 % |
| 2 | Renault | 7,64 % |
| 3 | Carrefour | 7,30 % |
| 4 | Teleperformance | 7,08 % |
| 5 | Pernod Ricard | 6,96 % |
| 6 | BNP Paribas | 6,70 % |
| 7 | Edenred | 5,20 % |
| 8 | Engie | 5,04 % |
| 9 | AXA | 4,74 % |
| 10 | Unibail-Rodamco-Westfield | 4,66 % |

### PER les plus bas (bénéfices positifs)

| # | Société | PER |
|---:|---|---:|
| 1 | Michelin | 3,21 |
| 2 | Orange | 4,25 |
| 3 | Carrefour | 6,19 |
| 4 | Crédit Agricole | 7,73 |
| 5 | Teleperformance | 8,14 |
| 6 | BNP Paribas | 8,51 |
| 7 | Société Générale | 8,71 |
| 8 | Renault | 8,85 |
| 9 | Unibail-Rodamco-Westfield | 8,94 |
| 10 | TotalEnergies | 9,24 |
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
