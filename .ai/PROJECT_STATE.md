---
title: EzLib Project State
type: project-state
status: active
project: Ezsoft4u-EzLib.dotnet8.Tools
updated: 2026-06-05
tags:
  - ai-team
  - project-state
---

# Project State

## Goal

Shared .NET 8 utility library for Ezsoft4u projects.

## Current State

- Existing library includes mail, SMS, logging, log viewer, dependency injection extensions, and packaging metadata.
- Working tree had pre-existing uncommitted changes in mail-related files and `EzLib.nuspec` at session start.
- 2026-05-31 request: add LINE notification API support and message-receiving API support.

## Done

- [x] Repo-local `.ai/` memory entrypoints initialized for project `Ezsoft4u-EzLib.dotnet8.Tools`.
- [x] Added LINE Messaging API text push/reply service, webhook signature validation, webhook parsing, DI registration, and basic minimal API endpoint helper.
- [x] Added `EzLib.Tests` coverage for LINE signature validation, push/reply payloads, webhook parsing, and endpoint dispatch.
- [x] Added Log Viewer middleware and service for host projects to browse their configured log directory from `/logs`.
- [x] Added tests for log file listing, date-range filtering, path traversal rejection, and middleware routing.
- [x] Added simplified Log Viewer registration from a single appsettings key such as `SystemLogDirectory`, plus direct string log directory registration.
- [x] Published NuGet package `EzLib.dotnet8.Tools` version `1.0.18`.
- [x] Corrected `Serilog.AspNetCore` dependency from `10.0.0` to `9.0.0` for the next package.
- [x] Published NuGet package `EzLib.dotnet8.Tools` version `1.0.19`.
- [x] Fixed Log Viewer nested config key, host ContentRoot-relative path resolution, and default `.log` file listing for the next package.
- [x] Published NuGet package `EzLib.dotnet8.Tools` version `1.0.20`.
- [x] Aligned dependency metadata for `Azure.Identity` `1.17.2`, `Microsoft.Data.SqlClient` `6.1.5`, and `Microsoft.Data.Sqlite` `9.0.16`.
- [x] Published NuGet package `EzLib.dotnet8.Tools` version `1.0.21`.

## Doing

- [ ] None currently.

## Next Actions

1. Consider whether Log Viewer should be protected by a deployment-specific key in each consuming project.

## Blockers

- None.

## Important Files

| Path | Purpose |
|---|---|
| `EzLib.csproj` | Library project configuration. |
| `Extensions/ServiceCollectionExtensions.cs` | Dependency injection registration helpers. |
| `Services/` | Service implementations. |
| `Services/Interfaces/` | Service contracts. |
| `Models/` | Public models used by services. |
| `docs/line-messaging.md` | LINE Messaging API usage notes. |
| `docs/log-viewer.md` | Log Viewer usage notes. |

## Commands

```text
dotnet build EzLib.sln
```

## Verification

- `dotnet test .\EzLib.Tests\EzLib.Tests.csproj -v minimal` passed on 2026-05-31 with 6 tests. Existing MailKit/MimeKit vulnerability warnings remain.
- `dotnet build .\EzLib.csproj -c Release -v minimal` passed on 2026-05-31. Existing MailKit/MimeKit vulnerability warnings and SMS nullable warnings remain.
- `nuget pack .\EzLib.nuspec -OutputDirectory $env:TEMP\EzLibPackCheck` passed on 2026-05-31 and produced `EzLib.dotnet8.Tools.1.0.8.nupkg` in temp.
- `dotnet test .\EzLib.Tests\EzLib.Tests.csproj -v minimal` passed on 2026-06-03 with 17 tests.
- `dotnet build .\EzLib.csproj -c Release -v minimal` passed on 2026-06-03 with existing `SmsService` nullable warnings.
- 2026-06-03 smoke test: temporary ASP.NET Core net8.0 host referenced local EzLib, configured only `"SystemLogDirectory": "system-logs"`, served `/logs`, `/logs/api/files`, and `/logs/api/content`; Playwright browser UI loaded and date-range query returned the expected error log plus stack trace.
- `dotnet restore .\EzLib.csproj -v minimal` passed on 2026-06-05.
- `dotnet build .\EzLib.csproj -c Release -v minimal` passed on 2026-06-05 with existing `SmsService` nullable warnings.
- `dotnet test .\EzLib.Tests\EzLib.Tests.csproj -v minimal` passed on 2026-06-05 with 18 tests.
- `nuget pack .\EzLib.nuspec -OutputDirectory $env:TEMP\EzLibPackCheck-1.0.21` produced `EzLib.dotnet8.Tools.1.0.21.nupkg`; package inspection confirmed dependency metadata for `Azure.Identity` `1.17.2`, `Microsoft.Data.SqlClient` `6.1.5`, and `Microsoft.Data.Sqlite` `9.0.16`.
- `nuget push` returned `Your package was pushed` for `EzLib.dotnet8.Tools.1.0.21.nupkg`.
- `https://www.nuget.org/packages/EzLib.dotnet8.Tools/1.0.21` returned HTTP 200 and flat-container index included `1.0.21`.

