# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 10/12/2026 à 19:11 (heure de Paris). Derniers cours : 10/12/2026 17:39, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Thales | +2,18 % |
| 2 | Orange | +0,52 % |
| 3 | Bureau Veritas | +0,09 % |
| 4 | Safran | +0,03 % |
| 5 | Stellantis | -0,02 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Teleperformance | -4,40 % |
| 2 | Capgemini | -3,46 % |
| 3 | Air Liquide | -3,29 % |
| 4 | Publicis | -3,21 % |
| 5 | Dassault Systèmes | -3,19 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 244,12 Md€ |
| 2 | LVMH | 189,73 Md€ |
| 3 | TotalEnergies | 174,35 Md€ |
| 4 | Airbus | 158,74 Md€ |
| 5 | Schneider Electric | 134,30 Md€ |
| 6 | Safran | 131,01 Md€ |
| 7 | Hermès | 129,13 Md€ |
| 8 | Air Liquide | 118,70 Md€ |
| 9 | Sanofi | 116,82 Md€ |
| 10 | BNP Paribas | 101,90 Md€ |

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
| 1 | Michelin | 3,12 |
| 2 | Orange | 3,82 |
| 3 | Carrefour | 6,32 |
| 4 | Crédit Agricole | 7,63 |
| 5 | Renault | 7,94 |
| 6 | BNP Paribas | 8,06 |
| 7 | Société Générale | 8,18 |
| 8 | Teleperformance | 8,25 |
| 9 | Unibail-Rodamco-Westfield | 8,65 |
| 10 | TotalEnergies | 9,25 |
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
