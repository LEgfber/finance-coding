# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 23/12/2026 à 16:51 (heure de Paris). Derniers cours : 23/12/2026 16:36, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Stellantis | +3,00 % |
| 2 | ArcelorMittal | +1,96 % |
| 3 | BNP Paribas | +1,90 % |
| 4 | Société Générale | +1,86 % |
| 5 | Safran | +1,85 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Kering | -0,01 % |
| 2 | Edenred | +0,04 % |
| 3 | TotalEnergies | +0,16 % |
| 4 | STMicroelectronics | +0,18 % |
| 5 | EssilorLuxottica | +0,48 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 243,62 Md€ |
| 2 | LVMH | 182,71 Md€ |
| 3 | TotalEnergies | 172,16 Md€ |
| 4 | Airbus | 166,47 Md€ |
| 5 | Schneider Electric | 138,07 Md€ |
| 6 | Safran | 136,56 Md€ |
| 7 | Hermès | 124,76 Md€ |
| 8 | Sanofi | 121,23 Md€ |
| 9 | Air Liquide | 117,58 Md€ |
| 10 | BNP Paribas | 104,97 Md€ |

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
| 1 | Michelin | 3,23 |
| 2 | Orange | 4,22 |
| 3 | Carrefour | 6,16 |
| 4 | Crédit Agricole | 7,60 |
| 5 | Teleperformance | 7,90 |
| 6 | BNP Paribas | 8,31 |
| 7 | Société Générale | 8,54 |
| 8 | Renault | 8,73 |
| 9 | Unibail-Rodamco-Westfield | 8,91 |
| 10 | TotalEnergies | 9,06 |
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
