### Dependencies:
Cython >=0.18  
TA-Lib >=0.4:  
> [OSX] brew install ta-lib  
> [Linux] [download](http://prdownloads.sourceforge.net/ta-lib/ta-lib-0.4.0-src.tar.gz), untar, ./configure, make, [sudo] make install  
> [Windows] [download](http://prdownloads.sourceforge.net/ta-lib/ta-lib-0.4.0-msvc.zip) and unzip to "C:\ta-lib"  
Note:
```
If you build ``TA-Lib`` manually using ``make -jX``, the build will fail but it's OK!
Simply rerun ``make -jX`` followed by ``[sudo] make install`` and it will work as expected.
```

### Install From PyPI:

```
$ easy_install TA-Lib
```

### Build and Install From Git:

```
git clone git://github.com/mrjbq7/ta-lib.git
cd ta-lib
$ [sudo] python setup.py install
```

### Install From binstar (Conda): https://conda.binstar.org/peter/linux-64
To use a package from this index either "conda install package" (get conda) or download, unpack and "conda install" it. Browse all packages or use the search box above. 

