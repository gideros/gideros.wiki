3 CREATING PLUGINS
---

You can use the file in gideros/plugins/exampleplugin/ to follow this guide.

As a learning exercise, the example plugin generates two type of events:

- _STATE on start and on stop
- _WIFI after starting (number of wifi networks scanned, if the scan was authorised or not on the platform, the fixed list of necessary permissions, the variable list of permissions which we will verify).


### 3.1 File .gplugin 

Create a folder with the name of the plugin in gideros/plugins/

Content of file gideros/plugins/exampleplugin/exampleplugin.gplugin :

Enter the name of the plugin and its description.
```xml
<plugin  
name="Exampleplugin"  
description="description of the plugin"> 
</plugin>
```
This file will be edited for each new platform to implement (see following).
It contains all the instructions required to export the plugin from Gideros Studio.

### 3.2 Common platform files 

Create the subfolder gideros/plugins/exampleplugin/source/ 

Create the subfolder ../source/common/ 

#### 3.2.1 File binder.cpp : 
Content of file ..source/common/examplepluginbinder.cpp :

Explanations of the bottom of the file :
- Plugin registration data (« REGISTER »).
- Plugin initialization function (« g_initializePlugin »). 
- Plugin deinitialization function (« g_deinitializePlugin »). 

Explanation of the top of the file :
- References of possible events* (« EXAMPLEPLUGIN\_STATE », « EXAMPLEPLUGIN_WIFI »).
- Plugin class and inheritance (« Exampleplugin : public GEventDispatcherProxy »). 
- Function* (« start ») for Lua to call to start the platform specific code.
- Function* (« stop ») for Lua to call to end the platform specific code.
- Function* (« test ») for Lua to call to test binding platform specific code, pushing the return value to the Lua stack and returning a value to the Lua function (« test_lua »). This function « test » will return a boolean
- Function* (« gexampleplugin_dispatch ») to send data from Lua events.

- The function to load the plugin (« loader ») which : 
    - List the functions and their references to call from Lua (« ‘‘test_lua’’, test »). 
    - Calls the initialize function from the platform specific file (« exampleplugin::init( »). 
    - Creates the class (« Exampleplugin ») with function references in parameters. 
    - Pushes the class instance to the Lua stack. 
    - Pushes possible events and their references to the Lua stack

#### 3.2.2 File binder.h : 
Content of file ..source/common/examplepluginbinder.h :  

- Enum of possible events* (« enum »). 
- The structs of data sent by the events (« struct »). 
- The function to dispatch the events (« gexampleplugin_dispatch »). 
- The plugin namespace (« exampleplugin »). 
- List of functions in the platform specific file (« init », « deinit », « start », « stop », « test_binder »). 


### 3.3 Platform specific files

#### 3.3.1 Android (Sur PC) : 

Create subfolder gideros/plugins/exampleplugin/source/Android 

Create subfolder ../Android/jni 

Create subfolder ../Android/src/com/giderosmobile/android/plugins/exampleplugin/ 
 
##### Contents of file ../Android/jni/gexampleplugin.cpp :

Explanation of bottom of the file : 

- Functions defined and implemented in binder.h and binder.cpp (« exampleplugin::test_binder() »). 
- These functions will call the class specific functions (« _gexampleplugin->test_plugin() »).
- Native Java functions that can send Java data to class specific functions.

Explanations from the top of the file:

- The platform specific class (« GExampleplugin »). 
- The class constructor defines the identifiers of the Java methods (« ArrayList_size_id »). 
- Java method signatures (‘‘method name’’, ‘’ (parameter types) return type’’). 
- Class specific functions (« start() ») which can call the Java methods (« start_java() ») 
- They can also return data in binder.cpp functions* (« test_plugin() ») . 

They can also use structs defined in binder.h to return events (« onStateReceived() ») in callback functions (« callback ») which will call the event handling function from binder.cpp (« gexampleplugin_dispatch(type, event) »). 
 
#### Contents of file ../Android/jni/Android.mk :

- References gideros libs (« .so »).
- References platform specific files (« gexampleplugin.cpp »). 
 
#### File ../Android/jni/Application.mk

#### Content of file ../Android/src/../plugins/exampleplugin/GExamplePlugin.java :

- References __package_._
- The Java class (« GExamplePlugin »). 
- Required Java methods (« onCreate », « onDestroy », « start_java », « stop_java », « test_java »). 
- Optional Java methods (« onPause », onResume »). 
- Java methods used in gexampleplugin.cpp (« getPermissionsChecked_java »). 
- Native Java methods (« onState ») to call from .java which then call the native methods defined in the file gexampleplugin.cpp. 

#### Modify the file gideros/plugins/exampleplugin/exampleplugin.gplugin and add :
 
- Android Studio export instructions 
- Reference to plugin (« exampleplugin »). 
- Reference to .java files (« GExampleplugin »). 
- Reference to required services (« <service> »).
- Reference to required receivers (« <receiver> »). 
- Reference to required permissions (« <uses-permission> »). 

Go to COMPILATION: Android Plugin 
 
#### 3.3.2 winRT (On PC) : 

Create a subfolder gideros/plugins/exampleplugin/source/winRT 

(TODO: add details) 

Passez au point COMPILATION Plugin winRT 
 
#### 3.3.3 iOS (On MAC) : 

Create a subfolder gideros/plugins/exampleplugin/source/iOS 

(TODO: add details) 

Passez au point COMPILATION Plugin iOS   
 
 
 