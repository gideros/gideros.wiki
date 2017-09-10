## 4 COMPILING PLUGINS 
After compilation, the plugin appears in the list of plugins available to export from Gideros Studio.

X.x corresponds to your version of QT ! 

On PC : Open the console msys2_shell.cmd (cd to the folder, « gideros »). Z_z corresponds to the mingw version installed with Qt, in the Tools section (QTX.x/Tools/mingwZ_z) 

On MAC : Open a Terminal (cd to the folder « gideros ») 

### 4.1 Android (On PC)
```bash
/c/QTX.x/Tools/mingwZ_z/bin/mingw32-make –f scripts/Makefile.gid nomDuPlugin.androidplugin
```
or with pacman installed make: 
```bash
make –f scripts/Makefile.gid nomDuPlugin.androidplugin 
```
Then : 
```bash
/c/QTX.x/Tools/mingwZ_z/bin/mingw32-make –f scripts/Makefile.gid nomDuPlugin.androidplugin.install
```
 or with pacman installed make: 
 ```bash
 make –f scripts/Makefile.gid nomDuPlugin.androidplugin.install
 ```
= bin folder and file gplugin in folder Buid.Win/All Plugins/nomDuPlugin/ 

Go to EXPORTING Android plugin

### 4.2 winRT (On PC) 
```bash
/c/QTX.x/Tools/mingwZ_z/bin/mingw32-make –f scripts/Makefile.gid nomDuPlugin.winrtplugin
```
 or with pacman installed make: 
 ```bash
 make –f scripts/Makefile.gid nomDuPlugin.winrtplugin 
 ```
Then : 
```bash
/c/QTX.x/Tools/mingwZ_z/bin/mingw32-make –f scripts/Makefile.gid nomDuPlugin.winrtplugin.install
```
or with pacman installed make: 
```bash
make –f scripts/Makefile.gid nomDuPlugin.winrtplugin.install 
```
= bin folder and file gplugin in folder Buid.Win/All Plugins/nomDuPlugin/ 

Go to EXPORTING winRT plugin 

### 4.3 Plugin iOS (Sur MAC) 
```bash
make –f scripts/Makefile.gid nomDuPlugin.iosplugin 
```
Then : 
```bash
make –f scripts/Makefile.gid nomDuPlugin.iosplugin.install
```
= bin folder and file gplugin in folder Buid.Mac/All Plugins/nomDuPlugin/ 

Go to EXPORTING iOS plugin 