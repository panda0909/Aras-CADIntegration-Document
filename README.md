# Aras-CADIntegration-Document

這是我個人開發的CAD整合程式，可以連結Aras資料庫做存儲。

也可以當作學習資源，在讀取CAD物件本身。

本專案最後更新於 2022 年，存放的是 Aras PLM 與 AutoCAD、SolidWorks、Solid Edge 整合程式的安裝檔、Aras 匯入套件（Package）與操作文件，內容的檔案日期主要在 2018 至 2019 年之間。

## 內容

| 資料夾 | 內容 |
| --- | --- |
| `AutoCAD/` | AutoCAD 外掛 `bundle/PLM.bundle`（已編譯的 DLL 與設定檔），以及安裝說明與安裝路徑示意圖 |
| `Solidworks/` | SolidWorks 2017、2019 的 MSI 安裝檔（`Installer/舊版/` 有較早的版本）、外掛註冊用的 `.reg` 檔、四份操作手冊（`.pptx`） |
| `SolidEdge/` | Solid Edge 的 MSI 安裝檔（`Installer/11SP12/`）、五份手冊（`.pptx`）、程式流程圖（Excel 及匯出的網頁）、三支安裝教學影片、測試用 CAD 檔壓縮包 |
| `CADIntegration_PackageImport/` | 伺服器端要放的 `PLMIntegration.DLL`，以及 Aras 11 SP9 的匯入套件與 Aras 官方的 Package 匯入／匯出工具 |

這個儲存庫只有編譯後的程式與文件，各 CAD 外掛的 C# 原始碼不在這裡。可以直接閱讀的程式碼，是匯入套件 `1.TLTC_CADIntegration/integration/Import/Method/` 下五支 Aras Method（XML 中的 `method_code`）。

## 功能

依 AutoCAD 外掛的 `Ribbon.xml`，AutoCAD 中會出現一個「PLM」頁籤，目前啟用的按鈕有：登入、登出、簽入、簽出、下載、屬性設定、CAD管理器、問題回報、清除屬性、更新元件（另有「結構差異更新」「領號」「個人簽核」三個按鈕在設定檔中被註解掉）。

`AdminSetting.txt` 列出可由管理者設定的選項，例如簽入 2D 圖時一併產生 PDF、檢查屬性唯一值與必填、領號欄位（預設 `item_number`）等。

Aras 端匯入的內容：

- **ItemType**：`CADIntegration_Setting`、`CADIntegration_Admin`、`MessageIntegration`、`CAD_Configuration`、`CAD_Configuration_List`、`CADIntegration_ChangeFlow`、`CADIntegration_Changeflow_Pro`、`CADIntegration_Bug`、`ProgramUpdate`
- **RelationshipType**：`CAD_Mapping_Properties`（CAD 屬性與 PLM 欄位對應）、`CAD_Result_Properties`、`AutoCAD_PlotSetting`
- **Form**：`CADIntegration_SystemSetting`（系統設定畫面）
- **Method**：
  - `tltcGetItemNumber`（C#）：以 `CAD Document` 序號取得新的料號，供「領號」使用；
  - `CADIntegration_GetItemtypeDataBy`（C#）：查詢 `cad` 資料表中目前版本某個欄位的不重複值；
  - `CADIntegration_SystemSetting`、`CADIntegration_SystemSettingForm`（JavaScript）：把設定畫面上的勾選與文字欄位存成 JSON（`cn_admin_setting`），開啟時再讀回；
  - `CADIntegration_SetProperty`（JavaScript）：搜尋對話框的篩選條件，固定 `source_id` 為 `CAD`。
- **設定資料**：`2.TLTC_CADIntegration_Setting -1` 與 `3.TLTC_CADIntegration_Setting -2` 內含各 CAD 副檔名（`.par`、`.psm`、`.asm`、`.dft`、`.sldprt`、`.sldasm`、`.slddrw`、`.dwg` 等）的設定、屬性對應與訊息文字。

