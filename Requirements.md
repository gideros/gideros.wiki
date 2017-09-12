1 REQUIREMENTS
---

#### 1.1 (PC) Install Android Studio and NDK 

	https://developer.android.com/studio/index.html
    https://developer.android.com/ndk/downloads/index.html 

#### 1.2 (PC) Install Visual Studio
    https://www.visualstudio.com/downloads/

#### 1.3 (MAC) Install Xcode 
    https://itunes.apple.com/fr/app/xcode/id497799835?mt=12

#### 1.4 (PC) Install console MSYS2 
    https://msys2.github.io/ 

Double click on the downloaded file and follow instructions. 

Open MSYS2 shell: msys2_shell.cmd
```bash
pacman –Sy pacman
pacman –Syu
pacman –Su
pacman –S tar
pacman –S zip
pacman –S git
pacman –S base-devel
```

#### 1.5 Install QT 
    https://www.qt.io/download-open-source/

When installing, expand the tree view and ensure you are installing the MinGW child option of the Qt 
version checkbox, as well as the MinGW option in the Tools section. 

Double click on the downloaded file and follow instructions.   
(MAC) Move the created folder into your user account folder 

#### 1.6 Install QScintilla 
    https://www.riverbankcomputing.com/software/qscintilla/download 
Double click on the downloaded file and follow instructions.

(PC) Unzip the file into the folder of your choice. 

(MAC) Move the created folder into the Applications subfolder of your home directory. 

(PC) Open MSYS2 shell 

(MAC) Open a terminal window 

(MAC) On the first install:
```bash
sudo xCodebuild –license 
quit
agree
```
##### (MAC) WARNING ! if you use QScintilla 2.9.4 and QT 5.7 : 
You need to change two files from QScintilla : 

QScintilla_gpl-2.9.4/Qt4Qt5/qsciscintilla.cpp 

QScintilla_gpl-2.9.4/Qt4Qt5/Qsci/qsciscintilla.h 

See https://github.com/opencor/opencor/commit/70f3944e36b8b95b3ad92106aeae2f511b3f0e90 


##### With the command line, go to Q4Qt5 subfolder of QScintilla : 
Assuming X.x is your QT version, do the following : 

On PC :

Y_y corresponds to the MinGW version that was installed with QT (QTX.x/X.x/mingwY_y). 

Open QT shell from here, (Y_y) being the MinGW version of your QT installation:

C:\Users\...\AppData\Roaming\Microsoft\Windows\StartMenu\Programs\Qt\X.x\MinGWY_y (32-bit) 

(If needed, check the path in QTX.x/X.x/mingwY_y/bin/qtenv2.bat) 

Navigate to Qt4Qt5 subfolder from QScintilla with ‘cd’ command, then type :
```bash
qmake qscintilla.pro 
mingw32-make 
mingw32-make install 
```

On Mac:
```bash
~/Qt/X.x/clang_64/bin/qmake qscintilla.pro 
make 
make install 
```

#### 1.7 Install emscripten
    http://kripken.github.io/emscripten-site/

You need this is you want to build for HTML5.

#### 1.8 Install Git 
    http://git-scm.com/downloads 
    
(PC) Double click on the downloaded file. 

(MAC) Ctrl + right click, open with « Install program.app » Follow instructions keeping default values as they are. 

(PC) open git-bash.exe console 

(MAC) open a terminal window 
```bash
git config –global user.name "your git login" 
git config –global user.email "your git email"
```

#### 1.9 Install Gideros

##### 1.9.1 Fetch gideros source code 
(PC) open git-bash console 

(MAC) open a terminal

Navigate to the folder where you into to work.

    git clone https://github.com/gideros/gideros 
 
##### 1.9.2 Configure scripts 
Make a copy of the file gideros/scripts/Makefile.def.example, rename it into Makefile.def and update the file copy according to your installation. Ensure that the QT\_ARCH and QT_TOOLSARCH paths are formatted correctly according to your Qt install directory structure (see below that they are named differently by Qt).

**Example**: 

On PC:
```bash
QTBASEDIR=/c/Applications/QT/QT58
QT_ARCH=mingw53_32        
QT_TOOLSARCH=mingw530_32 
QT5ICUVER=54 #Deprecated stuff 
QTVER=5.8
```

For Android:
```bash
NDKBUILD=cmd //c /c/Applications/ANDROID_NDK/android-ndk-r10e/ndk-build.cmd 
JAVA_HOME=C:/Program\ Files/Java/jdk1.8.0_92 
ANT_HOME=C:/Applications/APACHE_ANT/apache-ant-1.9.7 
ANDROID_HOME=C:/Applications/ANDROID_SDK/android-sdk 
```

For WinRT:
```bash
FXC="/c/Program Files (x86)/Windows Kits/8.1/bin/x86/fxc.exe" 
MSBUILD="/c/Program Files (x86)/MSBuild/14.0/Bin/MSbuild.exe" 
```

For html5:
```bash
EMSDK_PREFIX=cmd /c/emscripten
CRUNCHME=crunchme-win32.exe
```

On MAC: 
```bash
QTBASEDIR=~/Qt QT_ARCH=clang_64 
QT_TOOLSARCH=clang_64 
QTVER=5.8 
QT5ICUVER=54 #deprecated stuff 
```
