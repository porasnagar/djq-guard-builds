<p align="center">
  <a href="https://porasnagar.github.io/djq-guard-builds/"><img src="assets/banner.svg" width="100%" alt="DJQ Guard: a security system you can talk to, that understands crowds"></a>
</p>

<h3 align="center">Download the app</h3>

<p align="center">
  <a href="https://github.com/porasnagar/djq-guard-builds/releases/latest/download/DJQ-Guard-Windows-setup.exe"><img src="assets/btn-windows.svg" height="56" alt="Download for Windows"></a>&nbsp;
  <a href="https://github.com/porasnagar/djq-guard-builds/releases/latest/download/DJQ-Guard-macOS.dmg"><img src="assets/btn-apple.svg" height="56" alt="Download for macOS"></a>&nbsp;
  <a href="https://github.com/porasnagar/djq-guard-builds/releases/latest/download/DJQ-Guard-Android.apk"><img src="assets/btn-android.svg" height="56" alt="Download for Android"></a>&nbsp;
  <a href="https://github.com/porasnagar/djq-guard-builds/releases/latest/download/DJQ-Guard-Linux.AppImage"><img src="assets/btn-linux.svg" height="56" alt="Download for Linux"></a>
</p>

<p align="center">
  <a href="https://github.com/porasnagar/djq-guard-builds/releases/latest"><img src="https://img.shields.io/github/v/release/porasnagar/djq-guard-builds?style=flat-square&label=latest&color=16181d" alt="Latest version"></a>
  <a href="https://github.com/porasnagar/djq-guard-builds/releases"><img src="https://img.shields.io/github/downloads/porasnagar/djq-guard-builds/total?style=flat-square&color=4f8bdb" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS%20%C2%B7%20Android%20%C2%B7%20Linux-50555f?style=flat-square" alt="Windows, macOS, Android, Linux">
</p>

<p align="center"><a href="https://porasnagar.github.io/djq-guard-builds/"><b>Open the download page</b></a> &nbsp;·&nbsp; <a href="https://github.com/porasnagar/djq-guard-builds/releases">All versions</a></p>

---

<table>
<tr>
<td width="33%" valign="top">

### 💬 Ask, in plain words
"Which gate is busiest?" "Find a man in a black bag." English or Hinglish, answered from your own cameras.

</td>
<td width="33%" valign="top">

### 📈 Sees the crowd build up
Counts people on every camera and warns **before** a space goes over its limit, not after.

</td>
<td width="33%" valign="top">

### 🚨 Alerts the right guard
Fights and crowding go to the guard's phone and Telegram, with the clip and the exit to open.

</td>
</tr>
</table>

## Which file do I need?

| Your device | File | First run |
|---|---|---|
| **Windows 10 / 11** | [`DJQ-Guard-Windows-setup.exe`](https://github.com/porasnagar/djq-guard-builds/releases/latest/download/DJQ-Guard-Windows-setup.exe) | Installs without admin rights. Not code-signed yet: on the blue SmartScreen box press **More info**, then **Run anyway**. |
| Windows, managed PCs | [`DJQ-Guard-Windows.msi`](https://github.com/porasnagar/djq-guard-builds/releases/latest/download/DJQ-Guard-Windows.msi) | For IT deployment tools. |
| **Mac** (Apple Silicon and Intel) | [`DJQ-Guard-macOS.dmg`](https://github.com/porasnagar/djq-guard-builds/releases/latest/download/DJQ-Guard-macOS.dmg) | Drag to Applications. Not notarized yet: right-click the app, **Open**, then **Open** again. |
| **Android** (64-bit) | [`DJQ-Guard-Android.apk`](https://github.com/porasnagar/djq-guard-builds/releases/latest/download/DJQ-Guard-Android.apk) | Allow **Install unknown apps** for your browser when the phone asks. |
| **Linux**, any | [`DJQ-Guard-Linux.AppImage`](https://github.com/porasnagar/djq-guard-builds/releases/latest/download/DJQ-Guard-Linux.AppImage) | `chmod +x DJQ-Guard-Linux.AppImage` then run it. |
| Ubuntu / Debian | [`DJQ-Guard-Linux.deb`](https://github.com/porasnagar/djq-guard-builds/releases/latest/download/DJQ-Guard-Linux.deb) | `sudo apt install ./DJQ-Guard-Linux.deb` |
| Fedora / RHEL | [`DJQ-Guard-Linux.rpm`](https://github.com/porasnagar/djq-guard-builds/releases/latest/download/DJQ-Guard-Linux.rpm) | `sudo dnf install ./DJQ-Guard-Linux.rpm` |

<details>
<summary><b>Check a download</b></summary>

Each release has `SHA256SUMS.txt`. On Windows: `certutil -hashfile DJQ-Guard-Windows-setup.exe SHA256`. On Mac or Linux: `shasum -a 256 <file>`. The result should match the line in that file.

</details>

<details>
<summary><b>What is in this repository</b></summary>

Only the app installers. The app connects to a DJQ Guard server, which runs the cameras and models; no footage, models,
keys or server code are here. Every release is built by GitHub Actions from the main DJQ Guard repository when a
version is tagged.

</details>

<p align="center"><sub>DJQ Guard · crowd safety from the cameras you already have</sub></p>
