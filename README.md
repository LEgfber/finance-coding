# Tri d'actions

Petit outil en Python pour trier et filtrer une liste d'actions : variation du jour, capitalisation, PER ou rendement du dividende.

## Classement automatique du CAC 40

Ce tableau se met à jour tout seul : toutes les heures pendant la séance de Paris, GitHub récupère les vrais cours sur Yahoo Finance et refait le tri. Le programme est dans `classement.py`, et l'automatisation dans `.github/workflows/classement.yml`.

<!-- CLASSEMENT:DEBUT -->
_Mis à jour le 18/12/2026 à 16:06 (heure de Paris). Derniers cours : 18/12/2026 15:51, différés d'environ 15 min. Source : Yahoo Finance. 40 valeurs du CAC 40._

### Plus fortes hausses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Capgemini | +3,61 % |
| 2 | Société Générale | +2,52 % |
| 3 | Teleperformance | +2,41 % |
| 4 | Bouygues | +2,27 % |
| 5 | STMicroelectronics | +1,82 % |

### Plus fortes baisses du jour

| # | Société | Variation |
|---:|---|---:|
| 1 | Stellantis | -1,45 % |
| 2 | Kering | -1,11 % |
| 3 | EssilorLuxottica | -0,60 % |
| 4 | Pernod Ricard | -0,38 % |
| 5 | Bureau Veritas | -0,34 % |

### Plus grandes capitalisations

| # | Société | Capitalisation |
|---:|---|---:|
| 1 | L'Oréal | 241,03 Md€ |
| 2 | LVMH | 180,63 Md€ |
| 3 | TotalEnergies | 166,56 Md€ |
| 4 | Airbus | 156,98 Md€ |
| 5 | Schneider Electric | 135,46 Md€ |
| 6 | Safran | 129,40 Md€ |
| 7 | Hermès | 122,93 Md€ |
| 8 | Sanofi | 116,51 Md€ |
| 9 | Air Liquide | 115,77 Md€ |
| 10 | BNP Paribas | 100,88 Md€ |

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
| 3 | Carrefour | 6,06 |
| 4 | Crédit Agricole | 7,32 |
| 5 | Teleperformance | 7,63 |
| 6 | BNP Paribas | 8,05 |
| 7 | Renault | 8,27 |
| 8 | Société Générale | 8,28 |
| 9 | Unibail-Rodamco-Westfield | 8,79 |
| 10 | TotalEnergies | 8,86 |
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
