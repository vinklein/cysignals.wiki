## Building cysignals on Windows

### Install on Windows 32-bit platform.

**1**. Download and install MinGW (32 bits) https://sourceforge.net/projects/mingw/?source=typ_redirect.

**2**. Add  paths C:\MinGW\bin et C:\MinGW\msys\1.0\bin to your {{{PATH}}} environment variable. 

**3**. Installer Python 2.7.9 en version 32 bits. 
(Une version supérieure à 2.7.9 provoquera le bug suivant :
```
 C:\Python27\libs/libpython27.a: error adding symbols: File format not recognized
```
https://github.com/tgalal/yowsup/issues/1468)

**4**. Modifier distutils.cfg (path Python[Version]/lib/distutils/distutils.cfg). 

Créer le fichier si inexistant. 

Insérer :

```
[build]
compiler = mingw32 
```

**5**. Upgrader pip. Ouvrir une invite de commande en tant qu'admin et faire ```pip install pip --upgrade```

**6**. Install cython with :  ```pip install cython --user```.

**7**. Install cysignals :  git clone et pip install.

