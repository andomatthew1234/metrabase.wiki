# Installation of Metrabase

### Standard Installation (Recommended)
1.  Navigate to the [Latest Release](https://github.com/andomatthew1234/metrabase/releases) page.
2.  Download the latest installer of Metrabase. An example of Metrabase 1.1.0 could be - `Metrabase-Setup-1.1.0.exe`.
3.  Run the installer. (Note: As of right now, metrabase requires admin to install. Make sure you have admin perms before installing.)
4.  Follow the branded and fast setup wizard to complete the installation.

### Development enviroment kit releases
If you are running from source or building your own version, ensure you have the following:
* **Node.js:** For the Electron frontend.
* **Python 3.x:** Required to run the core capture engine.
* **FFmpeg:** Ensure FFmpeg is added to your System PATH for media merging/conversion.
Then, select an installation version in [releases](https://github.com/andomatthew1234/metrabase/releases) page. Download it and extract the folder. Then, install npm in the folder with npm install electron --save-dev. Customise your installer, then run npm run build to build the installer.

> [!TIP]
> If the installer fails to build or "File in Use" errors appear during development, ensure any instances of Metrabase are closed and temporarily disable OneDrive syncing on your project folder.