## Follow-up Changes

- 2026-05-31: MailKit and MimeKit upgraded to 4.16.0 to remove NU1902 vulnerability warnings.
- 2026-05-31: `MailService` now validates `MailSettings.Password` before calling MailKit authentication when `IsAuth=true`, removing the MailKit nullable warning after the package upgrade.
- 2026-05-31: LINE support expanded from single bot to multi-bot factory through `LineBotOptions`, `ILineBotFactory`, `LineBotFactory`, `AddLineBots(...)`, and named `MapLineWebhook(..., botName, ...)`.
- 2026-06-03: Log Viewer added through `LogViewerSettings`, `ILogViewerService`, `FileLogViewerService`, `LogViewerMiddleware`, `AddLogViewer(...)`, and `UseLogViewer()` for NuGet version `1.0.18`.
- 2026-06-03: Log Viewer docs now show the preferred simple appsettings usage: `"SystemLogDirectory": "logs"` with `builder.Services.AddLogViewer(builder.Configuration, "SystemLogDirectory")`.
- 2026-06-03: Real browser smoke test found favicon 404 noise; `LogViewerMiddleware` HTML now declares an inline favicon.
- 2026-06-03: Package metadata bumped to `1.0.18`; release notes and NuGet docs include Log Viewer.
- 2026-06-03: `nuget push` for `EzLib.dotnet8.Tools.1.0.18.nupkg` succeeded. NuGet version page returned HTTP 200 and confirmed package id/version; search/flat-container indexing may lag shortly after publish.
- 2026-06-03: Package metadata bumped to `1.0.19`; `Serilog.AspNetCore` pinned to `9.0.0` in both csproj and nuspec.
- 2026-06-03: `nuget push` for `EzLib.dotnet8.Tools.1.0.19.nupkg` succeeded; NuGet version page returned HTTP 200 and flat-container index included `1.0.19`.
- 2026-06-03: Package metadata bumped to `1.0.20`; Log Viewer relative directories now resolve from host `ContentRootPath`, default file pattern is `*.*`, and docs show nested keys such as `PxApi:LogDirectory`.
- 2026-06-03: `nuget push` for `EzLib.dotnet8.Tools.1.0.20.nupkg` succeeded; NuGet version page returned HTTP 200 and flat-container index included `1.0.20`.
- 2026-06-05: Package metadata bumped to `1.0.21`; nuspec dependencies now match the project references for `Azure.Identity` `1.17.2`, `Microsoft.Data.SqlClient` `6.1.5`, and `Microsoft.Data.Sqlite` `9.0.16`.
- 2026-06-05: `nuget push` for `EzLib.dotnet8.Tools.1.0.21.nupkg` succeeded; NuGet version page returned HTTP 200 and flat-container index included `1.0.21`.

## Notes For Cloud Agents

- Do not write LINE channel access tokens or channel secrets into repo files.
- Use environment/configuration injection for secrets.


## 2026-12-15：System.Text.Json 安全修補

- csproj 與 nuspec 已同步升級至 10.0.16；26 項 Release 測試及建置通過。
- 本機掃描已無 System.Text.Json 警示；SQLite 與 PKCS 間接相依仍有既有警示。
- 未提交、推送或發布；完整驗證與中央記憶待同步內容見 .ai/SESSIONS/2026-12-15-system-text-json-security.md。


## 1.0.23 發布準備

- 使用者已授權提交並發布 NuGet。csproj 與 nuspec 版本同步為 1.0.23，發布說明及套件 README 已更新。
- 版本更新後 Release 建置與 26 項測試通過，保留既有 SMS nullable 警告。
- 將沿用既有 GitHub Actions OIDC 發布流程；發布結果待後續驗證。


## 1.0.23 發布完成

- 修補提交 ede20bc 已推送 origin/main。
- GitHub Actions https://github.com/Ezsoft4u/EzLib.dotnet8.Tools/actions/runs/49445368894 成功，雲端 26 項測試全部通過；OIDC 發布回覆 Your package was pushed。
- GitHub Dependabot 開啟警示已為 0。NuGet 公開索引與版本頁仍待完成索引，不將發布成功等同於索引完成。
- 套件 EzLib.dotnet8.Tools 1.0.23，System.Text.Json 最低版本為 10.0.16。
- SQLite 與 PKCS 既有本機間接相依警示仍待另行處理。
