<a href = "https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Installation-de-MoSiR"><img src = "https://img.shields.io/badge/FR-Version%20française-blue?style=flat-square" height="25" /></a>

<p align="justify"> 
It can be installed in two formats: as a python package or as an independent, portable application. In both cases, if the user wishes to use Miro to transform graphs into JSON files, it is necessary to create a Miro account and generate application keys.
This section describes how to install MoSiR as a portable application or as a python package. Another section will be dedicated to creating a Miro account and generating user keys. 
</p>

# Install the portable application

A portable application version of MoSiR is available on the [Releases](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/releases) of the MoSiR GitHub.  

1. Navigate to [Releases](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/releases)
2. Select the latest version of MoSiR
3. Download the file `MoSiR.dist.zip` and unzip it to the desired location 
4. In the `MoSiR.dist` folder, open the `MoSiR.exe` file. 
> [!NOTE]
> Depending on the display settings of your file explorer, the `MoSiR.exe` file may not have its `.exe` extension displayed at the end. Windows may also display a warning message warning you not to open an unknown executable (`MoSiR.exe`). You can simply click on “More info” and “Run anyway”.
5. MoSiR should open in your default web browser in a few moments.

 ![mosir_download](https://github.com/Landry-G/MoSiR_images/blob/main/mosir_download.gif)

# Install as a Python package

MoSiR can be installed as a Python package within a Python 3 environment. To do this, [pip] and [git] are required before installation.

1. In a terminal, activate the desired environment, then enter this command line:
   ```python
   pip install git+https://github.com/Bureau-du-Forestier-en-chef/MoSiR
   ```
   To install a specific version of MoSiR, listed under the different [tag], simply add @tag at the end. For example:
   ```python
   pip install git+https://github.com/Bureau-du-Forestier-en-chef/MoSiR@v1.0.1
   ```
To check which versions are available, visit the [Releases] page (https://github.com/Bureau-du-Forestier-en-chef/MoSiR/releases). It's best to use the latest version.
</details>

[Next page](https://github.com/Bureau-du-Forestier-en-chef/MoSiR/wiki/Miro-and-user-keys) 👈 

[pip]: https://pypi.org/project/pip/
[tag]: https://github.com/Bureau-du-Forestier-en-chef/MoSiR/tags
[git]: https://git-scm.com/