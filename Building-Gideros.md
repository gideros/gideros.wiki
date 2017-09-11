2 BUILDING GIDEROS 
---

### 2.1 Compilation on PC :

Open MSYS2 shell (msys2_shell.cmd). Standard compilation is 32 bit so use a 32 bit shell if using pacman installed make to match the bitness of the QScintilla build. Make sure you have installed the necessary build tools in MSYS2 using pacman, as detailed in [Requirements](Requirements).

Navigate to gideros folder 
 
#### 2.1.1 Build QT tools : 
```bash
/c/QTX.x/Tools/mingwZ_z/bin/mingw32-make –f scripts/Makefile.gid qtapp.install
```
or with pacman installed make: 
```bash
make –f scripts/Makefile.gid qtapp.install
```
= files GiderosStudio.exe, GiderosPlayer.exe, GiderosTexturePacker.exe (…) in Build.Win folder 

#### 2.1.2 Android: 
```bash
/c/QTX.x/Tools/mingwZ_z/bin/mingw32-make –f scripts/Makefile.gid android.install 
```
or with pacman installed make: 
```bash
make –f scripts/Makefile.gid android.install 
```
= file GiderosAndroidPlayer.apk in folder Build.Win/Players 

#### 2.1.3 winRT: 

*If necessary :*

 Open the solution, gideros/winRT_example/giderosgame.sln in Visual Studio. Check that the SQLite version for Windows and Windows Phone is up to date. Save and close the solution. 

```bash
/c/QTX.x/Tools/mingwZ_z/bin/mingw32-make –f scripts/Makefile.gid winrt.install 
```
or with pacman installed make: 
```bash
make –f scripts/Makefile.gid winrt.install 
```
= file _bundle.appxupload in folder Build.Win/Players/WinRT 

#### 2.1.4 win32: 
```bash
/c/QTX.x/Tools/mingwZ_z/bin/mingw32-make –f scripts/Makefile.gid win32.install 
```
or with pacman installed make:  
```bash
make –f scripts/Makefile.gid win32.install 
```
= files in folder TODO: what folders?
 
#### 2.1.5 html5: TODO: verify
```bash
/c/QTX.x/Tools/mingwZ_z/bin/mingw32-make –f scripts/Makefile.gid html5.install 
```
or with pacman installed make:
```bash
make –f scripts/Makefile.gid html5.install
```
= files in folder 

#### 2.1.6 Plugins: 
```bash
/c/QTX.x/Tools/mingwZ_z/bin/mingw32-make –f scripts/Makefile.gid bundle.win 
```
or with pacman installed make: 
```bash
make –f scripts/Makefile.gid bundle.win 
```
Temporary errors to be fixed :  

    A symbolic link could not be created to « Versions/Current/GoogleMobileAds
    A symbolic link could not be created to « Versions/Current/Headers 

= folder bin and file gplugin in folder Build.Win/All Plugins 

### 2.2 Compilation on Mac : 
Open Terminal.  

cd to the folder « gideros » 

#### 2.2.1 QT : 
```bash
make -f scripts/Makefile.gid qtapp.install 
```
= GiderosStudio.exe, GiderosPlayer.exe, GiderosTexturePacker.exe (…) dans dossier Build.Mac 

#### 2.2.2 iOS : 
```bash
make -f scripts/Makefile.gid ios.install 
```
= GiderosiOSPlayer.zip in folder Buid.Mac/Players 

#### 2.2.3 Plugins: 
```bash
make -f scripts/Makefile.gid bundle.mac 
```
= folders bin and files gplugin in folder Buid.Mac/All Plugins 
 
