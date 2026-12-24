# 手機照片備份（Mac）

[![最新版本](https://img.shields.io/github/v/release/c9103205/phone-photo-backup?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC)](https://github.com/c9103205/phone-photo-backup/releases/latest)
[![授權：禁止商用](https://img.shields.io/badge/%E6%8E%88%E6%AC%8A-%E7%A6%81%E6%AD%A2%E5%95%86%E7%94%A8-orange)](LICENSE)

用 USB 傳輸線把 Android 手機的照片、影片備份到 Mac 或外接硬碟。會讀取手機內建儲存空間與記憶卡的 `DCIM`、`Pictures`。只讀取手機，不會刪除或修改手機裡的檔案。

<img src="images/albums.png" width="640" alt="App 主畫面：列出手機相簿，可以勾選要備份的相簿並開始備份">

第一次使用時，會依手機品牌一步步教你怎麼設定：

<img src="images/guide.png" width="640" alt="App 教學畫面：選擇手機品牌後，顯示開啟 USB 偵錯的步驟">

## 安裝與使用

需要 macOS 12 以上，Intel 與 Apple Silicon 都可以。

1. 下載 [PhonePhotoBackup.dmg](https://github.com/c9103205/phone-photo-backup/releases/latest/download/PhonePhotoBackup.dmg)，打開後把「手機照片備份」拖到「應用程式」。
2. 第一次打開時，macOS 會說無法驗證開發者。先關掉視窗，再到「系統設定」→「隱私權與安全性」，往下捲按「強制打開」。
3. 照畫面指示接上手機、勾選相簿、按「開始備份」。

重複執行只會備份新檔案。同名但內容大小不同的檔案會另存成「檔名 (2)」，不會覆蓋。

## 授權

本專案採用 [PolyForm Noncommercial 1.0.0](LICENSE) 授權，**禁止商業用途**：

- 可以：個人使用，以及為非商業目的散布，但須附上授權條款與著作權聲明
- 不可以：販售，或用於其他商業用途
- 學校、慈善、公共研究和政府等機構的使用，依授權條款視為非商業用途

需要商業授權，請在 [Issues](https://github.com/c9103205/phone-photo-backup/issues) 聯絡。軟體依現狀提供，不附任何保證。以上為摘要，以 [LICENSE](LICENSE) 英文原文為準。

安裝檔另外包含以下第三方元件，各自適用原本的授權：

- [Qt](https://www.qt.io/licensing/open-source-lgpl-obligations) 與 [PySide6](https://doc.qt.io/qtforpython-6/)：LGPL v3
- [Python](https://docs.python.org/3/license.html)：PSF License
- [PyInstaller](https://pyinstaller.org/en/stable/license.html) 啟動程式：GPL v2，附帶允許散布打包成品的例外條款

Android Platform-Tools（adb）不包含在安裝檔內，由使用者自行從 Google 下載，適用 Google 的授權條款。

本專案與 Google、Samsung 及其他手機品牌無關。
