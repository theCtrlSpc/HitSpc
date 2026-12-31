# HitSpc

All our apps in one place. Pick one, and HitSpc downloads it, installs it and keeps it up to date.

![HitSpc with a card for every app](hitspc.png)

**[Download HitSpc for Windows](https://github.com/theCtrlSpc/hitspc/releases/latest/download/HitSpc.exe)**

It's a single file for Windows 10 and 11. Open it and it starts, without administrator rights.

### Windows shows a warning?

HitSpc is new and isn't signed, so Windows may say "Windows protected your PC". If you got it from this page, choose **More info** and then **Run anyway**.

### What does it do on my PC?

- It keeps the apps in `%LOCALAPPDATA%\HitSpc`, only for you.
- It checks that every download is exactly the file from the list, and throws it away if it isn't.
- It only goes online to get the list, the pictures and the apps from this page.
- To get rid of it, remove your apps in HitSpc, then delete `HitSpc.exe` and that folder.

---

Made with [Python](https://docs.python.org/3/license.html), [Tcl/Tk](https://www.tcl-lang.org/software/tcltk/license.html), [Pillow](https://github.com/python-pillow/Pillow/blob/main/LICENSE), [certifi](https://github.com/certifi/python-certifi/blob/master/LICENSE) and [PyInstaller](https://pyinstaller.org/en/stable/license.html). The links lead to their licenses.
