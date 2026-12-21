# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 21/12/2026 à 18:58 (heure de Paris). Derniers cours : 21/12/2026 17:40, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Stellantis | +5,40 % |
| 2 | ArcelorMittal | +5,13 % |
| 3 | Renault | +4,51 % |
| 4 | Airbus | +3,90 % |
| 5 | Thales | +3,46 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Vinci | -3,75 % |
| 2 | Veolia | -1,73 % |
| 3 | Pernod Ricard | -1,64 % |
| 4 | Unibail-Rodamco-Westfield | -1,20 % |
| 5 | EssilorLuxottica | -0,73 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 240,39 Md€ |
| 2 | LVMH | 181,44 Md€ |
| 3 | TotalEnergies | 169,96 Md€ |
| 4 | Airbus | 163,55 Md€ |
| 5 | Schneider Electric | 136,02 Md€ |
| 6 | Safran | 132,79 Md€ |
| 7 | Hermès | 123,71 Md€ |
| 8 | Sanofi | 117,22 Md€ |
| 9 | Air Liquide | 115,44 Md€ |
| 10 | BNP Paribas | 102,22 Md€ |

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
| 1 | Michelin | 3,16 |
| 2 | Orange | 4,10 |
| 3 | Carrefour | 6,02 |
| 4 | Crédit Agricole | 7,43 |
| 5 | Teleperformance | 7,57 |
| 6 | BNP Paribas | 8,03 |
| 7 | Société Générale | 8,19 |
| 8 | Renault | 8,52 |
| 9 | Unibail-Rodamco-Westfield | 8,71 |
| 10 | TotalEnergies | 9,04 |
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
