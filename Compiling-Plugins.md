## 4 COMPILING PLUGINS 
After compilation, the plugin appears in the list of plugins available to export from Gideros Studio.

X.x corresponds to your version of QT ! 

On PC : Open the console msys2_shell.cmd (cd to the folder, « gideros »).
On MAC : Open a Terminal (cd to the folder « gideros ») 

### 4.1 Qt plugin (On PC)
```bash
make –f scripts/Makefile.gid nameOfPlugin.qtplugin 
```
Then :  
 ```bash
 make –f scripts/Makefile.gid nameOfPlugin.qtplugin.install
 ```
= bin folder and file gplugin in folder Buid.Win/All Plugins/nameOfPlugin/ 

### 4.2 Android (On PC)
```bash
make –f scripts/Makefile.gid nameOfPlugin.androidplugin 
```
Then :  
 ```bash
 make –f scripts/Makefile.gid nameOfPlugin.androidplugin.install
 ```
= bin folder and file gplugin in folder Buid.Win/All Plugins/nameOfPlugin/ 

Go to EXPORTING Android plugin

### 4.3 winRT (On PC) 
 ```bash
 make –f scripts/Makefile.gid nameOfPlugin.winrtplugin 
 ```
Then : 
```bash
make –f scripts/Makefile.gid nameOfPlugin.winrtplugin.install 
```
= bin folder and file gplugin in folder Buid.Win/All Plugins/nameOfPlugin/ 

Go to EXPORTING winRT plugin 

### 4.4 Plugin iOS (On MAC) 
```bash
make –f scripts/Makefile.gid nameOfPlugin.iosplugin 
```
Then : 
```bash
make –f scripts/Makefile.gid nameOfPlugin.iosplugin.install
```
= bin folder and file gplugin in folder Buid.Mac/All Plugins/nameOfPlugin/ 

Go to EXPORTING iOS plugin 