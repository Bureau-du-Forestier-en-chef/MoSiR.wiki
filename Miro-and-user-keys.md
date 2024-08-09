<a href = "https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Miro-et-les-cl%C3%A9s-d'utilisation"><img src = "https://img.shields.io/badge/FR-Version%20française-blue?style=flat-square" height="25" /></a>

# Miro account

The steps in this section are required to import graphics from Miro. If you wish to import your graphics directly from a JSON file, the following steps are not required to run the rest of the MoSiR package or application.

1. With the e-mail address you want, first create a free Miro account from `https://miro.com/`.
2. Navigate to user settings, then select `Your applications` from the menu.
   Click on `Create a new application` and enter an application name, which is not relevant.

   ![miro_creation_1](https://github.com/Landry-G/MoSiR_images/blob/main/miro_creation_1.gif)  

> [!IMPORTANT]
> Your private keys for your application are now created and available. Please note that they are confidential.
![image](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/assets/65407496/772546c5-3f10-4992-af93-1932a361c5cd)


3. Navigate to "Application URL" and enter http://localhost:3000
4. In the section, "Redirect URI for OAuth2.0", enter these three addresses:
   <pre>
   http://localhost:3000/redirect
   https://miro.com/app-install-completed
   http://localhost:3000/mirowrapper/redirect
   </pre>
   For the last address, select the option `Use this URI for SDK authorization`.
5. Check the `boards:read` option in the Permissions section.
6. Finally, click on `Install application and get OAuth token`. Installation is necessary, but the token will not be used later.

![miro_URL](https://github.com/Landry-G/MoSiR_images/blob/main/miro_URL.gif) 

That's it! Your secret keys are now ready to be used to operate the application with Miro.

# Applying keys in MoSiR

The Miro identification keys generated in point 2 can be edited in two ways: manually in the installation files or via the web interface.

> [!CAUTION]
> Your application's secret keys MUST NOT be shared publicly. For more information, see [Miro documentation](https://developers.miro.com/reference/overview?utm_source=your_apps).

## In the web interface
The easiest way to register or change your keys is via the web interface.

1. Open the MoSiR application <br>
   For the portable application, an executable file `MoSiR.exe` can be found in the installation folder. If you want to start the web application from the python package, you can write the command `MoSiR` in a command prompt after activating your environment.
2. Select the `Récupérer dans Miro` option
3. Click on `Changer les clés d'identification Miro` <br>
   Enter the `Client ID` and `Client secret` generated in step 2.
   
   ![recuperer_dans_miro](https://github.com/Landry-G/MoSiR_images/blob/main/recuperer_dans_miro.gif)

## Changing keys manually in files
It is possible to manually change keys in files using a text editor. However, it is recommended to use the interface to do so.

If you have a portable application installed, you'll find the identification keys here:
```python
   ..\MoSiR.dist\MoSiR\mirowrapper\mirowrapper.env
   ```
  `MoSiR.dist` is the file you downloaded from GitHub. The `.env` file can be opened with an text editor like Notepad.

<p align="justify"> 
  If your installation is a Python package, the key is found here in your conda environment. For example, in my environment named `MoSiR`, my environment keys are found here:
</p>

   ```python
   ..\envs\MoSiR\Lib\site-packages\MoSiR\mirowrapper\mirowrapper.env
   ```

Now that installation is complete, you can use MoSiR and its integration with Miro!  🎉

[Next page](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Guidelines) 👈 