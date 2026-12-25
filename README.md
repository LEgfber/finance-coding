# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 25/12/2026 à 16:48 (heure de Paris). Derniers cours : 24/12/2026 14:04, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Renault | +2,06 % |
| 2 | Stellantis | +1,45 % |
| 3 | Accor | +1,35 % |
| 4 | STMicroelectronics | +1,32 % |
| 5 | Hermès | +1,13 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | TotalEnergies | -0,18 % |
| 2 | Airbus | -0,07 % |
| 3 | Thales | -0,04 % |
| 4 | Eurofins Scientific | 0,00 % |
| 5 | Schneider Electric | 0,00 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 243,19 Md€ |
| 2 | LVMH | 183,10 Md€ |
| 3 | TotalEnergies | 172,01 Md€ |
| 4 | Airbus | 165,88 Md€ |
| 5 | Schneider Electric | 138,57 Md€ |
| 6 | Safran | 137,23 Md€ |
| 7 | Hermès | 125,96 Md€ |
| 8 | Sanofi | 121,04 Md€ |
| 9 | Air Liquide | 117,81 Md€ |
| 10 | BNP Paribas | 104,68 Md€ |

### Rendements du dividende les plus élevés

| # | Société | Rendement |
|---:|---|---:|
| 1 | Crédit Agricole | 10,81 % |
| 2 | Renault | 7,53 % |
| 3 | Carrefour | 7,25 % |
| 4 | Teleperformance | 7,12 % |
| 5 | Pernod Ricard | 6,90 % |
| 6 | BNP Paribas | 6,76 % |
| 7 | Edenred | 5,21 % |
| 8 | Engie | 5,07 % |
| 9 | AXA | 4,76 % |
| 10 | Unibail-Rodamco-Westfield | 4,68 % |

### PER les plus bas (bénéfices positifs)

| # | Société | PER |
|---:|---|---:|
| 1 | Michelin | 3,24 |
| 2 | Orange | 4,21 |
| 3 | Carrefour | 6,22 |
| 4 | Crédit Agricole | 7,59 |
| 5 | Teleperformance | 7,98 |
| 6 | BNP Paribas | 8,36 |
| 7 | Société Générale | 8,59 |
| 8 | Unibail-Rodamco-Westfield | 8,90 |
| 9 | Renault | 8,93 |
| 10 | TotalEnergies | 9,05 |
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
