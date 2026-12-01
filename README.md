# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 01/12/2026 à 11:54 (heure de Paris). Derniers cours : 01/12/2026 11:39, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | STMicroelectronics | +2,04 % |
| 2 | ArcelorMittal | +2,04 % |
| 3 | Engie | +1,78 % |
| 4 | Société Générale | +1,67 % |
| 5 | Schneider Electric | +1,51 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Renault | -1,81 % |
| 2 | Hermès | -1,34 % |
| 3 | EssilorLuxottica | -1,25 % |
| 4 | Stellantis | -1,12 % |
| 5 | Kering | -0,53 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 237,57 Md€ |
| 2 | LVMH | 192,35 Md€ |
| 3 | TotalEnergies | 175,18 Md€ |
| 4 | Airbus | 153,71 Md€ |
| 5 | Schneider Electric | 134,42 Md€ |
| 6 | Hermès | 130,96 Md€ |
| 7 | Safran | 125,81 Md€ |
| 8 | Air Liquide | 122,62 Md€ |
| 9 | Sanofi | 118,52 Md€ |
| 10 | BNP Paribas | 101,50 Md€ |

### Rendements du dividende les plus élevés

| # | Société | Rendement |
|---:|---|---:|
| 1 | Crédit Agricole | 10,88 % |
| 2 | Renault | 7,51 % |
| 3 | BNP Paribas | 7,03 % |
| 4 | Carrefour | 7,01 % |
| 5 | Pernod Ricard | 6,74 % |
| 6 | Teleperformance | 6,55 % |
| 7 | Engie | 5,40 % |
| 8 | Edenred | 5,28 % |
| 9 | AXA | 5,06 % |
| 10 | Bouygues | 4,87 % |

### PER les plus bas (bénéfices positifs)

| # | Société | PER |
|---:|---|---:|
| 1 | Michelin | 3,05 |
| 2 | Orange | 3,71 |
| 3 | Carrefour | 6,42 |
| 4 | Crédit Agricole | 7,55 |
| 5 | Teleperformance | 7,56 |
| 6 | Société Générale | 8,05 |
| 7 | BNP Paribas | 8,10 |
| 8 | Unibail-Rodamco-Westfield | 8,61 |
| 9 | Renault | 8,79 |
| 10 | TotalEnergies | 9,28 |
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
