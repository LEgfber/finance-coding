# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 30/12/2026 à 17:15 (heure de Paris). Derniers cours : 30/12/2026 17:00, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Capgemini | +1,11 % |
| 2 | Accor | +0,62 % |
| 3 | EssilorLuxottica | +0,57 % |
| 4 | L'Oréal | +0,52 % |
| 5 | Dassault Systèmes | +0,50 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Kering | -1,94 % |
| 2 | Schneider Electric | -0,55 % |
| 3 | Edenred | -0,47 % |
| 4 | Stellantis | -0,41 % |
| 5 | Safran | -0,39 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 242,02 Md€ |
| 2 | LVMH | 182,27 Md€ |
| 3 | TotalEnergies | 175,90 Md€ |
| 4 | Airbus | 165,09 Md€ |
| 5 | Schneider Electric | 139,37 Md€ |
| 6 | Safran | 136,30 Md€ |
| 7 | Hermès | 125,49 Md€ |
| 8 | Sanofi | 120,82 Md€ |
| 9 | Air Liquide | 118,09 Md€ |
| 10 | BNP Paribas | 106,38 Md€ |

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
| 2 | Orange | 4,26 |
| 3 | Carrefour | 6,20 |
| 4 | Crédit Agricole | 7,69 |
| 5 | Teleperformance | 8,16 |
| 6 | BNP Paribas | 8,49 |
| 7 | Société Générale | 8,73 |
| 8 | Renault | 8,86 |
| 9 | Unibail-Rodamco-Westfield | 8,92 |
| 10 | TotalEnergies | 9,26 |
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
