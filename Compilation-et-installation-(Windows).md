## Merci pour votre utilisation d'EASEA

###Prérequis
Il vous faut un compilateur C++ à jour tel que GCC(g++) ou CLANG(clang++).
EASEA a besoin de flex et bison. 

###Mise en place de minGW et dépendances nécessaires
Téléchargez le .zip d'EASEA et dézippé-le.
EASEA fonctionne sous windows à travers minGW ( http://www.mingw.org/ ).

Installez minGW à la racine de votre disque C:\\\\ (paramètre par défaut).
Pendant l'installation choisissez les packages additionels suivant: 

* mingw32-base
* mingw32-gcc-g++
* mingw32-gcc
* mingw32-make
* mingw32-flex
* mingw32-bison
* mingw32-pthreads-w32
* msys-base


###MSYS
Lancez le terminal MSYS, par défaut C:\MinGW\msys\1.0\msys.bat .

Dans le terminal MSYS, allez dans le répertoire d'EASEA (cd /C/Users/[nomUtilisateur]/downloads par défaut dans le cas de téléchargement du .zip ) et placez les fichiers spécifique à windows dans le dossier libeasea/ :
```
$ cd easea/
$ cp libeasea/win32/inet_pton.cpp libeasea
````
Le graphique des l'évolutions de l'algorithme n'est malheureusement pas disponible sous windows pour le moment. Il sera intégré prochainement.

EASEA a été testée et compilée avec les compilateurs suivants:
* Gcc 4.4 to 4.8.2
* Clang 3.0 to 3.3
* Mingw-gcc 4.8.2
* CUDA SDK > 4.1

### Compilation

1) Par GNU Makefile:
```
$ make
$ make install
```


### Utilisation
Une fois installé, on peut testé le déploiement en compilant un exemple dans examples/ : 

```
$ cd examples/weierstrass
$ easea weierstrass.ez
$ make -f weierstrass.mak 
$ ./weierstrass
```


Pour afficher toute les options disponibles du programme à l'exécution:
```
$ ./weierstrass --help
```

Pour tester la version CUDA <br>
(Une carte NVIDIA et le SDK https://developer.nvidia.com/cuda-downloads ):
```
$ easea -cuda weierstrass.ez
$ make -f weierstrass.mak
$ ./weierstrass
```

### Documentation
Pour de l'aide et des info complémentaire sur la plateforme EASEA, référez-vous au wiki principal <br>
http://easea.unistra.fr/

Pour avoir la dernière version d'EASEA, clonez ce dépôt ou récupèrez le .zip .