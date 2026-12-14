# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 14/12/2026 à 11:31 (heure de Paris). Derniers cours : 14/12/2026 11:16, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Teleperformance | +2,29 % |
| 2 | Orange | +2,27 % |
| 3 | Stellantis | +2,19 % |
| 4 | Saint-Gobain | +1,99 % |
| 5 | Société Générale | +1,39 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Safran | -1,04 % |
| 2 | Danone | -0,71 % |
| 3 | Eurofins Scientific | -0,49 % |
| 4 | LVMH | -0,46 % |
| 5 | Thales | -0,40 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 246,39 Md€ |
| 2 | LVMH | 189,48 Md€ |
| 3 | TotalEnergies | 167,34 Md€ |
| 4 | Airbus | 159,96 Md€ |
| 5 | Safran | 133,04 Md€ |
| 6 | Schneider Electric | 132,81 Md€ |
| 7 | Hermès | 128,77 Md€ |
| 8 | Sanofi | 118,36 Md€ |
| 9 | Air Liquide | 117,64 Md€ |
| 10 | BNP Paribas | 100,94 Md€ |

### Rendements du dividende les plus élevés

| # | Société | Rendement |
|---:|---|---:|
| 1 | Crédit Agricole | 10,97 % |
| 2 | Renault | 8,27 % |
| 3 | Teleperformance | 7,27 % |
| 4 | Carrefour | 7,16 % |
| 5 | BNP Paribas | 7,06 % |
| 6 | Pernod Ricard | 6,61 % |
| 7 | Edenred | 5,49 % |
| 8 | Engie | 5,20 % |
| 9 | AXA | 5,01 % |
| 10 | Unibail-Rodamco-Westfield | 4,75 % |

### PER les plus bas (bénéfices positifs)

| # | Société | PER |
|---:|---|---:|
| 1 | Michelin | 3,16 |
| 2 | Orange | 3,99 |
| 3 | Carrefour | 6,35 |
| 4 | Crédit Agricole | 7,49 |
| 5 | Teleperformance | 8,01 |
| 6 | BNP Paribas | 8,06 |
| 7 | Société Générale | 8,21 |
| 8 | Renault | 8,22 |
| 9 | Unibail-Rodamco-Westfield | 8,84 |
| 10 | TotalEnergies | 8,88 |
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
