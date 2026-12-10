# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 10/12/2026 à 13:52 (heure de Paris). Derniers cours : 10/12/2026 13:37, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Orange | +1,29 % |
| 2 | Thales | +1,16 % |
| 3 | Safran | +0,85 % |
| 4 | Bureau Veritas | +0,68 % |
| 5 | Legrand | +0,49 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Capgemini | -2,88 % |
| 2 | Dassault Systèmes | -2,85 % |
| 3 | Teleperformance | -2,73 % |
| 4 | Stellantis | -2,00 % |
| 5 | Michelin | -1,98 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 246,90 Md€ |
| 2 | LVMH | 191,91 Md€ |
| 3 | TotalEnergies | 175,60 Md€ |
| 4 | Airbus | 159,45 Md€ |
| 5 | Schneider Electric | 135,74 Md€ |
| 6 | Safran | 132,09 Md€ |
| 7 | Hermès | 130,81 Md€ |
| 8 | Air Liquide | 120,33 Md€ |
| 9 | Sanofi | 117,65 Md€ |
| 10 | BNP Paribas | 102,87 Md€ |

### Rendements du dividende les plus élevés

| # | Société | Rendement |
|---:|---|---:|
| 1 | Crédit Agricole | 10,77 % |
| 2 | Renault | 8,41 % |
| 3 | Carrefour | 7,01 % |
| 4 | BNP Paribas | 6,88 % |
| 5 | Teleperformance | 6,59 % |
| 6 | Pernod Ricard | 6,52 % |
| 7 | Edenred | 5,26 % |
| 8 | Engie | 5,15 % |
| 9 | AXA | 4,88 % |
| 10 | Orange | 4,85 % |

### PER les plus bas (bénéfices positifs)

| # | Société | PER |
|---:|---|---:|
| 1 | Michelin | 3,14 |
| 2 | Orange | 3,85 |
| 3 | Carrefour | 6,35 |
| 4 | Crédit Agricole | 7,65 |
| 5 | Renault | 7,90 |
| 6 | BNP Paribas | 8,13 |
| 7 | Société Générale | 8,25 |
| 8 | Teleperformance | 8,40 |
| 9 | Unibail-Rodamco-Westfield | 8,67 |
| 10 | TotalEnergies | 9,32 |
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
