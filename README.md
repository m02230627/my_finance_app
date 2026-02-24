# My Finance App（Flutter）

在 **Ubuntu 開發**，用 **GitHub Actions（macOS runner）** 打包並上傳 iOS 到 TestFlight。

---

## 上傳教學（照順序做）

| 步驟 | 要做的事 | 對應章節 |
|------|----------|----------|
| 1 | 確認有 Ubuntu、Android Studio、Apple Developer 帳號、GitHub 帳號 | §0 |
| 2 | 在本機安裝 Flutter，終端機執行 `flutter doctor` 通過 | §1 |
| 3 | 專案目錄執行 `flutter create . --project-name my_finance_app` 產生 android/、ios/ | §3 |
| 4 | 把專案推到 GitHub（`git init` → `git remote` → `git push`） | §6 |
| 5 | 在 GitHub 建立一個 **Private** repo 專門放憑證，例如 `my_finance_app_certs` | §7.2 |
| 6 | 在 App Store Connect 建立 API Key，下載 .p8，轉成 base64 | §7.1 |
| 7 | 在 **App 的 GitHub Repo** → Settings → Secrets → 新增底下 7 個 Secrets | §7.3 |
| 8 | （可選）有 Mac 的話先跑一次 match 產生憑證；沒有就讓 CI 第一次跑時自動產生 | §7.4 |
| 9 | 觸發上傳：打 tag `v0.1.0` 並 push，或到 Actions 手動 Run workflow | §8 |

**觸發上傳的兩種方式（做完步驟 1～7 後）：**

```bash
# 方式 A：打 tag 後 push（推薦）
git tag v0.1.0
git push origin v0.1.0
```

**方式 B：** 打開 GitHub → 你的 Repo → **Actions** → 左邊選 **iOS TestFlight** → 右邊 **Run workflow** → Run。

跑完後到 [App Store Connect](https://appstoreconnect.apple.com/) → 你的 App → **TestFlight** 分頁，等幾分鐘就會看到新 build。

---

## 0. 前置需求

- 一台 Ubuntu（開發用）
- [Android Studio](https://developer.android.com/studio)（跑 Android Emulator）
- [Apple Developer 帳號](https://developer.apple.com/)（上 TestFlight/App Store 必須）
- 一個 GitHub Repo（CI 用）

---

## 1. 在 Ubuntu 安裝 Flutter（官方手動）

```bash
cd ~
# 到 https://docs.flutter.dev/get-started/install/linux 下載 Linux 版 .tar.xz
# 假設下載到 ~/Downloads/flutter_linux_xxx.tar.xz
tar -xf ~/Downloads/flutter_linux_*.tar.xz

echo 'export PATH="$PATH:$HOME/flutter/bin"' >> ~/.bashrc
source ~/.bashrc
flutter doctor
```

依 `flutter doctor` 提示補齊（通常先缺 Android toolchain）。

---

## 2. Android 開發環境（Ubuntu 上測試用）

- 安裝 **Android Studio**（官方或 snap 皆可）
- 開啟 **SDK Manager** 安裝：Android SDK Platform、Build-Tools、Android Emulator、Platform-Tools
- **Device Manager** → Create device → 選一台 Pixel → 下載 system image → 啟動
- 再執行 `flutter doctor`，確認 Android toolchain 為 ✅

---

## 3. 取得專案並產生平台目錄

```bash
cd /home/hans/ios_simple_app   # 或你的專案路徑
flutter create . --project-name my_finance_app
```

這會產生 `android/` 與 `ios/`，若覆蓋了 `lib/main.dart`，請還原為本 repo 的版本（`main` 呼叫 `MyApp`，並有 `app.dart`、`features/home`、`shared/`）。

---

## 4. 在 Ubuntu 跑起來（Android Emulator 先開）

```bash
flutter pub get
flutter run
```

---

## 5. 專案結構（lib）

```
lib/
  app.dart
  main.dart
  features/
    home/
      home_page.dart
  shared/
    widgets/
    utils/
```

之後可在此架構下擴充功能。

---

## 6. 推到 GitHub

```bash
git init
git add .
git commit -m "init flutter app"
git branch -M main
git remote add origin git@github.com:m02230627/my_finance_app.git
git push -u origin main
```

---

## 7. 讓 CI 上 TestFlight：GitHub Secrets + fastlane match

### 7.1 建立 App Store Connect API Key（p8）

1. [App Store Connect](https://appstoreconnect.apple.com/) → 使用者與存取 → 金鑰 → App Store Connect API → 產生金鑰  
2. 下載 `.p8`（只會給一次），記下 **Key ID**、**Issuer ID**。  
3. 將 `.p8` 內容轉成 base64（整份檔案）：  
   `base64 -i AuthKey_XXXXX.p8 | tr -d '\n'`，複製結果。

### 7.2 建立一個 Private Repo 給 fastlane match

用來存放 iOS 憑證與 provisioning profiles（例如 `my_finance_app_certs`）。

### 7.3 在 GitHub Repo 設定 Secrets

Repo → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**，新增：

| 名稱 | 說明 |
|------|------|
| `APP_STORE_CONNECT_API_KEY_ID` | p8 的 Key ID |
| `APP_STORE_CONNECT_API_ISSUER_ID` | App Store Connect 的 Issuer ID |
| `APP_STORE_CONNECT_API_KEY_BASE64` | .p8 檔的 base64 字串（整行） |
| `IOS_BUNDLE_ID` | 例如 `com.yourcompany.myfinance` |
| `IOS_TEAM_ID` | Apple Developer Team ID（Membership 頁可查） |
| `FASTLANE_MATCH_GIT_URL` | match 用的 private repo URL，例如 `git@github.com:m02230627/my_finance_app_certs.git` |
| `MATCH_PASSWORD` | 用來加密 match 倉庫內憑證的密碼（自訂一組） |

### 7.4 第一次用 match 產生憑證（可選：在本機 Mac 或另一台 Mac 做一次）

若你從未用 match 產生過憑證，需要在一台 Mac 上執行一次（或使用已設好 match 的 repo）：

```bash
# 在 Mac 上，專案目錄
bundle install
export FASTLANE_MATCH_GIT_URL="git@github.com:m02230627/my_finance_app_certs.git"
export IOS_TEAM_ID="你的TEAM_ID"
export MATCH_PASSWORD="你設的密碼"
bundle exec fastlane match appstore --readonly false
```

之後 CI 會用同一 repo 的憑證簽署；若 CI 跑時 match 發現沒有憑證，會自動產生（需該 repo 可寫）。

---

## 8. 觸發上傳 TestFlight

**方式 A：打 tag**

```bash
git tag v0.1.0
git push origin v0.1.0
```

**方式 B：手動觸發**

GitHub Repo → **Actions** → **iOS TestFlight** → **Run workflow**。

---

## 9. 本 repo 已包含

- `lib/` 結構：`main.dart`、`app.dart`、`features/home/home_page.dart`、`shared/widgets`、`shared/utils`
- `Gemfile`：fastlane
- `fastlane/Fastfile`：`ios beta` lane（match + build + upload_to_testflight）
- `.github/workflows/ios_testflight.yml`：macOS 上 Flutter build + fastlane TestFlight

若你尚未用 match 管理憑證，第一次可先在 Mac 上跑一次 `match appstore`，或讓 CI 在首次執行時寫入憑證（需 `FASTLANE_MATCH_GIT_URL` 可寫入權限）。
