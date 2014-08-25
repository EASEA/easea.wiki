## Merci pour votre utilisation d'EASEA

### Mac OSX
Installez la dernière version de Xcode et le Command-Line Tools for Xcode ( https://developer.apple.com/xcode/downloads/ )
ou installer Macports (https://www.macports.org/ ) et les packages suivants:
```
$ sudo port install flex bison
$ sudo port install cmake
```

###Prérequis
Il vous faut un compilateur C++ à jour tel que GCC(g++) ou CLANG(clang++).
EASEA a besoin de flex et bison. 
```
$ sudo apt-get install flex bison 
```
Pour avoir un graphique des l'évolutions de l'algorithme, la java jre 1.6 est requise. Sans cette dépendance une erreur est émise au lancement des programmes compilé par EASEA mais peut être ignorée:
```
$ sudo apt-get install openjdk-6-jre
```

EASEA a été testée et compilée avec les compilateurs suivants:
* Gcc 4.4 to 4.8.2
* Clang 3.0 to 3.3
* Mingw-gcc 4.8.2
* CUDA SDK > 4.1

### EASEA peut être compilée selon deux méthodes:
La méthode préférée est d'utiliser cmake
```
$ sudo port install cmake
```
1) Par GNU Makefile:
```
$ make
$ . install.sh [local]
```

2) Par CMake:
```
$ cmake .
$ make
$ . install.sh [local]
```
"." est équivalent à la commande  "source".

EASEA peut aussi bien être installée localement sans permissions spéciales avec l'argument "local" ou par défaut dans /usr/local/ avec les permissions root.

### Utilisation
Une fois installé, on peut testé le déploiement en compilant un exemple dans examples/ : 

```
$ cd examples/weierstrass
$ easea weierstrass.ez
$ make
$ ./weierstrass
```

Ou en lançant les test de non-régression (certain test nécessite une carte NVIDIA et le CUDA SDK)

```
$ cd examples/
$ ./regression.sh
```  
Pour afficher toute les options disponible du programme à l'éxecution:
```
$ ./weierstrass --help
```

Pour tester la version CUDA <br>
(Une carte NVIDIA et le SDK https://developer.nvidia.com/cuda-downloads ):
```
$ easea -cuda weierstrass.ez
$ ./weierstrass
```
### Documentation
Pour de l'aide et des info complémentaire sur la plateforme EASEA, référez-vous au wiki principal <br>
http://easea.unistra.fr/

Pour avoir la dernière version d'EASEA, clonez ce dépôt ou récuperez le .zip .