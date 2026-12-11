# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 11/12/2026 à 18:51 (heure de Paris). Derniers cours : 11/12/2026 17:39, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Stellantis | +3,61 % |
| 2 | Renault | +2,70 % |
| 3 | Safran | +2,62 % |
| 4 | Accor | +2,58 % |
| 5 | STMicroelectronics | +1,91 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | TotalEnergies | -4,56 % |
| 2 | ArcelorMittal | -2,49 % |
| 3 | Société Générale | -1,95 % |
| 4 | Teleperformance | -1,65 % |
| 5 | BNP Paribas | -1,58 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 245,99 Md€ |
| 2 | LVMH | 190,36 Md€ |
| 3 | TotalEnergies | 166,40 Md€ |
| 4 | Airbus | 159,88 Md€ |
| 5 | Safran | 134,44 Md€ |
| 6 | Schneider Electric | 132,81 Md€ |
| 7 | Hermès | 128,66 Md€ |
| 8 | Sanofi | 118,06 Md€ |
| 9 | Air Liquide | 117,57 Md€ |
| 10 | BNP Paribas | 100,28 Md€ |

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
| 1 | Michelin | 3,13 |
| 2 | Orange | 3,90 |
| 3 | Carrefour | 6,30 |
| 4 | Crédit Agricole | 7,48 |
| 5 | Teleperformance | 7,83 |
| 6 | BNP Paribas | 8,01 |
| 7 | Société Générale | 8,10 |
| 8 | Renault | 8,13 |
| 9 | Unibail-Rodamco-Westfield | 8,77 |
| 10 | TotalEnergies | 8,83 |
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
