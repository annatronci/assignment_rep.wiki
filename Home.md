# Version 1.0 - OLD Release
<img width="300" height="169" alt="SCtoUV" src="https://github.com/user-attachments/assets/39b63be5-91a8-4286-b55c-d13b7237eaaa" />

### SCtoUV – Houdini Retopo + UV Transfer Tool
### Author: Anna Tronci
### Version: 1.0
### Date: June 2025

# Introduction
SCtoUV is a custom Houdini tool that helps artists:
- Import high-res scanned geometry
- Auto-retopologize it with Quad Remesher
- Match and transfer UVs from the original geometry
- Export the result to FBX, Alembic, or USD


# Features
- Custom Qt-based interface with import/export buttons
- Built as a Houdini shelf tool for quick access
- Automatically loads on Houdini startup
- Fully portable and cross-version compatible

# Installation 
1. Unzip the `scTouv_toolkit` folder to any drive
2. Double-click `install_and_launch.bat`(WINDOWS)
3. On terminal `install_and_launch.sh` from folder directory “scTouv_toolkit_LINUX” (LINUX)
4. Houdini will start with the tool installed

# Usage
- Use the shelf button labeled **SC to UV**

![SCtoUV Guide](https://github.com/user-attachments/assets/9bc0df5f-e32f-483b-9ea0-1b0f90b72d03)
![SCtoUV Guide_1](https://github.com/user-attachments/assets/57f4275b-0c08-4b3b-8c30-3e6cb83db0f8)
---
- Click "Import" to load a geometry file

![SCtoUV Guide_2](https://github.com/user-attachments/assets/e7b85336-ea49-4073-bc28-b4fface08ce2)
---
- Once you imported you can  go inside node network and set “Target Quad Count”

![SCtoUV Guide_3](https://github.com/user-attachments/assets/683a3fcb-0f0f-4be2-8346-870167c12f61)
---
- Export to FBX / Alembic / USD as needed
---
![SCtoUV Guide_4](https://github.com/user-attachments/assets/07ac9ae9-74f0-4f18-a0e4-44e70a1fe7e9)




