## Building cysignals on Windows

The followings steps have been tested on Windows 8.1
 
### Install steps on Windows 32-bit platform.

**1**. Download and install MinGW (32 bits) https://sourceforge.net/projects/mingw/?source=typ_redirect.

**2**. Add  paths ```C:\MinGW\bin;C:\MinGW\msys\1.0\bin;``` to your ```PATH``` environment variable. 

**3**. Install Python 2.7.9 32-bit version. 
Using a more recent python2 version (> 2.7.9) may cause the compilation error below
```
 C:\Python27\libs/libpython27.a: error adding symbols: File format not recognized
```
see https://github.com/tgalal/yowsup/issues/1468.

**4**. Upgrade pip. 

Open a Windows command shell with administrator rights and do ```pip install pip --upgrade```.

**5**. Install cython with :  ```pip install cython --user```.

**6**. Install cysignals :  
```
git clone https://github.com/sagemath/cysignals
cd cysignals
pip install . --user
```

### Install steps on Windows 64-bit platform.

**1**. Install a python 64-bit.
These install steps has been tested with [python-2.7.14.64](https://www.python.org/ftp/python/2.7.14/python-2.7.14.amd64.msi).

**2**. Download and install MinGW (32 bits) https://sourceforge.net/projects/mingw/?source=typ_redirect.

**3**. Add  paths ```C:\MinGW\bin;C:\MinGW\msys\1.0\bin;``` to your ```PATH``` environment variable. 

**4**. Install TDM-GCC

[TDM-GCC](https://sourceforge.net/projects/tdm-gcc/) provide a suitable MinGW64 environment.
Choose ```MinGW-w64/TDM64``` install option and you can keep the default install type (TDM-GCC Recommanded, C/C++).

Verify that `C:\TDM-GCC-64\bin` is in your `PATH` environment variable.

**5**. Install cython with :  ```pip install cython --user```.

**6**. Install cysignals :  
```
git clone https://github.com/sagemath/cysignals
cd cysignals
pip install . --user
```