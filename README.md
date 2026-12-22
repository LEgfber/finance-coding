# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 22/12/2026 à 16:56 (heure de Paris). Derniers cours : 22/12/2026 16:41, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Bouygues | +1,96 % |
| 2 | AXA | +1,84 % |
| 3 | Stellantis | +1,80 % |
| 4 | TotalEnergies | +1,76 % |
| 5 | Veolia | +1,59 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | STMicroelectronics | -3,51 % |
| 2 | Kering | -2,45 % |
| 3 | Hermès | -0,63 % |
| 4 | Dassault Systèmes | -0,59 % |
| 5 | Accor | -0,52 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 240,13 Md€ |
| 2 | LVMH | 180,55 Md€ |
| 3 | TotalEnergies | 172,95 Md€ |
| 4 | Airbus | 164,02 Md€ |
| 5 | Schneider Electric | 136,75 Md€ |
| 6 | Safran | 134,23 Md€ |
| 7 | Hermès | 122,93 Md€ |
| 8 | Sanofi | 118,84 Md€ |
| 9 | Air Liquide | 116,57 Md€ |
| 10 | BNP Paribas | 103,46 Md€ |

### Rendements du dividende les plus élevés

| # | Société | Rendement |
|---:|---|---:|
| 1 | Crédit Agricole | 11,40 % |
| 2 | Renault | 8,25 % |
| 3 | Teleperformance | 7,63 % |
| 4 | Carrefour | 7,47 % |
| 5 | BNP Paribas | 7,11 % |
| 6 | Pernod Ricard | 6,87 % |
| 7 | Edenred | 5,40 % |
| 8 | Engie | 5,24 % |
| 9 | AXA | 5,00 % |
| 10 | TotalEnergies | 4,78 % |

### PER les plus bas (bénéfices positifs)

| # | Société | PER |
|---:|---|---:|
| 1 | Michelin | 3,20 |
| 2 | Orange | 4,16 |
| 3 | Carrefour | 6,11 |
| 4 | Crédit Agricole | 7,49 |
| 5 | Teleperformance | 7,86 |
| 6 | BNP Paribas | 8,26 |
| 7 | Société Générale | 8,48 |
| 8 | Renault | 8,64 |
| 9 | Unibail-Rodamco-Westfield | 8,77 |
| 10 | TotalEnergies | 9,20 |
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
