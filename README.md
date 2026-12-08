# Projet IPS

Ce projet permet d'analyser l'Indice de Position Sociale (IPS) des établissements scolaires du Rhône.

Le fichier `main.py` :
- lit les données des collèges et des lycées ;
- calcule le nombre d'établissements ainsi que l'IPS moyen, minimum et maximum ;
- crée un fichier `synthese.csv` contenant les résultats.

## Les données

Le projet utilise deux fichiers CSV :

| Fichier | Contenu |
|---|---|
| `ips-colleges-rhone.csv` | Les données concernant les collèges du Rhône |
| `ips-lycees-rhone.csv` | Les données concernant les lycées du Rhône |

**Source des données :**
- DEPP, data.education.gouv.fr
- Licence Ouverte 2.0

Les deux fichiers CSV doivent être copiés dans le dossier `data` du projet.

## Installer

```powershell
uv venv
uv pip install -r requirements.txt
uv run python main.py
```

## Lancer

```powershell
uv run python main.py
```
Sortie
```
Niveaux : 2
     niveau  etablissements  ips_moyen  ips_median  ips_min  ips_max
0  collèges             173      110.8       110.5     69.1    154.1
1    lycees             115      112.1       114.7     69.6    153.3
```

## Résultats

```csv
niveau,etablissements,ips_moyen,ips_median,ips_min,ips_max
collèges,173,110.8,110.5,69.1,154.1
lycees,115,112.1,114.7,69.6,153.3
```

 les lycées présentent un IPS moyen supérieur de 1,3 point à celui des collèges (112,1 contre 110,8). Leur IPS médian est également plus élevé (114,7 contre 110,5), avec un écart de 4,2 points. Cela indique une position sociale moyenne et médiane légèrement plus favorisée dans les lycées étudiés.

