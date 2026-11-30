# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 30/11/2026 à 10:45 (heure de Paris). Derniers cours : 30/11/2026 10:30, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | STMicroelectronics | +2,95 % |
| 2 | Legrand | +1,85 % |
| 3 | Schneider Electric | +1,75 % |
| 4 | ArcelorMittal | +1,54 % |
| 5 | Engie | +1,12 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Teleperformance | -3,50 % |
| 2 | Hermès | -1,83 % |
| 3 | Kering | -1,77 % |
| 4 | LVMH | -1,28 % |
| 5 | Pernod Ricard | -1,23 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 237,57 Md€ |
| 2 | LVMH | 194,19 Md€ |
| 3 | TotalEnergies | 173,80 Md€ |
| 4 | Airbus | 154,56 Md€ |
| 5 | Hermès | 131,80 Md€ |
| 6 | Schneider Electric | 131,66 Md€ |
| 7 | Safran | 125,64 Md€ |
| 8 | Air Liquide | 122,72 Md€ |
| 9 | Sanofi | 118,44 Md€ |
| 10 | BNP Paribas | 100,91 Md€ |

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
| 1 | Michelin | 3,06 |
| 2 | Orange | 3,80 |
| 3 | Carrefour | 6,43 |
| 4 | Crédit Agricole | 7,54 |
| 5 | Société Générale | 7,90 |
| 6 | BNP Paribas | 8,06 |
| 7 | Teleperformance | 8,39 |
| 8 | Unibail-Rodamco-Westfield | 8,59 |
| 9 | Renault | 8,95 |
| 10 | TotalEnergies | 8,95 |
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
