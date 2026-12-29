# [繁中討論群](https://discord.gg/epKAhCpd7c)

[![加入 Discord 繁中討論群](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv10%2Finvites%2FepKAhCpd7c%3Fwith_counts%3Dtrue&query=%24.approximate_presence_count&label=Discord&suffix=%20%E4%BA%BA%E5%9C%A8%E7%B7%9A&style=for-the-badge&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/epKAhCpd7c)

---

# DotAbyssHook-frida

《ドットアビスX》FANZA Android 版的非官方繁體中文翻譯 Hook。

## 下載

### [前往 Releases 下載最新版 APK](../../releases/latest)

請在最新版 Release 的 **Assets** 區域下載 `DotAbyssX-R18-zh-Hant.apk`。APK 不會提交進 Git 原始碼；每個版本會以 GitHub Release 附件提供。

## 功能
- 繁體中文劇情與 UI 翻譯
- 動態馬賽克移除
- 當下一段文字沒有語音時，不小心點到對話也不用擔心語音被切斷

## 安裝

1. 記得要有原本就有的 dmm gameplayer
2. 移除手機上的官方 FANZA 版。由於漢化版使用不同簽章，無法直接覆蓋官方版。
3. 從 [Releases](../../releases) 下載 APK，允許瀏覽器或檔案管理器「安裝未知的應用程式」後安裝（加油，你要重新下載 5 GB）。

官方遊戲更新後，舊漢化 APK 可能無法繼續使用，請回到 Releases 下載對應的新版本。

## 目前狀態

- UI、角色名、靜態標籤、劇情與中文字型皆已實機驗證，隨官方版本持續更新。
- 支援官方 arm64 APK，以及包含 arm64 split 的 XAPK。

## 從原始碼建置

### 前置需求

- Node.js 20 或相容版本
- Python 3
- Java JDK（包含 `java`、`keytool`）
- Android SDK Build Tools（`aapt`、`zipalign`、`apksigner`）
- apktool
- arm64 Frida Gadget
- 與遊戲 Unity 版本相容的中文字型 AssetBundle

安裝 Node.js 與 Python 套件：

```powershell
npm install
python -m pip install -r requirements.txt
```

把必要的本機檔案放到以下位置。這兩個被 `.gitignore` 擋著，clone 完不會有：

```text
frida/gadget-android-arm64.so
tools/apktool.jar
```

`dotabyss.keystore` 自 2026-09-13 起已進版控（本 repo 是公開的，這是刻意的決定），clone 就會帶到。

（`frida/libgadget.config.so` 與 `res/ttcuyuanj` 有進版控，不用自己準備。）

**`dotabyss.keystore` 是整個專案唯一重建不出來的檔案。** Android 只認簽章，換一把就等於
所有已安裝的人必須卸載重裝、存檔全失。`build.py` 因此在最開頭就先驗簽章身分：

- 檔案不存在 → **直接中止**。真的要一個全新、與現有玩家無關的身分（自己的 fork、
  丟棄式測試版），才加 `--allow-new-keystore` 明確表態
- 檔案存在 → 比對憑證 SHA-256 與 `keystore-fingerprint.txt`，不合就中止

第二條在防的是：誤生過一把錯的之後，檔案就「存在」了，之後再也不會有任何東西抱怨。
釘住指紋的方法：

```powershell
keytool -list -v -keystore dotabyss.keystore -alias dotabyss
```

把 `SHA256:` 那行的值寫進 `keystore-fingerprint.txt` 第一行。這個檔要進版控 ——
指紋來自公開憑證，對任何已發布的 APK 跑 `apksigner verify --print-certs` 都讀得到，
不是秘密；私鑰只在 `dotabyss.keystore` 裡。

翻譯資料夾可透過 `DOTABYSS_TRANSLATIONS` 指定；資料夾內必須包含 `static/zh_Hant.json` 等翻譯檔：

```powershell
$env:DOTABYSS_TRANSLATIONS = "C:\path\to\dotabyss-translation-client-version-s88037zz"
```

### 建置最新版

不指定輸入時，建置器會從 DMM API 取得最新 FANZA 年齡限制版 APK：

```powershell
python build.py
```

也可使用已下載的官方 APK 或 XAPK：

```powershell
python build.py --input C:\path\to\DotAbyssX-R18.apk
python build.py --input C:\path\to\DotAbyssX-R18.xapk
```

輸出位置：

```text
dist/DotAbyssX-R18-zh-Hant.apk
dist/DotAbyssX-R18-zh-Hant.xapk
```

若只更新翻譯或 Hook，且官方遊戲版本沒有變更，可快速重新注入：

```powershell
python build.py --reinject
```

建置器會檢查套件名稱、arm64 架構及官方版本，接著執行 apktool 重封裝、Frida Gadget 注入、`zipalign` 與 `apksigner` 簽署。更完整的維護步驟請參閱 [`更新流程.md`](更新流程.md)。

## 專案結構

```text
src/                 Frida／TypeScript Hook 原始碼
tools/               翻譯產生器與本機建置工具
frida/               Gadget 設定與本機 Gadget 二進位檔
res/                 中文字型 AssetBundle
apk/                 官方輸入 APK（不提交）
dist/                建置輸出（不提交）
build.py             APK／XAPK 建置與簽署腳本
```