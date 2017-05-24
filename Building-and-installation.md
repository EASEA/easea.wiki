## Thanks for using EASEA.

### Requirement
EASEA required you to have flex and bison installed:
```
$ sudo apt-get install flex bison 
```

In order to have a working grapher, java jre 1.6 is required. Without it, an error appears at the start of easea's compiled programs but can be safely ignored.

EASEA had been compiled and tested with those following compilers:
* Gcc 4.4 to 4.8.2
* Clang 3.0 to 3.3
* Mingw-gcc 4.8.2
* CUDA SDK > 4.1

### Easea can be build using two method.

1) By GNU Makefile:
```
$ make
$ . install.sh [local]
```

2) By CMake:
```
$ cmake .
$ make
$ . install.sh [local]
```
"." is equivalent to "source".

Easea can either be installed locally without special permission or in /usr/local/ with root permissions.

### Usage
Once installed, one can test its installation by compiling easea test programs
in examples/ :
```
$ cd examples/weierstrass
$ easea weierstrass.ez
$ make
$ ./weierstrass
```

To print all options available type:
```
$ ./weierstrass --help
```

To test the CUDA version <br>
(Need the CUDA developper kit found at https://developer.nvidia.com/cuda-downloads ):
```
$ easea -cuda weierstrass.ez
$ ./weierstrass
```
### Documentation
For additional help and documentation about the EASEA platform, please refers to the main wiki <br>
http://easea.unistra.fr/

To get the latest version of EASEA, git clone this repository or the sourceforge one : <br>
git clone git://git.code.sf.net/p/easea/code easea-code

That's all !