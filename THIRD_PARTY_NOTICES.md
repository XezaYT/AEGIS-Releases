# AEGIS AI — Third-Party Software Notices and Licenses

AEGIS AI incorporates third-party open-source packages restored via NuGet (`Directory.Packages.props`).
This notice file summarizes the verified direct and notable transitive runtime packages included in `win-x64` deployments.

---

## Direct NuGet Dependencies (`Directory.Packages.props`)

| Package | Version | License | Author / Project |
|---|---|---|---|
| `CommunityToolkit.Mvvm` | `8.4.0` | MIT | Microsoft (`https://github.com/CommunityToolkit/dotnet`) |
| `LibreHardwareMonitorLib` | `0.9.6` | MPL-2.0 | LibreHardwareMonitor (`https://github.com/LibreHardwareMonitor/LibreHardwareMonitor`) |
| `Microsoft.CodeAnalysis.CSharp` | `5.0.0` | MIT | Microsoft (`https://github.com/dotnet/roslyn`) |
| `Microsoft.Data.Sqlite` | `10.0.16` | MIT | Microsoft (`https://docs.microsoft.com/dotnet/standard/data/sqlite/`) |
| `Microsoft.Extensions.DependencyInjection` | `10.0.0` | MIT | Microsoft (`https://dot.net/`) |
| `Microsoft.Extensions.DependencyInjection.Abstractions` | `10.0.0` | MIT | Microsoft (`https://dot.net/`) |
| `Microsoft.Extensions.Hosting` | `10.0.0` | MIT | Microsoft (`https://dot.net/`) |
| `Microsoft.Extensions.Http` | `10.0.0` | MIT | Microsoft (`https://dot.net/`) |
| `Microsoft.Extensions.Logging.Abstractions` | `10.0.0` | MIT | Microsoft (`https://dot.net/`) |
| `Serilog` | `4.3.0` | Apache-2.0 | Serilog Contributors (`https://serilog.net/`) |
| `Serilog.Extensions.Hosting` | `9.0.0` | Apache-2.0 | Microsoft / Serilog Contributors (`https://github.com/serilog/serilog-extensions-hosting`) |
| `Serilog.Sinks.File` | `7.0.0` | Apache-2.0 | Serilog Contributors (`https://github.com/serilog/serilog-sinks-file`) |
| `SQLitePCLRaw.bundle_e_sqlite3` | `2.1.14` | Apache-2.0 | Eric Sink |
| `System.Management` | `10.0.16` | MIT | Microsoft (`https://dot.net/`) |
| `System.Security.Cryptography.ProtectedData` | `10.0.0` | MIT | Microsoft (`https://dot.net/`) |

## Notable Transitive Hardware / Database Dependencies

| Package | Resolved Version | License | Notes |
|---|---|---|---|
| `BlackSharp.Core` | `1.0.7` | MIT | Transitive dependency of `LibreHardwareMonitorLib` |
| `DiskInfoToolkit` | `1.1.2` | MIT | Transitive dependency of `LibreHardwareMonitorLib` |
| `HidSharp` | `2.6.4` | Apache-2.0 | Transitive dependency of `LibreHardwareMonitorLib` |
| `RAMSPDToolkit-NDD` | `1.4.2` | MPL-2.0 / MIT | Transitive dependency of `LibreHardwareMonitorLib` |
| `SQLitePCLRaw.core`, `SQLitePCLRaw.lib.e_sqlite3`, `SQLitePCLRaw.provider.e_sqlite3` | `2.1.14` | Apache-2.0 | Native SQLite 3 runtime engine (`e_sqlite3`) |
| `Microsoft.Data.Sqlite.Core` | `10.0.16` | MIT | Transitive dependency of `Microsoft.Data.Sqlite` |

> **MPL-2.0 Notice (`LibreHardwareMonitorLib`)**: `LibreHardwareMonitorLib` is consumed unmodified as an external NuGet assembly under the Mozilla Public License 2.0 (`MPL-2.0`). Source code for LibreHardwareMonitor is available at `https://github.com/LibreHardwareMonitor/LibreHardwareMonitor`.

## Test-Only Dependencies (Not Redistributed in Application Releases)

| Package | Version | License |
|---|---|---|
| `Microsoft.NET.Test.Sdk` | `17.14.1` | MIT |
| `xunit` | `2.9.3` | Apache-2.0 |
| `xunit.runner.visualstudio` | `3.1.0` | Apache-2.0 |

## Self-Contained Runtime Components

When published using the `win-x64-selfcontained` profile, the distribution bundles the Microsoft `.NET 10` Desktop & CoreCLR runtime (`MIT` license, Copyright Microsoft Corporation).

## Installer Tooling (Build-Time Only)

Windows installer packages are compiled using **Inno Setup 6** (Modified BSD-style Inno Setup License by Jordan Russell & Martijn Laan, `https://jrsoftware.org/isinfo.php`).
