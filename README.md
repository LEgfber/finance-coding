# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 09/12/2026 à 16:59 (heure de Paris). Derniers cours : 09/12/2026 16:44, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Safran | +3,99 % |
| 2 | Airbus | +2,78 % |
| 3 | EssilorLuxottica | +2,58 % |
| 4 | STMicroelectronics | +2,07 % |
| 5 | Publicis | +1,96 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Teleperformance | -3,69 % |
| 2 | Carrefour | -1,23 % |
| 3 | Edenred | -0,83 % |
| 4 | Hermès | -0,36 % |
| 5 | Renault | -0,31 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 248,47 Md€ |
| 2 | LVMH | 195,07 Md€ |
| 3 | TotalEnergies | 176,36 Md€ |
| 4 | Airbus | 159,60 Md€ |
| 5 | Schneider Electric | 135,42 Md€ |
| 6 | Safran | 131,42 Md€ |
| 7 | Hermès | 131,02 Md€ |
| 8 | Air Liquide | 123,02 Md€ |
| 9 | Sanofi | 119,38 Md€ |
| 10 | BNP Paribas | 104,33 Md€ |

### Rendements du dividende les plus élevés

| # | Société | Rendement |
|---:|---|---:|
| 1 | Crédit Agricole | 10,66 % |
| 2 | Renault | 8,22 % |
| 3 | Carrefour | 6,96 % |
| 4 | BNP Paribas | 6,85 % |
| 5 | Teleperformance | 6,68 % |
| 6 | Pernod Ricard | 6,52 % |
| 7 | Edenred | 5,28 % |
| 8 | Engie | 5,09 % |
| 9 | AXA | 4,92 % |
| 10 | Orange | 4,88 % |

### PER les plus bas (bénéfices positifs)

| # | Société | PER |
|---:|---|---:|
| 1 | Michelin | 3,21 |
| 2 | Orange | 3,82 |
| 3 | Carrefour | 6,41 |
| 4 | Crédit Agricole | 7,63 |
| 5 | Renault | 8,15 |
| 6 | Teleperformance | 8,20 |
| 7 | BNP Paribas | 8,36 |
| 8 | Société Générale | 8,68 |
| 9 | Unibail-Rodamco-Westfield | 8,76 |
| 10 | TotalEnergies | 9,36 |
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
