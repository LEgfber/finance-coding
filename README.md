# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 09/12/2026 à 19:02 (heure de Paris). Derniers cours : 09/12/2026 17:39, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Safran | +3,63 % |
| 2 | Airbus | +2,50 % |
| 3 | EssilorLuxottica | +1,76 % |
| 4 | Publicis | +1,63 % |
| 5 | Saint-Gobain | +1,63 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Teleperformance | -3,57 % |
| 2 | Edenred | -1,15 % |
| 3 | Hermès | -0,80 % |
| 4 | Carrefour | -0,80 % |
| 5 | Eurofins Scientific | -0,73 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 247,70 Md€ |
| 2 | LVMH | 194,22 Md€ |
| 3 | TotalEnergies | 176,80 Md€ |
| 4 | Airbus | 159,17 Md€ |
| 5 | Schneider Electric | 135,10 Md€ |
| 6 | Safran | 130,97 Md€ |
| 7 | Hermès | 130,44 Md€ |
| 8 | Air Liquide | 122,74 Md€ |
| 9 | Sanofi | 118,73 Md€ |
| 10 | BNP Paribas | 103,89 Md€ |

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
| 1 | Michelin | 3,21 |
| 2 | Orange | 3,82 |
| 3 | Carrefour | 6,44 |
| 4 | Crédit Agricole | 7,65 |
| 5 | Renault | 8,14 |
| 6 | Teleperformance | 8,21 |
| 7 | BNP Paribas | 8,32 |
| 8 | Société Générale | 8,66 |
| 9 | Unibail-Rodamco-Westfield | 8,74 |
| 10 | TotalEnergies | 9,38 |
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
