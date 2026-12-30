# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 30/12/2026 à 23:12 (heure de Paris). Derniers cours : 30/12/2026 17:39, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Capgemini | +0,76 % |
| 2 | Dassault Systèmes | +0,63 % |
| 3 | Accor | +0,62 % |
| 4 | EssilorLuxottica | +0,61 % |
| 5 | Carrefour | +0,53 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Kering | -2,08 % |
| 2 | Unibail-Rodamco-Westfield | -0,60 % |
| 3 | Stellantis | -0,46 % |
| 4 | LVMH | -0,42 % |
| 5 | Schneider Electric | -0,40 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 241,86 Md€ |
| 2 | LVMH | 181,90 Md€ |
| 3 | TotalEnergies | 175,73 Md€ |
| 4 | Airbus | 165,36 Md€ |
| 5 | Schneider Electric | 139,57 Md€ |
| 6 | Safran | 136,63 Md€ |
| 7 | Hermès | 125,28 Md€ |
| 8 | Sanofi | 120,75 Md€ |
| 9 | Air Liquide | 118,09 Md€ |
| 10 | BNP Paribas | 106,34 Md€ |

### Rendements du dividende les plus élevés

| # | Société | Rendement |
|---:|---|---:|
| 1 | Crédit Agricole | 10,70 % |
| 2 | Renault | 7,64 % |
| 3 | Carrefour | 7,30 % |
| 4 | Teleperformance | 7,08 % |
| 5 | Pernod Ricard | 7,01 % |
| 6 | BNP Paribas | 6,67 % |
| 7 | Edenred | 5,19 % |
| 8 | Engie | 5,04 % |
| 9 | AXA | 4,74 % |
| 10 | Unibail-Rodamco-Westfield | 4,66 % |

### PER les plus bas (bénéfices positifs)

| # | Société | PER |
|---:|---|---:|
| 1 | Michelin | 3,21 |
| 2 | Orange | 4,25 |
| 3 | Carrefour | 6,21 |
| 4 | Crédit Agricole | 7,68 |
| 5 | Teleperformance | 8,15 |
| 6 | BNP Paribas | 8,49 |
| 7 | Société Générale | 8,75 |
| 8 | Renault | 8,87 |
| 9 | Unibail-Rodamco-Westfield | 8,89 |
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