## 安裝方式

### 伺服器端（Aras）

依 `SolidEdge/Video/` 三支影片的順序：

1. **匯入 Package**：用 `CADIntegration_PackageImport/Import_11SP9/PackageImportExportUtilities/Import/import.exe`，依 `依序匯入Package.txt` 的順序匯入：
   1. `1.TLTC_CADIntegration`：匯入 schema
   2. `2.TLTC_CADIntegration_Setting -1`：範本表頭
   3. `3.TLTC_CADIntegration_Setting -2`：範本表身
2. **伺服器 Bin 加入 `PLMIntegration.dll`**：把 `CADIntegration_PackageImport/PLMIntegration.DLL` 放到 Aras 伺服器的 bin 資料夾。（待作者補充：完整的目標路徑與其他設定步驟）
3. 客戶端安裝，見下一節。

詳細步驟請看 `SolidEdge/Document/SolidEdge10 Integration 安裝手冊.pptx`、`Solidworks/Document/Solidworks2017 Integration 安裝設定手冊.pptx`。

### 客戶端

- **AutoCAD**：
  1. 將 `bundle\PLM.bundle` 的資料夾複製到 `C:\ProgramData\Autodesk\ApplicationPlugins` 下
  2. 完成
- **SolidWorks**：執行對應版本的 MSI（`PLMIntegration_SW2017_x64.msi` 或 `PLMIntegration_SW2019_x64.msi`）。`Register/` 下的 `.reg` 會在登錄檔中登記 SolidWorks 2018、2019 及 SolidCAM 2017-2018 的外掛。（待作者補充：`.reg` 是在什麼情況下需要另外執行，以及 SolidWorks 2018 要用哪一個 MSI）
- **Solid Edge**：執行 `SolidEdge/Installer/11SP12/PLMIntegration_SE_x64.msi`。

## 環境需求

- Aras Innovator 11：匯入套件放在 `Import_11SP9`，匯入工具設定檔中的版本為 11SP12，Solid Edge 安裝檔放在 `11SP12`。（待作者補充：實際支援的 SP 範圍）
- .NET Framework 4.5.2（外掛的 `.dll.config` 指定）
- 64 位元 Windows
- AutoCAD 2015 64 位元（`PackageContents.xml` 限定 R20.0）
- SolidWorks 2017、2018、2019；SolidCAM 2017-2018（依 `.reg` 檔）
- Solid Edge（文件標示 SolidEdge10，另有 2018 功能介紹）。（待作者補充：支援的 Solid Edge 版本）

## 使用前要注意

- `AutoCAD/bundle/PLM.bundle/bin/CADIntegration.lsp` 寫死從 `C:\Program Files\PLM\PLMIntegration_AutoCAD2015x64\` 載入 DLL，與上面「複製到 ApplicationPlugins」的安裝方式路徑不同。（待作者補充：這個 `.lsp` 是否還在使用）
- `TLTC_SQLconnection.dll.config` 寫死了資料庫連線設定（主機、資料庫名稱、帳號密碼），部署前要改成自己的環境。
- 匯入／匯出工具的 `config.xml` 寫死了 Aras 伺服器網址、帳號與 `imports.mf` 的本機路徑，使用前要改。
- `CADIntegration_GetItemtypeDataBy` 會把用戶端傳入的 `field_name` 直接組進 SQL 字串，並暫時以 `Aras PLM` 身分執行，使用時要留意權限與輸入檢查。
- 儲存庫中一併提交了執行時產生的檔案（`Log.txt`、`acad.err`、`plot.log`、匯入／匯出工具的 `log/`），以及 Autodesk、Aras、Oracle 等第三方的 DLL 和匯入工具執行檔。（待作者補充：這些第三方檔案是否可以公開散布）
- `.pptx`、`.mp4`、`.msi` 等大型檔案直接放在 Git 中，clone 時要下載約 170 MB，需要一些時間。
