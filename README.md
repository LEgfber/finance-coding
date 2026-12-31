# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 31/12/2026 à 23:14 (heure de Paris). Derniers cours : 31/12/2026 14:04, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | TotalEnergies | +0,83 % |
| 2 | Legrand | +0,33 % |
| 3 | Sanofi | +0,22 % |
| 4 | Thales | +0,21 % |
| 5 | Orange | +0,09 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Unibail-Rodamco-Westfield | -1,23 % |
| 2 | Accor | -1,18 % |
| 3 | Saint-Gobain | -1,15 % |
| 4 | Kering | -1,12 % |
| 5 | Vinci | -1,07 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 241,33 Md€ |
| 2 | LVMH | 180,28 Md€ |
| 3 | TotalEnergies | 175,21 Md€ |
| 4 | Airbus | 165,29 Md€ |
| 5 | Schneider Electric | 139,69 Md€ |
| 6 | Safran | 135,80 Md€ |
| 7 | Hermès | 124,55 Md€ |
| 8 | Sanofi | 121,02 Md€ |
| 9 | Air Liquide | 117,71 Md€ |
| 10 | BNP Paribas | 105,92 Md€ |

### Rendements du dividende les plus élevés

| # | Société | Rendement |
|---:|---|---:|
| 1 | Crédit Agricole | 10,69 % |
| 2 | Renault | 7,59 % |
| 3 | Carrefour | 7,26 % |
| 4 | Pernod Ricard | 6,98 % |
| 5 | Teleperformance | 6,98 % |
| 6 | BNP Paribas | 6,66 % |
| 7 | Edenred | 5,21 % |
| 8 | Engie | 5,08 % |
| 9 | AXA | 4,73 % |
| 10 | Unibail-Rodamco-Westfield | 4,69 % |

### PER les plus bas (bénéfices positifs)

| # | Société | PER |
|---:|---|---:|
| 1 | Michelin | 3,20 |
| 2 | Orange | 4,26 |
| 3 | Carrefour | 6,21 |
| 4 | Crédit Agricole | 7,68 |
| 5 | Teleperformance | 8,12 |
| 6 | BNP Paribas | 8,45 |
| 7 | Société Générale | 8,69 |
| 8 | Unibail-Rodamco-Westfield | 8,78 |
| 9 | Renault | 8,79 |
| 10 | TotalEnergies | 9,23 |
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
