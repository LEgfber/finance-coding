# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 03/12/2026 à 11:57 (heure de Paris). Derniers cours : 03/12/2026 11:42, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Thales | +3,73 % |
| 2 | Safran | +2,11 % |
| 3 | Legrand | +1,46 % |
| 4 | LVMH | +1,34 % |
| 5 | Michelin | +1,24 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Stellantis | -5,70 % |
| 2 | Vinci | -1,91 % |
| 3 | Dassault Systèmes | -1,72 % |
| 4 | Renault | -1,51 % |
| 5 | Carrefour | -1,19 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 245,19 Md€ |
| 2 | LVMH | 196,62 Md€ |
| 3 | TotalEnergies | 178,96 Md€ |
| 4 | Airbus | 160,16 Md€ |
| 5 | Schneider Electric | 137,42 Md€ |
| 6 | Hermès | 135,57 Md€ |
| 7 | Safran | 130,02 Md€ |
| 8 | Air Liquide | 123,99 Md€ |
| 9 | Sanofi | 122,46 Md€ |
| 10 | BNP Paribas | 102,29 Md€ |

### Rendements du dividende les plus élevés

| # | Société | Rendement |
|---:|---|---:|
| 1 | Crédit Agricole | 10,66 % |
| 2 | Renault | 7,91 % |
| 3 | Carrefour | 6,98 % |
| 4 | Teleperformance | 6,92 % |
| 5 | BNP Paribas | 6,84 % |
| 6 | Pernod Ricard | 6,65 % |
| 7 | Edenred | 5,30 % |
| 8 | Engie | 5,13 % |
| 9 | AXA | 4,94 % |
| 10 | Orange | 4,92 % |

### PER les plus bas (bénéfices positifs)

| # | Société | PER |
|---:|---|---:|
| 1 | Michelin | 3,12 |
| 2 | Orange | 3,74 |
| 3 | Carrefour | 6,39 |
| 4 | Crédit Agricole | 7,63 |
| 5 | Teleperformance | 8,15 |
| 6 | BNP Paribas | 8,17 |
| 7 | Société Générale | 8,36 |
| 8 | Renault | 8,38 |
| 9 | Unibail-Rodamco-Westfield | 8,78 |
| 10 | TotalEnergies | 9,49 |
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
