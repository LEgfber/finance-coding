# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 11/12/2026 à 12:50 (heure de Paris). Derniers cours : 11/12/2026 12:35, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Stellantis | +2,37 % |
| 2 | Accor | +1,55 % |
| 3 | Danone | +1,22 % |
| 4 | Orange | +1,00 % |
| 5 | Renault | +0,85 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | TotalEnergies | -3,70 % |
| 2 | ArcelorMittal | -3,02 % |
| 3 | Société Générale | -2,47 % |
| 4 | Schneider Electric | -2,38 % |
| 5 | Air Liquide | -2,21 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 242,76 Md€ |
| 2 | LVMH | 189,11 Md€ |
| 3 | TotalEnergies | 167,91 Md€ |
| 4 | Airbus | 157,48 Md€ |
| 5 | Schneider Electric | 131,10 Md€ |
| 6 | Safran | 130,52 Md€ |
| 7 | Hermès | 127,04 Md€ |
| 8 | Sanofi | 116,55 Md€ |
| 9 | Air Liquide | 116,08 Md€ |
| 10 | BNP Paribas | 99,89 Md€ |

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
| 1 | Michelin | 3,11 |
| 2 | Orange | 3,87 |
| 3 | Carrefour | 6,29 |
| 4 | Crédit Agricole | 7,44 |
| 5 | Teleperformance | 7,92 |
| 6 | BNP Paribas | 7,97 |
| 7 | Renault | 7,99 |
| 8 | Société Générale | 8,06 |
| 9 | Unibail-Rodamco-Westfield | 8,67 |
| 10 | TotalEnergies | 8,91 |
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
