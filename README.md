# NAF rév. 2 → NAF 2025 : table de passage des codes APE

Table de correspondance prête à l'emploi (CSV et JSON) entre les anciens codes APE (NAF rév. 2) et les nouveaux codes NAF 2025, avec le nombre d'entreprises constaté pour chaque passage.

*English: ready-to-use mapping between the French activity codes NAF rev. 2 and NAF 2025, with the number of active companies observed for each pair. All French companies switch on 1 January 2027.*

## Ce qui change

- **1er janvier 2027** : les nouveaux codes entrent en vigueur (décret n° 2025-736 du 31 juillet 2025).
- **5 et 6 janvier 2027** : l'API et les fichiers Sirene passent aux nouveaux codes. Les champs `activitePrincipaleNAF25…` disparaissent ; le champ principal porte le nouveau code et la nomenclature indique `NAF25`.

## Fichiers

| Fichier | Contenu |
|---|---|
| `naf-rev2-vers-naf-2025.csv` | Une ligne par passage : ancien code, nouveau code, libellés, `table_officielle`, nombre d'entreprises |
| `naf-rev2-vers-naf-2025.json` | Les mêmes données, par ancien code |
| `naf-2025.csv` | Les 747 nouveaux codes et leurs libellés |

CSV en UTF-8, séparés par des virgules.

## À savoir avant de convertir

- **516 anciens codes sur 732 ont un seul nouveau code** dans la table officielle : la conversion est directe.
- **Les 216 autres se partagent entre plusieurs codes.** Ne prenez pas le plus fréquent pour le code d'une entreprise précise : lisez son code dans le répertoire Sirene. Exemple : `47.91B` (vente à distance) se partage entre 38 nouveaux codes (36 dans la table officielle, 2 constatés en plus).
- **`table_officielle = false`** : 84 passages absents de la table officielle, mais constatés sur au moins 100 entreprises et 1 % des entreprises de l'ancien code. Exemple : `81.10Z` devient presque toujours `94.99Y`.
- **Un recodage n'est pas un changement d'activité.** Si vous suivez les changements d'activité, comparez le nouveau code aux codes issus de l'ancien avant de créer une alerte.

`entreprises` compte les entreprises actives qui portaient les deux codes au 1er janvier 2027.

## Exemples

Codes possibles pour un ancien code, en Python :

```python
import json

table = json.load(open("naf-rev2-vers-naf-2025.json", encoding="utf-8"))
codes = table["62.01Z"]["official"]          # ['62.10Y']
sur = codes[0] if len(codes) == 1 else None  # un seul code : conversion directe
```

Rechercher avec un ancien code dans une base qui ne garde que les nouveaux, en SQL :

```sql
select e.*
from entreprise e
join passage p on p.naf_2025 = e.naf_2025
where p.naf_rev2 = '43.22A';
```

## Une seule entreprise à vérifier ?

Avec un SIREN, un SIRET ou un ancien code : [trustfirm.io/fr/code-ape](https://trustfirm.io/fr/code-ape/) (gratuit, sans compte).

## Source et licence

Source : Insee, table de passage NAF rév. 2 – NAF 2025 et répertoire Sirene, 1er janvier 2027. Données sous [Licence Ouverte 2.0](https://github.com/etalab/licence-ouverte/blob/master/LO.md). Comptages et mise en forme : [TrustFirm](https://trustfirm.io), sans lien avec l'Insee.

Une erreur ? Ouvrez une « issue ».
