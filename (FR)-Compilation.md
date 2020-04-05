La procédure est identique à celle de tout PVR.

Il faut tout d'abord cloner les deux projets :
* `git clone -b 18.6-Leia https://github.com/xbmc/xbmc.git kodi`
* `git clone -b Leia https://github.com/aassif/pvr.freebox.git`

En l'état, il faut ajouter la ligne suivante à la fin de `CMakeLists.txt` :\
`set_property(TARGET pvr.freebox PROPERTY CXX_STANDARD 17)`

Puis configurer le projet :
* `ROOT=$PWD`
* `cd pvr.freebox`
* `mkdir build`
* `cmake
    -DADDONS_TO_BUILD=pvr.freebox
    -DADDON_SRC_PREFIX=$ROOT
    -DCMAKE_BUILD_TYPE=Release
    -DCMAKE_INSTALL_PREFIX=$ROOT/kodi/addons
    -DPACKAGE_ZIP=1
    $ROOT/kodi/cmake/addons`

Et enfin le compiler :\
`make package-addons`

L'archive générée se situera dans le répertoire `pvr.freebox-prefix/src/pvr.freebox-build`.