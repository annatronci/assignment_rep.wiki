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

* 0_app/scTouv_toolkit/
* ├── houdini_tool/
* │   ├── img/
* │   │   ├── SCtoUV.png
* │   │   ├── shelfIcon.png
* │   │   └── scTouv.ui       ← Qt UI layout
* ├── shelf/
* │   └── SCtoUV.shelf         ← Houdini shelf tool definition
* ├── startup/
* │   └── pythonrc.py          ← Runs at Houdini startup
* ├── install_and_launch.bat   ← Batch file to set up and launch Houdini
* ├── qt_test_scTouv.py        ← Main Python script for the Houdini UI/tool logic
