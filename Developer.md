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

* scTouv_toolkit/
* ├── qt_test_scTouv.py # main script
* ├── houdini_tool/
* │ ├── scTouv.ui # UI created in Qt Designer
* │ └── img/
* │ └── SCtoUV.png # image/logo
* ├── install_and_launch.sh # startup script (Linux)
* └── startup/
* └── pythonrc.py # runs the tool at Houdini startup

