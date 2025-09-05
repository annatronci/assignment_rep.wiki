# 👩‍💻 Developer Guide — `scTouv_toolkit`

> Version: `0.0.1`  
> Author: *Anna Tronci*  
> Last updated: July 23, 2025  
> Requirements: `hou`, `PySide2` or `PySide6`, `QtWidgets`, `QtUiTools`, `QtCore`, `QtGui`

---

## 🔧 Overview

`scTouv_toolkit` is a Qt-based app integrated in Houdini that allows artists and TDs to:
- Import scanned geometry
- Check if UVs are present
- Export as `.fbx`, `.abc`, or `.usd`

---

## 📁 Project Structure

## 📁 Project Structure
```
5_app/
└── scTouv_toolkit/
    ├── __pycache__/
    ├── houdini_tool/
    │   ├── __pycache__/
    │   │   └── qt_test_scTouv.cpython-311.pyc
    │   ├── img/
    │   │   ├── quad_remesh.jpg
    │   │   ├── SCtoUV.png
    │   │   └── shelfIcon.png
    │   ├── config.json
    │   ├── qt_test_scTouv.py          ← Main Python script for the Houdini UI/tool logic
    │   └── scTouv.ui                  ← Qt UI layout
    ├── shelf/
    │   └── SCtoUV.shelf               ← Houdini shelf tool definition
    ├── startup/
    │   └── pythonrc.py                ← Runs at Houdini startup
    ├── install_and_launch.bat         ← Batch file to set up and launch Houdini
    ├── Mac_NOTES
    ├── scTouc.qrc
    └── install_and_launch_mac.sh
```

---
## 🔄 Installation & Launch

To install and run the app in Houdini:

1. Clone the repo or copy the folder `scTouv_toolkit` to your project location.
2. Run the startup script:

---
## 🧩 How It Works

- `qt_test_scTouv.py`: Builds the UI and Houdini node network.
- `scTouv.ui`: Created with Qt Designer. Defines the layout and button connections.
- `pythonrc.py`: Runs at Houdini startup to ensure initialization and shelf/tool availability.
- `SCtoUV.shelf`: Defines the shelf button that triggers the UI.

---
## 🛠️ Development Tips

- UI edits should be done in `scTouv.ui` using Qt Designer.
- Use `pyside2-uic` or `pyside6-uic` to preview and convert `.ui` if necessary.
- Icons are located in `img/` and must be referenced correctly in `.qrc` or code.
- Run Houdini from the batch file to ensure environment setup is correct.

---
## 🧪 Debugging

- If the UI doesn't appear:
  - Check that `qt_test_scTouv.py` is loading via the shelf button.
  - Verify Houdini starts with the correct `pythonrc.py`.

- If icons don't load:
  - Check the relative path in `.qrc` and `.ui` files.


