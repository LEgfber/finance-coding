# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 23/12/2026 à 22:22 (heure de Paris). Derniers cours : 23/12/2026 17:39, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Stellantis | +2,91 % |
| 2 | Teleperformance | +1,85 % |
| 3 | Schneider Electric | +1,81 % |
| 4 | Vinci | +1,71 % |
| 5 | Safran | +1,64 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Kering | -0,20 % |
| 2 | Edenred | +0,04 % |
| 3 | TotalEnergies | +0,25 % |
| 4 | STMicroelectronics | +0,37 % |
| 5 | Dassault Systèmes | +0,43 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 241,99 Md€ |
| 2 | LVMH | 182,66 Md€ |
| 3 | TotalEnergies | 172,32 Md€ |
| 4 | Airbus | 166,00 Md€ |
| 5 | Schneider Electric | 138,57 Md€ |
| 6 | Safran | 136,27 Md€ |
| 7 | Hermès | 124,55 Md€ |
| 8 | Sanofi | 120,87 Md€ |
| 9 | Air Liquide | 117,10 Md€ |
| 10 | BNP Paribas | 104,45 Md€ |

### Rendements du dividende les plus élevés

| # | Société | Rendement |
|---:|---|---:|
| 1 | Crédit Agricole | 11,05 % |
| 2 | Renault | 7,78 % |
| 3 | Carrefour | 7,42 % |
| 4 | Teleperformance | 7,26 % |
| 5 | Pernod Ricard | 6,99 % |
| 6 | BNP Paribas | 6,93 % |
| 7 | Edenred | 5,28 % |
| 8 | Engie | 5,21 % |
| 9 | AXA | 4,92 % |
| 10 | Unibail-Rodamco-Westfield | 4,78 % |

### PER les plus bas (bénéfices positifs)

| # | Société | PER |
|---:|---|---:|
| 1 | Michelin | 3,22 |
| 2 | Orange | 4,25 |
| 3 | Carrefour | 6,13 |
| 4 | Crédit Agricole | 7,42 |
| 5 | Teleperformance | 7,98 |
| 6 | BNP Paribas | 8,27 |
| 7 | Société Générale | 8,49 |
| 8 | Renault | 8,72 |
| 9 | Unibail-Rodamco-Westfield | 8,89 |
| 10 | TotalEnergies | 9,18 |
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
