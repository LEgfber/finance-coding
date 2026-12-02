# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 02/12/2026 à 17:33 (heure de Paris). Derniers cours : 02/12/2026 17:18, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Airbus | +5,92 % |
| 2 | Bouygues | +4,06 % |
| 3 | Vinci | +3,63 % |
| 4 | Engie | +3,37 % |
| 5 | Société Générale | +3,34 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Renault | -2,04 % |
| 2 | Accor | -0,83 % |
| 3 | STMicroelectronics | -0,73 % |
| 4 | Edenred | -0,67 % |
| 5 | ArcelorMittal | -0,60 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 243,24 Md€ |
| 2 | LVMH | 194,46 Md€ |
| 3 | TotalEnergies | 180,47 Md€ |
| 4 | Airbus | 159,17 Md€ |
| 5 | Schneider Electric | 137,24 Md€ |
| 6 | Hermès | 135,30 Md€ |
| 7 | Safran | 127,05 Md€ |
| 8 | Air Liquide | 123,17 Md€ |
| 9 | Sanofi | 121,33 Md€ |
| 10 | BNP Paribas | 103,76 Md€ |

### Rendements du dividende les plus élevés

| # | Société | Rendement |
|---:|---|---:|
| 1 | Crédit Agricole | 10,90 % |
| 2 | Renault | 7,51 % |
| 3 | BNP Paribas | 7,07 % |
| 4 | Carrefour | 7,05 % |
| 5 | Teleperformance | 7,02 % |
| 6 | Pernod Ricard | 6,82 % |
| 7 | Engie | 5,34 % |
| 8 | Edenred | 5,29 % |
| 9 | AXA | 5,07 % |
| 10 | Orange | 4,89 % |

### PER les plus bas (bénéfices positifs)

| # | Société | PER |
|---:|---|---:|
| 1 | Michelin | 3,08 |
| 2 | Orange | 3,76 |
| 3 | Carrefour | 6,48 |
| 4 | Crédit Agricole | 7,74 |
| 5 | BNP Paribas | 8,15 |
| 6 | Teleperformance | 8,17 |
| 7 | Société Générale | 8,19 |
| 8 | Unibail-Rodamco-Westfield | 8,70 |
| 9 | Renault | 8,77 |
| 10 | TotalEnergies | 9,57 |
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
