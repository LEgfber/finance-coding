# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 30/11/2026 à 18:42 (heure de Paris). Derniers cours : 30/11/2026 17:39, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | STMicroelectronics | +3,45 % |
| 2 | Legrand | +2,81 % |
| 3 | Schneider Electric | +2,34 % |
| 4 | Bouygues | +1,16 % |
| 5 | Eurofins Scientific | +1,00 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Teleperformance | -6,81 % |
| 2 | Stellantis | -4,30 % |
| 3 | Kering | -3,30 % |
| 4 | EssilorLuxottica | -2,95 % |
| 5 | Capgemini | -1,85 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 237,91 Md€ |
| 2 | LVMH | 194,17 Md€ |
| 3 | TotalEnergies | 173,36 Md€ |
| 4 | Airbus | 152,73 Md€ |
| 5 | Hermès | 132,74 Md€ |
| 6 | Schneider Electric | 132,42 Md€ |
| 7 | Safran | 125,68 Md€ |
| 8 | Air Liquide | 122,71 Md€ |
| 9 | Sanofi | 117,60 Md€ |
| 10 | BNP Paribas | 100,11 Md€ |

### Rendements du dividende les plus élevés

| # | Société | Rendement |
|---:|---|---:|
| 1 | Crédit Agricole | 10,88 % |
| 2 | Renault | 7,51 % |
| 3 | BNP Paribas | 7,03 % |
| 4 | Carrefour | 7,01 % |
| 5 | Pernod Ricard | 6,74 % |
| 6 | Teleperformance | 6,55 % |
| 7 | Engie | 5,40 % |
| 8 | Edenred | 5,28 % |
| 9 | AXA | 5,06 % |
| 10 | Bouygues | 4,87 % |

### PER les plus bas (bénéfices positifs)

| # | Société | PER |
|---:|---|---:|
| 1 | Michelin | 3,04 |
| 2 | Orange | 3,78 |
| 3 | Carrefour | 6,40 |
| 4 | Crédit Agricole | 7,53 |
| 5 | Société Générale | 7,92 |
| 6 | BNP Paribas | 7,99 |
| 7 | Teleperformance | 8,10 |
| 8 | Unibail-Rodamco-Westfield | 8,58 |
| 9 | Renault | 8,95 |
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
