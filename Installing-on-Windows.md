## Building cysignals on Windows

### Install steps on Windows 32-bit platform.

**1**. Download and install MinGW (32 bits) https://sourceforge.net/projects/mingw/?source=typ_redirect.

**2**. Add  paths ```C:\MinGW\bin;C:\MinGW\msys\1.0\bin;``` to your ```PATH``` environment variable. 

**3**. Install Python 2.7.9 32-bit version. 
Using a more recent python2 version (> 2.7.9) may cause the compilation error below
```
 C:\Python27\libs/libpython27.a: error adding symbols: File format not recognized
```
see https://github.com/tgalal/yowsup/issues/1468.

**4**. Modify ```distutils.cfg``` (path `Python[Version]/lib/distutils/distutils.cfg`). 

Create ```distutils.cfg``` if it don't exist

Insert :
```
[build]
compiler = mingw32 
```

**5**. Upgrade pip. 

Open a Windows command shell with administrator rights and do ```pip install pip --upgrade```.

**6**. Install cython with :  ```pip install cython --user```.

**7**. Install cysignals :  
```
git clone https://github.com/sagemath/cysignals
cd cysignals
pip install . --user
```

### Install steps on Windows 64-bit platform.

**1** Install a python 64-bit.
These install steps has been tested with [python-2.7.14.64](https://www.python.org/ftp/python/2.7.14/python-2.7.14.amd64.msi).

**2** Install TDM-GCC

[TDM-GCC](https://sourceforge.net/projects/tdm-gcc/) provide a suitable MinGW64 environment.
Choose ```MinGW-w64/TDM64``` install option and you can keep the default install type (TDM-GCC Recommanded, C/C++)

**3** You need to patch some file to have distutils use the right compiler.

Patch some files under `Python[Version]/lib/distutils/` directory
!!!!!!!!!!!!add diff here!!!!!!!!!!!!!!!!!!!

**4** Install cython with :  ```pip install cython --user```.

**5** Install cysignals :  
```
git clone https://github.com/sagemath/cysignals
cd cysignals
pip install . --user
```