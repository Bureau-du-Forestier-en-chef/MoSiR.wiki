<a href = "https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Miro-and-user-keys"><img src = "https://img.shields.io/badge/EN-English%20version-blue?style=flat-square" height="25" /></a>

# Compte Miro

Les étapes de cette section sont nécessaires pour importer des graphiques depuis Miro. Si vous souhaitez importer vos graphiques directement à partir d'un fichier JSON, les étapes suivantes ne sont pas obligatoires pour faire fonctionner le reste du package ou de l'application MoSiR.

1. Avec l'adresse courriel désirée, créer d'abord un compte Miro gratuit à partir de `https://miro.com/`
2. Naviguer vers les paramètres de l'utilisateur, puis sélectionner `Vos applications` dans le menu.
   Cliquer sur `Créer une nouvelle application` et entrer un nom d'application, celui-ci n'a pas d'importance.

   ![miro_creation_1](https://github.com/Landry-G/MoSiR_images/blob/main/miro_creation_1.gif)  

> [!IMPORTANT]
> Vos clés privées pour votre application sont maintenant créées et disponibles. Attention, elles sont confidentielles.
![image](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/assets/65407496/772546c5-3f10-4992-af93-1932a361c5cd)


3. Naviguer vers "URL de l'application" et entrer http://localhost:3000
4. Dans la section, "Rediriger l'URI pour OAuth2.0", entrez ces trois adresses:
   <pre>
   http://localhost:3000/redirect
   https://miro.com/app-install-completed
   http://localhost:3000/mirowrapper/redirect
   </pre>
   Pour la dernière adresse, sélectionner comme option `Utiliser cet URI pour l'autorisation SDK`
5. Cocher l'option `boards:read` dans la section Autorisations
6. Finalement, cliquer sur `Installer l'application et obtenir le jeton OAuth`. L'installation est nécessaire, mais le jeton ne sera pas utilisé ultérieurement.

![miro_URL](https://github.com/Landry-G/MoSiR_images/blob/main/miro_URL.gif) 

Voilà ! Vos identifiants secrets sont maintenant prêts à être utilisés pour faire fonctionner l'application avec Miro.

# Appliquer les clés dans MoSiR

Les clés d'identification Miro générées au point 2 peuvent être modifiées de deux façons: manuellement dans les fichiers de l'installation ou grâce à l'interface web.

> [!CAUTION]
> Les identifiants confidentiels de votre application NE DOIVENT PAS être partagés publiquement. Pour en savoir plus, consultez [la documentation de Miro](https://developers.miro.com/reference/overview?utm_source=your_apps).

## Dans l'interface web
La méthode la plus facile d'inscrire vos clés ou de les changer est à partir de l'interface web.

1. Ouvrir l'application MoSiR <br>
   Pour l'application portable, un fichier exécutable `MoSiR.exe` se retrouve dans le dossier d'installation. Si vous voulez démarrer l'application web à partir du package python, vous pouvez écrire la commande `MoSiR` dans une invite de commande après avoir activé votre environnement.
2. Sélectionner l'option `Récupérer dans Miro`
3. Cliquer sur `Changer les clés d'identification Miro` <br>
   Inscrire le `Client ID` et le `Client secret` qui ont été générés à l'étape 2.
   
   ![recuperer_dans_miro](https://github.com/Landry-G/MoSiR_images/blob/main/recuperer_dans_miro.gif)

## Changer les clés manuellement dans les fichiers
Il est possible de changer manuellement les clés dans les fichiers à l'aide d'un éditeur de texte. Il est malgré tout recommandé de passer par l'interface pour le faire.

Si vous avez une installation de l'application portable, les clés d'identification se retrouvent ici:
```python
   ..\MoSiR.dist\MoSiR\mirowrapper\mirowrapper.env
   ```
  `MoSiR.dist` est le dossier que vous avez téléchargé depuis GitHub. Le fichier `.env` peut être ouvert avec un logiciel de traitement de fichier texte comme Bloc-notes.

<p align="justify"> 
  Si votre installation est un package Python, la clé se retrouve ici dans votre environnement conda. Par exemple, dans mon environnement nommé `MoSiR`, mes clés d'environnements se retrouvent ici:
</p>

   ```python
   ..\envs\MoSiR\Lib\site-packages\MoSiR\mirowrapper\mirowrapper.env
   ```

L'installation est complétée, vous pouvez désormais utiliser MoSiR et son intégration avec Miro! 🎉

[Passer à la page suivante](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Directives) 👈 