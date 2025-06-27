# Setup (Windows 10 or 11)

- Install Debugging Tools for Windows ([https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/))
  - cdb.exe is utilized for debugging CMake and MSVC projects.
  - You do not need to install the full SDK, only the debugging tools.

- Install Qt Creator ([https://www.qt.io/product/development-tools](https://www.qt.io/product/development-tools))

- Install required libraries through the Qt Maintenance Tool

# WebView

## Setup

- Install Qt WebEngine extension

- Install Qt Additional libraries: Qt WebView (Qt Positioning is required for MSVC projects)

- Verify minibrowser example works

INFO: The webview only works in windows through MSVC.

# Debugging

To be able to debug MSVC applications, enable the following in Qt Maintenance Tool

- Qt -> {Qtversion} -> Qt Debug Information Files

- Qt Creator -> CDB Debugger support

Make sure to include the CDB debugger under Edit -> Preferences -> Kits -> MSVC version (usually autodetected)

# Deploying

On Windows (MSVC):

- Use windeployqt6 (By default under ```C:\Qt\{version}\msvc{version}_{architecture}\bin\```)
  - If using QML files, utilize ```--qmldir``` option pointing to the directory containing the QML files.
  - Necessary to point to the path of the release version of your application compiled through QtCreator.

On Linux:

- Use CQtDeployer ([https://github.com/QuasarApp/CQtDeployer](https://github.com/QuasarApp/CQtDeployer))
  - If using qmake, utilize ```-qmake``` option pointing to the path of the qmake executable.
  - If using QML files, utilize ```-qmlDir``` option pointing to the directory containing the QML files.
  - Necessary to point to the binary release version compile through QtCreator utilizing ```-bin``` option.

## Building

- QMake (```Qt/{Qtversion}/{compiler}/bin/qmake```)
  - Requires a project file (```.pro```) and creates Makefiles automatically from the project file.

-CMake (```Qt/Tools/CMake_64/bin/cmake```)
  - Requires manually created CMakeLists.txt in every folder you have source files.
  - Usually makes use of Ninja generator for parallel and speed improvements in cross-platform projects.
  - Usage for windows projects (assumes building in the ```build``` directory):
    ```
    cmake.exe -DCMAKE_PREFIX_PATH=C:\Qt\6.9.1\msvc2022_64 -S . -B build
    cmake.exe --build build
    ```