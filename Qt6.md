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