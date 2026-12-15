---
title: System.Text.Json 安全修補驗證
type: session
status: completed
project: Ezsoft4u-EzLib.dotnet8.Tools
updated: 2026-12-15
tags:
  - ai-team
  - security
---

# 2026-12-15 安全修補

- 使用者授權修正截圖中的相依版本並執行建置與測試。
- EzLib.csproj 與 EzLib.nuspec 的 System.Text.Json 由 10.0.5 同步更新為 10.0.16。
- GitHub 警示 #5–#8 對應 CVE-2026-128145 與 CVE-2026-136570，兩份 manifest 各列一次。
- dotnet test EzLib.Tests/EzLib.Tests.csproj -c Release -v minimal：26 通過、0 失敗、0 略過；編譯保留既有 SmsService.cs 四筆 nullable 警告。
- dotnet build EzLib.csproj -c Release --no-restore -v minimal：成功；增量建置 0 警告、0 錯誤。
- dotnet list EzLib.csproj package --vulnerable --include-transitive：System.Text.Json 已無警示；仍有 SQLitePCLRaw.lib.e_sqlite3 2.1.10 與 System.Security.Cryptography.Pkcs 8.0.1 的既有間接相依警示，本輪未修改。
- git diff --check 通過。未提交、推送、發布 NuGet 或部署；套件版本仍為 1.0.22。

## AI Memory Patch

中央記憶已讀取，本輪未寫回。中央專案 HANDOFF 與 PROJECT_STATE 待同步上述結果。下一步若要解除遠端警示，需提交並推送修補；NuGet 消費端仍需後續發布與更新套件。另行評估 SQLite 與 PKCS 間接相依修補。

## 1.0.23 發布準備

- 使用者已授權提交並發布 NuGet。csproj 與 nuspec 版本同步為 1.0.23，發布說明及套件 README 已更新。
- 版本更新後 Release 建置與 26 項測試通過，保留既有 SMS nullable 警告。
- 將沿用既有 GitHub Actions OIDC 發布流程；發布結果待後續驗證。
