# Usage & Frequently Asked Questions

### 🚀 How to Download
1.  **Paste Link:** Copy a URL from your browser and paste it into the main input field.
2.  **Select Mode:** Choose between **MP4 Video** or **MP3 Audio**.
3.  **Toggle Radio/Playlist:** If your link is part of a playlist or a long-form radio stream, flip the **"Download Full Playlist"** toggle.
4.  **Add to Queue:** Click **"Add to Queue"**. A Windows folder picker will appear—select your destination, and the download will begin!

---

### ❓ Frequently Asked Questions

#### 1. Why does the installer require Administrator permissions?
Metrabase uses a per-user installation. That means when you install it, it installs for *every user* on the device instead of just you. 
This means, because of the way Windows handles permissions, you need Admin to install this app.

#### 2. Where are my downloaded files?
Metrabase asks you for a destination folder every time you start a new download session. If you forget where you saved something, you can check the `history.csv` file located in the application directory for a log of your activity.

#### 3. I get an error saying "Python not found." How do I fix this?
Metrabase uses a Python-based engine (`yt-dlp`) for its heavy lifting. 
* Ensure **Python 3.x** is installed. You can get Python from the [python website](https://www.python.org/downloads/)
* Make sure you checked the box **"Add Python to PATH"** during the Python installation.
* Restart Metrabase and your PC after installing Python.

#### 4. Can I download from sites other than YouTube?
Yes! Since Metrabase is powered by the `yt-dlp` engine, it supports thousands of video hosting sites including Twitch, Vimeo, SoundCloud, and more.

#### 5. Why is the "Download Full Playlist" toggle not working?
When you paste a link and toggle the 'Download radio' option, it will only download the radio of the link contains a radio or playlist link in it. The link should contain a 'start_radio=1' portion it in. Example of a radio link: https://www.youtube.com/watch?v=qOD9M95_fS0&list=RDqOD9M95_fS0&start_radio=1 

#### 6. When coding in Metrabase Dev enviroment, it says 'Failed to build - file in use' or a OneDrive error.
If you are a developer building from source, OneDrive often locks the `dist` folder while `electron-builder` is trying to write to it. Temporarily **Quit OneDrive** (right click it in the taskbar, select 'Pause Syncing', then 'Quit OneDrive') or move the project folder to a non-synced directory (like `C:\Coding\`).

---

### 🛠️ Need more help?
If your issue isn't listed here, please [Open an Issue](https://github.com/andomatthew1234/metrabase/issues) on the repository.