# Lawnchair_Barry

這是根據 Lawnchair 15 Beta 3（`v15.0.0-beta3.0`）做的自訂版本。

- applicationId：`app.lawnchair.barry`（可以跟官方 Lawnchair 並存）
- 修正：抽屜資料夾的格子現在會套用「網格 → 清單高度」，跟 app 圖示用一樣的列高。
- 編譯：`.github/workflows/barry.yml`（推送到 `barry-*` 分支或在 Actions 手動執行）

## 簽章金鑰
金鑰**不放在 repo 裡**。workflow 會讀兩個 repository secrets：

| Secret | 內容 |
| --- | --- |
| `BARRY_KEYSTORE_BASE64` | keystore 檔（PKCS12，alias 必須是 `barry`）經過 base64 編碼的內容 |
| `BARRY_KEYSTORE_PASSWORD` | keystore 跟金鑰的密碼（兩個相同） |

- **有設定**：每次編譯都用同一把金鑰，新版可以直接覆蓋更新。
- **沒設定**：每次編譯臨時產生一把金鑰。APK 一樣能安裝，但下一次編譯的版本沒辦法覆蓋，
  要先解除安裝（設定會不見，要再用備份還原）。

自己產生金鑰的方式：
```
keytool -genkeypair -keystore barry.jks -storetype PKCS12 -alias barry -keyalg RSA -keysize 2048 -validity 36500 -dname "CN=Lawnchair_Barry"
base64 -w0 barry.jks   # 把輸出貼到 BARRY_KEYSTORE_BASE64
```
