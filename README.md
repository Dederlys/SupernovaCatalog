# Catalogue de Supernova

Ce dépôt contient la liste que lit [Supernova](https://github.com/Dederlys/Supernova), le lanceur Android de [Projet Mogus](https://github.com/Dederlys/ProjectMogus) : quelles versions du mod existent, où les télécharger, et quelles bibliothèques chacune exige.

| Fichier | Rôle |
|---|---|
| `catalog.json` | Le catalogue : Projet Mogus, ses versions et ses éditions, et les bibliothèques de support (Reactor, MiraAPI) |
| `catalog.json.sig` | Sa signature. Le lanceur refuse un catalogue dont la signature ne correspond pas à sa clé publique |

Les DLL ne sont pas dans ce dépôt : le catalogue donne l'adresse de chacune et son empreinte SHA-256, que le lanceur vérifie après le téléchargement.

## Mettre le catalogue à jour

Le catalogue ne se modifie pas à la main : `tools/catalog.py`, dans le dépôt de Supernova, l'écrit, le contrôle et le signe.

```powershell
python tools\catalog.py add catalog.json --id projetmogus --version <numéro> --requires reactor <version> --requires miraapi <version> --edition og OG <ProjetMogus.dll> <adresse> --edition starlight Starlight <ProjetMogus.dll> <adresse>
python tools\catalog.py check catalog.json --fetch
python tools\catalog.py sign catalog.json --key <clé privée>
```

`check --fetch` télécharge chaque adresse et la compare au catalogue : à lancer avant chaque envoi. La clé privée ne doit jamais se trouver dans ce dépôt.

La signature porte sur les octets exacts de `catalog.json` : le fichier `.gitattributes` empêche Git de convertir les fins de ligne.
