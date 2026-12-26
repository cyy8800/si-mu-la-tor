# 史某雷特－2053版網站

此儲存庫以 GitHub Pages 發布靜態網站。推送到 `main` 分支後，GitHub Actions 會自動部署整個網站根目錄；也可在 Actions 頁面手動執行部署。

## 網站結構

- `index.html`：網站總入口。
- `manual/index.html`：規則手冊（目前 v5.2）。
- `tools/index.html`：輔助工具入口頁。
- `tools/shootsim/index.html`：史某雷特彈道模擬器（射擊命中與偏移模擬）。
- `tools/vehicle-damage-sim/index.html`：史某雷特載具傷害模擬器（大口徑武器對載具的穿透與震盪傷害試算）。
- `.github/workflows/pages.yml`：Pages 自動部署流程。

## 加入其他 HTML 工具

建議每個工具使用獨立子目錄，例如 `tools/shootsim/index.html`（彈道模擬器）或 `tools/armor-calculator/index.html`。之後只要在 `tools/index.html` 加上工具連結並推送到 `main`，就會自動發布至對應網址，其他頁面不需要搬動。

若未來決定把工具整合進主手冊，也可以修改入口頁、建立共同導覽或共用樣式；目前各頁以路徑分隔，保留獨立維護與日後整合的彈性。
