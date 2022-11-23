## On Windows

1. **Download an editor.** (Skip this or if you need a special editor for edit codes) I prefer [Sublime Text](https://www.sublimetext.com/download_thanks?target=win-x64), an pure editor. You also can install an IDE.
2. **Install MinGW Package Installer.** Open [this link](https://sourceforge.net/projects/mingw/) to and click `download`, when downloaded, run the installer and choose the option `g++` when installing.
3. **Add path variables.** Copy the address of the `bin` folder. That in most cases will be `C:\MinGW\bin`. Go to `Control Panel\System and Security\System`. Then follow the steps.
    1. Click `Advanced system settings`.
    2. Go to `Environment variables`.
    3. Search `Path` in system variable.
    4. Click `edit`. In `variable value`, give a `;` at the end and then paste the address of the `bin` folder that was copied earlier. Confirm it by clicking OK.
4. **Test it.** Write a program a compile it *or* type `g++ -v` in cmd to check the g++ version.