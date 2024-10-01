<a href = "https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/MoSiR-installation"><img src = "https://img.shields.io/badge/EN-English%20version-blue?style=flat-square" height="25" /></a>

<p align="justify"> 
L'installation peut se faire sous deux formats: en tant que package python ou comme une application indépendante et portable. Dans les deux cas, si l'utilisateur souhaite passer par Miro pour transformer ses graphes en fichier JSON, il est nécessaire de se créer un compte Miro et de générer ses clés d'application.
Cette section servira à décrire la manière d'installer MoSiR sous forme d'application portable ou comme package python. Une autre section sera dédiée à la création d'un compte Miro et générer les clés d'utilisation. 
</p>

# Installer l'application portable

Une version de MoSiR, sous format d'application portable, est disponible dans l'onglet [Releases](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/releases) du GitHub de MoSiR. 

1. Naviguer vers [Releases](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/releases)
2. Sélectionner la dernière version à jour de MoSiR
3. Télécharger le fichier `MoSiR.dist.zip` et le décompresser à l'endroit souhait 
4. Dans le dossier `MoSiR.dist`, ouvrir le fichier `MoSiR.exe`. 
> [!NOTE]
> Selon les paramètres d'affichage de votre explorateur de fichier, le fichier `MoSiR.exe` n'a peut-être pas son extension `.exe` d'affichée à la fin. Windows peut également afficher un message d'avertissement puisqu'il empêche l'exécution d'une application lui étant inconnue (MoSiR.exe). Vous pouvez simplement cliquer sur "Informations supplémentaires" et "Exécuter quand même". 
5. MoSiR devrait s'ouvrir dans votre navigateur web par défaut dans les instants suivants.

 ![mosir_download](https://github.com/Landry-G/MoSiR_images/blob/main/mosir_download.gif)

# Installer en tant que package Python

MoSiR peut être installé sous forme de package Python, à l'intérieur d'un environnement Python 3. Pour ce faire, [pip] et [git] sont nécessaires avant de procéder à l'installation. 

1. Dans un terminal, activer l'environnement désiré, puis entrer cette ligne de commande:
   ```python
   pip install git+https://github.com/Bureau-du-Forestier-en-chef/MoSiR
   ```
   Pour installer une version spécifique de MoSiR, listée sous les différents [tag], simplement ajouter à la fin @tag. Par exemple :
   ```python
   pip install git+https://github.com/Bureau-du-Forestier-en-chef/MoSiR@v1.0.1
   ```
Pour vérifier quelles versions sont disponibles, consultez la page [Releases](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/releases). Il est préférable d'utiliser la dernière version à jour.
</details>

[Passer à la page suivante](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Miro-et-les-cl%C3%A9s-d'utilisation) 👈 

[pip]: https://pypi.org/project/pip/
[tag]: https://github.com/Bureau-du-Forestier-en-chef/MoSiR/tags
[git]: https://git-scm.com/