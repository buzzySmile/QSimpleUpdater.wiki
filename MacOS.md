# How to deploy on MacOS

Let's view to example application as ordinary case

##1. Add QSimpleUpdater as a module to main project
```
include($$PWD/../qsimpleupdater.pri)
```
##2. Setting up code
a. add dependency
```c++
#include <QSimpleUpdater>
```
b. set the application version manually or from QCoreApplication if it set before
```c++
updater->setApplicationVersion(QCoreApplication::applicationVersion());
```
c. Tell the updater where it should download the changelog, current version and download link data
```c++
updater->setChangelogUrl("https://raw.githubusercontent.com/buzzySmile/QSimpleUpdater/master/example/remote_hosting/CHANGELOG");

updater->setReferenceUrl("https://raw.githubusercontent.com/buzzySmile/QSimpleUpdater/master/example/remote_hosting/CURRENT_VERSION");
```
d. check for updates whenever you want
```c++
updater->checkForUpdates();
```
##3. Prepare file updater. 
File updater is a tool that will replace old version binary with new downloaded version.

Build updater.xcodeproj natively using your version of sdk and gcc
```bash
$ xcodebuild \
    -sdk macosx10.10 \
    -project updater.xcodeproj/ -configuration Release -target updater \
    ARCHS=x86_64 ONLY_ACTIVE_ARCH=YES MACOSX_DEPLOYMENT_TARGET=10.10 GCC_VERSION=com.apple.compilers.llvm.clang.1_0
```
it puts compiled file to the same folder
```
./Updater/mac/Release/example.app/Contents/Frameworks/updater
```
Or use XCode
##4. Build your main project to bundle
Typical folder structure of OS X bundle
```
[example.app]
  └── [Contents]
      ├── [MacOS]
      │   └── example
      ├── [Resources]
      │   └── empty.lproj
      ├── PkgInfo
      └── Info.plist
```

##5. Integrate *file updater* 
Put *updater* to ```example.app/Contents/Frameworks```. 
You have to make this folder structure
```
[example.app]
  └── [Contents]
      ├── [Frameworks]
      │   └── updater
      ├── [MacOS]
      │   └── example
      ├── [Resources]
      │   └── empty.lproj
      ├── PkgInfo
      └── Info.plist
```

##6. That's it! 
During update process *update downloader* put new files to ```example.app/Contents/MacOS/updates```
```
[example.app]
  └── [Contents]
      ├── [Frameworks]
      │   └── updater
      ├── [MacOS]
      │   ├── example
      │   └── [updates]
      │       └──  example
      ├── [Resources]
      │   └── empty.lproj
      ├── PkgInfo
      └── Info.plist
```
*File updater* replace old file and clean updates

#**IMPORTANT!**
If you use dynamic qt build and going to package you app using the Mac deployment tool (*QTDIR/bin/macdeployqt*) be aware the next.
Macdeployqt include qt dependences (like QtCore, etc.) inside mac app bundle and **edit binary of your application** according to this new dependency paths.
Be sure you put correct update binary to remote hosting.  
