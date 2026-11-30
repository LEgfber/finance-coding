# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 30/11/2026 à 16:28 (heure de Paris). Derniers cours : 30/11/2026 16:13, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | STMicroelectronics | +3,59 % |
| 2 | Schneider Electric | +2,45 % |
| 3 | Legrand | +1,97 % |
| 4 | Engie | +1,64 % |
| 5 | ArcelorMittal | +1,36 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Teleperformance | -6,23 % |
| 2 | Stellantis | -3,56 % |
| 3 | Kering | -3,23 % |
| 4 | EssilorLuxottica | -1,92 % |
| 5 | Capgemini | -1,77 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 238,63 Md€ |
| 2 | LVMH | 194,88 Md€ |
| 3 | TotalEnergies | 173,34 Md€ |
| 4 | Airbus | 152,75 Md€ |
| 5 | Schneider Electric | 132,57 Md€ |
| 6 | Hermès | 132,01 Md€ |
| 7 | Safran | 124,81 Md€ |
| 8 | Air Liquide | 122,52 Md€ |
| 9 | Sanofi | 118,26 Md€ |
| 10 | BNP Paribas | 100,77 Md€ |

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
| 2 | Orange | 3,80 |
| 3 | Carrefour | 6,42 |
| 4 | Crédit Agricole | 7,50 |
| 5 | Société Générale | 7,93 |
| 6 | BNP Paribas | 8,04 |
| 7 | Teleperformance | 8,15 |
| 8 | Unibail-Rodamco-Westfield | 8,58 |
| 9 | Renault | 8,91 |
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
