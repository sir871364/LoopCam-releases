# LoopCam - Releases

此 repo 僅用於發布「循環錄影 LoopCam」的更新檔，不含原始碼。

- `version.txt`：目前最新的版本號，供程式自動更新時比對
- [Releases](https://github.com/sir871364/LoopCam-releases/releases) 裡的檔案：
  - `LoopCam.exe`：該版本的執行檔
  - `LoopCam.exe.sig`：執行檔的數位簽章，程式會先驗證再安裝

## 安裝

1. 從 Releases 下載最新的 `LoopCam.exe`，放進可以寫入的資料夾，例如桌面上的 `LoopCam`。
2. 從 [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) 下載 FFmpeg 的 release essentials 版，把裡面的 `ffmpeg.exe` 放進同一個資料夾。
3. 開啟 `LoopCam.exe`，在「設定」選擇攝影機和存放資料夾。

需要 64 位元的 Windows 10 或 11。

## 更新

程式啟動時會自動檢查並安裝新版。使用中也會每 5 分鐘檢查一次，有新版時按 F5 或重新開啟程式即可更新。
