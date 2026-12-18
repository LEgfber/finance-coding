# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 18/12/2026 à 21:48 (heure de Paris). Derniers cours : 18/12/2026 17:39, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Capgemini | +3,81 % |
| 2 | Teleperformance | +3,46 % |
| 3 | Société Générale | +2,34 % |
| 4 | Stellantis | +2,23 % |
| 5 | Crédit Agricole | +2,18 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Kering | -1,67 % |
| 2 | EssilorLuxottica | -1,22 % |
| 3 | Bureau Veritas | -0,46 % |
| 4 | Danone | -0,09 % |
| 5 | Pernod Ricard | -0,09 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 240,87 Md€ |
| 2 | LVMH | 180,58 Md€ |
| 3 | TotalEnergies | 166,95 Md€ |
| 4 | Airbus | 157,42 Md€ |
| 5 | Schneider Electric | 135,61 Md€ |
| 6 | Safran | 129,40 Md€ |
| 7 | Hermès | 122,30 Md€ |
| 8 | Sanofi | 116,38 Md€ |
| 9 | Air Liquide | 115,39 Md€ |
| 10 | BNP Paribas | 101,15 Md€ |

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
| 1 | Michelin | 3,11 |
| 2 | Orange | 4,16 |
| 3 | Carrefour | 6,09 |
| 4 | Crédit Agricole | 7,36 |
| 5 | Teleperformance | 7,71 |
| 6 | BNP Paribas | 8,07 |
| 7 | Société Générale | 8,27 |
| 8 | Renault | 8,28 |
| 9 | Unibail-Rodamco-Westfield | 8,82 |
| 10 | TotalEnergies | 8,88 |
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
