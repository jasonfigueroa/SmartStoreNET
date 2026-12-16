# SmartStoreNET 4.x build feasibility

Investigation for [issue #3](https://github.com/jasonfigueroa/SmartStoreNET/issues/3), 15 December 2026.

## Result

The original full solution builds on Windows with Visual Studio 2022 and x86 desktop MSBuild. A fresh export restored all 100 pinned NuGet packages from a local feed and built all 25 projects in `Release|Any CPU` with zero MSBuild warnings and errors. The test run reported failures in SQL Server Compact setup, live VAT lookup, and a legacy ciphertext fixture. Staging and site startup remain unverified.

## Baseline

| Reference | Commit |
| --- | --- |
| Original baseline, local `4.x`, fork `4.x`, and upstream `4.x` | `b6520754a3793da1bd4157589459b6cac7f2ef8c` |
| Fork `main` at the start of the investigation | `e3670b692b270582b55f0bcef1b64910a19417e0` |

The baseline is an ancestor of `main`. Their tree diff contains only `REPOSITORY-WORKFLOW.md`, `UPSTREAM-SYNC.md`, and `ROADMAP.md` under `docs/maintenance/`. The build used a clean `git archive` of `main`, which therefore contains the original application and package declarations. The documentation branch is `docs/3-build-feasibility`.

The original checkout was clean on `main`, with `origin` pointing to the fork and `upstream` pointing to `smartstore/SmartStoreNET`. GitHub CLI verified the active account as `jasonfigueroa` with admin access to the fork. Issue #3 was open, Ready, and had no comments at preflight.

## Solutions and projects

The [full solution](../../src/SmartStoreNET.sln) includes 25 projects. The [minimal solution](../../src/SmartStoreNET.Minimal.sln) includes 10 of them. Both enable all listed projects in `Release|Any CPU` and also define `Debug`, `EFMigrations`, and `PluginDev` configurations. Their solution headers record Visual Studio 2019 and 2017, respectively. All 25 projects are traditional C# MSBuild projects with `ToolsVersion="15.0"` and `TargetFrameworkVersion` set to `v4.7.2`.

| Project type | Projects in the full solution | Included in the minimal solution |
| --- | --- | --- |
| Class libraries | `SmartStore.Core`, `SmartStore.Data`, `SmartStore.Services`, `SmartStore.Web.Framework` | All four |
| ASP.NET web applications | `SmartStore.Web`, `SmartStore.Admin` | Both |
| ASP.NET web application plug-ins with library output | `SmartStore.AmazonPay`, `SmartStore.Clickatell`, `SmartStore.DevTools`, `SmartStore.FacebookAuth`, `SmartStore.GoogleAnalytics`, `SmartStore.GoogleMerchantCenter`, `SmartStore.OfflinePayment`, `SmartStore.PayPal`, `SmartStore.Shipping`, `SmartStore.ShippingByWeight`, `SmartStore.Tax`, `SmartStore.WebApi` | `DevTools`, `OfflinePayment`, `Shipping`, `Tax` |
| Test and test-support libraries | `SmartStore.Core.Tests`, `SmartStore.Data.Tests`, `SmartStore.Services.Tests`, `SmartStore.Tests`, `SmartStore.Web.MVC.Tests` | None |
| Windows executables | `SmartStore.Packager`, `SmartStore.WebApi.Client` | Neither |

The web applications and plug-ins import `Microsoft.WebApplication.targets`. The plug-ins write output under the storefront's `Plugins` directory and can import `FixRazorIntellisense.targets` in `PluginDev` to copy dependencies for Razor tooling. The Release validation used desktop MSBuild from Visual Studio and the full solution.

## Workstation and prerequisites

| Item | Observed |
| --- | --- |
| Windows and shell | Windows x64, OS version `10.0.26300.0`, PowerShell `7.7.0` |
| Git and GitHub CLI | Git `2.56.1.windows.2`, `gh` `2.83.2`. Required for the repository workflow. |
| Visual Studio 2022 | Community `17.14.46` (`17.14.37930.15`). The installer copy of `vswhere` (`3.1.7`) found one complete 17.x installation and confirmed the ASP.NET and web development workload (`Microsoft.VisualStudio.Workload.NetWeb`). The queried desktop, data, Azure, Node.js, Python, native, game, extension, and separate Build Tools workload IDs were absent. |
| MSBuild and web tooling | x64 and x86 desktop MSBuild `17.14.60.43110`. Both the v17 web application targets and `Microsoft.Web.Publishing.Tasks.dll` are installed. The VS Roslyn compiler reports `4.14.0-3.26424.7`. |
| .NET Framework | The 4.7.2 targeting pack is registered in Visual Studio. Its `mscorlib.dll` (`4.7.3062.0`) and `RedistList/FrameworkList.xml` are present. The same file checks also found 4.5.2 and 4.8 reference assemblies. Runtime release key `534296` meets Microsoft's 4.8.1 threshold. [Runtime detection](https://learn.microsoft.com/en-us/dotnet/framework/install/how-to-determine-which-versions-are-installed) |
| Restore tooling | Visual Studio NuGet Build Tasks `6.14.4-rc.1`. Bundled CLI copies report `3.3.0` (`lib/nuget`) and `2.8.2` (`src/.nuget`). Neither bundled copy ran. |
| Test tooling | VS Test Platform `17.14.0-release-25203-01` is installed. The repository includes NUnit console and x86 console `2.6.0.12051`. |
| Modern .NET SDKs | `8.0.428`, `9.0.321`, `10.0.109`, and `10.0.116` are installed. The analysis used Visual Studio MSBuild because these projects need the desktop web application targets. |

The workstation already had the required compile-time prerequisites. On another workstation, use Visual Studio Installer to add **ASP.NET and web development** in Visual Studio 2022, or **Web development build tools** (`Microsoft.VisualStudio.Workload.WebBuildTools`) in Build Tools 2022. Both list the 4.7.2 targeting pack. If the reference assemblies are missing, select the 4.7.2 targeting pack in the installer or use Microsoft's 4.7.2 Developer Pack on a supported OS. A runtime release value alone does not verify the reference assemblies. [Visual Studio Community workload catalog](https://learn.microsoft.com/en-us/visualstudio/install/workload-component-id-vs-community?view=vs-2022) · [Build Tools workload catalog](https://learn.microsoft.com/en-us/visualstudio/install/workload-component-id-vs-build-tools?view=vs-2022) · [Developer Pack guidance](https://learn.microsoft.com/en-us/dotnet/framework/install/guide-for-developers)

## Legacy entry points and build tasks

| Entry point | What the inspected files do |
| --- | --- |
| [`ClickToBuild.cmd`](../../ClickToBuild.cmd) and [`build.bat`](../../build.bat) | Call `Deploy`. The batch wrapper tries bundled `vswhere` 2.1.3, recognizes `MSBuild\Current\Bin` under its historical "Visual Studio 2019" message, and falls back to older `vsvars32.bat` files. It invokes NuGet 3.3.0 against the full solution and proceeds to MSBuild without checking the restore exit code. |
| [`SmartStoreNET.proj`](../../SmartStoreNET.proj) and [`SmartStoreNET.Tasks.Targets`](../../SmartStoreNET.Tasks.Targets) | The default `Build` runs `Clean` then `Compile`. `Clean` deletes the storefront `Plugins` directory. `Deploy` also stages the storefront and admin under `build/Web`, copies native SQL Server Compact, V8, LibSass, and VC++ files and Roslyn tools, and uses `TransformXml` on staged configuration. `Package-Zip` is a separate target. |
| Root custom task libraries | Imports register Community Tasks `1.2.0.372`, Extension Pack assembly `4.0.0.0` (file `4.0.5.0`), and Visual Studio's `TransformXml` task. Community Tasks provides `NUnit`, `Attrib`, `XmlUpdate`, and `Zip`. The imported Extension Pack defines `UpdateAssemblyInfoFiles`, which the inspected root targets do not call. |
| [`ClickToTest.cmd`](../../ClickToTest.cmd) | Calls `build.bat /t:Test`. The root `Test` target can copy TeamCity add-ins to `lib/nunit/addins`, builds the full solution into `build/Compile`, and passes `*.Tests.dll` to the bundled NUnit runner. It writes `build/SmartStoreNET.Tests.xml`. The auxiliary `clr.bat` selects a CLR. `runpnunit.bat` launches agents on ports 8080 and 8081 and is outside the solution test path. |
| Solution project hooks | The storefront copies bundled native binaries and the pinned Roslyn toolset, and creates a plug-in placeholder. The admin and storefront have optional `MvcBuildViews` targets, disabled by default. `DevTools` deletes two MiniProfiler PDBs from its output tree. The data test post-build event attempts native SQL Server Compact copies for both an old package and the pinned package. |
| Package hooks reviewed before `Build` | The storefront imports V8 and LibSass native props for x86 and x64 plus CodeDOM `3.6.0` targets. These add file copies, and CodeDOM can stop `VBCSCompiler` by image path within its output directory before copy or clean. FacebookAuth imports BCL Build `1.0.21` for binding redirects and Visual Studio package validation. Services tests import NUnit adapter props that copy the adapter and supporting assemblies. The package archives also contain NuGet install scripts, which the separate restore and MSBuild commands do not call. |

The checks below used `Restore` and `Build` on the solution directly. The wrappers, root clean and staging targets, package install scripts, and PNUnit agents were inspected by reading their definitions or package contents. Staging and publishing remain unverified.

## NuGet configuration and restore

The solution tracks 24 `packages.config` files with 351 entries and 100 distinct package ID and version pairs. `SmartStore.Packager` has no manifest. Manifest `targetFramework` values range from `net45` to `net472` and describe package installation metadata. Every project itself builds against 4.7.2. `HintPath` and build imports expect packages under `src/packages` in `ID.Version` folders.

[`src/.nuget/NuGet.Config`](../../src/.nuget/NuGet.Config) disables source-control integration and declares no feeds. The inspected user and machine NuGet configuration listed NuGet.org v3 and Visual Studio Offline Packages. The runs supplied an explicit configuration with only the intended feed. [`NuGet.targets`](../../src/.nuget/NuGet.targets) contains an opt-in `nuget.exe install` path and a `CodeTaskFactory` download of `https://www.nuget.org/nuget.exe`. The checks explicitly set `RestorePackages`, `DownloadNuGetExe`, and `BuildPackage` to `false` and used modern MSBuild's `RestorePackagesConfig=true` switch. [Microsoft package restore guidance](https://learn.microsoft.com/en-us/nuget/consume-packages/package-restore)

All 100 packages were downloaded from NuGet.org's v3 flat container at their declared versions. The offline MSBuild restore exited `0` and produced 100 package directories and 100 `.nupkg` files under `src/packages`. It resolved the imported CodeDOM, native V8 and LibSass, BCL Build, and NUnit adapter files. The data tests' `xcopy` also references `SqlServerCompact.4.0.8482.1`, which the manifests do not declare. The pinned `Microsoft.SqlServer.Compact.4.0.8876.1` supplied both `x86` and `amd64` payloads.

## Validation and diagnostic evidence

Validation ran against disposable source exports. The child processes inherited a short allowlist of Windows and processor variables, a Windows-only `PATH`, and scratch directories for the process profile, temporary files, and NuGet caches. The build and test processes ran in the restricted sandbox. Only the HTTPS `curl.exe` fetch of manifest-pinned packages needed workstation network access. The investigation made no system installs, machine-wide settings changes, database server changes, or application changes.

| Check | Exit | Observed evidence | Assessment |
| --- | --- | --- | --- |
| First full-solution restore from a deep temporary path | `1` | MSBuild reported `MSB4198` and `MSB4023`, including `GetPathsOfAllDirectoriesAbove` and `%(FullPath)` evaluation failures beyond 260 characters. | Path length in this execution environment. A short export cleared project evaluation without an OS setting change. |
| Direct NuGet.org restore from the short export inside the sandbox | `-1` after cancellation | NuGet printed `Unable to load the service index` and `The remote name could not be resolved: 'api.nuget.org'`. An isolated `curl.exe --head` probe also exited `6`. | Sandbox DNS and network access. The same public endpoint returned HTTP 200 outside the sandbox, and all requested package versions downloaded. |
| Full-solution restore from the local feed | `0` | `Added package 'NUnit.2.6.3' to folder '<checkout>\src\packages'` and 100 restored package directories. | All declared package versions are retrievable. |
| x64 MSBuild, full solution, Release | `-1` after cancellation | Produced both web assemblies and all five test assemblies. It repeatedly started x86 MSBuild processes in `/nodemode:2` without completing. | The cause of the task-worker stall remains unconfirmed. |
| x86 MSBuild, fresh full-solution export, Release | `0` | `Build succeeded.`, `0 Warning(s)`, and `0 Error(s)`. All 25 emitted project outputs were present, including `SmartStore.Web.dll` and `SmartStore.Admin.dll` in the storefront's `bin` directory. | Confirms full-solution compilation with the original projects and dependency pins. The old SQL Server Compact copy printed `File not found`. The subsequent pinned package copied both native architectures. |
| Bundled NUnit x86 console `/help` | `-532459699` | `FileLoadException` for `nunit-console-runner` `2.6.0.12051`, with `Access is denied`. Windows displayed an application error dialog and the process exited. | Legacy runner startup failed under isolation before test discovery. The installed VS Test Platform loaded the pinned adapter. |
| VSTest discovery for `SmartStore.Core.Tests.dll` with adapter 2.2.0 | `0` | `NUnit VS Adapter 2.2.0.0 discovering tests is started`, followed by discovered cases. | Verified an existing runner and adapter combination without installing tooling. |
| VSTest run with all five assemblies | `1` | 583 cases reported, 450 passed, 131 failed, and 2 skipped. | The run executed compiled test assemblies. The failure groups below require separate follow-up. |

### Test results

VSTest `17.14.0` used an x86 test process and the restored `NUnitTestAdapter` `2.2.0` from the Services test project's manifest. The five assemblies reference NUnit `2.6.3`. The initial run used assemblies from the interrupted x64 build. The rerun used all five assemblies from the completed x86 build and produced the same outcome for every case.

| Assembly | Passed | Failed | Skipped | Notes |
| --- | ---: | ---: | ---: | --- |
| `SmartStore.Core.Tests` | 125 | 0 | 0 | Includes filesystem fixtures that write and delete a directory under their test output. |
| `SmartStore.Data.Tests` | 0 | 129 | 0 | NUnit reported a shared `GlobalSetup` failure for all 129 cases. EF's `DropCreateDatabaseAlways` initializer reached `SqlCeEngine.CreateDatabase()` and threw `SqlCeException: SQL Server Compact encountered problems when creating the database.` The fixture uses `SmartStore.Data.Tests.Db.sdf` beside its test assembly. The pinned native binaries were present. The underlying create failure remains unconfirmed. |
| `SmartStore.Services.Tests` | 167 | 2 | 2 | `Can_do_VAT_check` attempted a request to the live VIES SOAP integration and failed at DNS for `ec.europa.eu`. `Can_encrypt_and_decrypt2` reached the legacy ciphertext fixture after its round trip and failed with `CryptographicException: Bad Data.` The ciphertext check is a baseline test failure that needs an independent reproduction. |
| `SmartStore.Tests` | 4 | 0 | 0 | Test-support library with assertion self-tests. |
| `SmartStore.Web.MVC.Tests` | 154 | 0 | 0 | Includes MVC, routing, and validation tests. The test run did not start the storefront or administration site. |
| **Total** | **450** | **131** | **2** | Counts come from per-case TRX outcomes. |

### Commands

Run the inventory commands from the repository checkout. Set `$archive` to a new `.tar` file path in a scratch directory and `$checkout` to an empty directory at a short path. The export, feed, and results directories can be placed outside the repository checkout.

```powershell
git --version
gh --version
gh auth status --hostname github.com
gh api user --jq .login
gh issue view 3 --repo jasonfigueroa/SmartStoreNET --comments --json state,body,comments,projectItems
gh api repos/jasonfigueroa/SmartStoreNET/branches/main --jq .commit.sha
gh api repos/jasonfigueroa/SmartStoreNET/branches/4.x --jq .commit.sha
gh api repos/smartstore/SmartStoreNET/branches/4.x --jq .commit.sha
git status --short --branch
git remote -v
git branch -vv
git rev-parse 4.x origin/4.x
$baseline = 'b6520754a3793da1bd4157589459b6cac7f2ef8c'
$main = 'e3670b692b270582b55f0bcef1b64910a19417e0'
git merge-base --is-ancestor $baseline $main
git diff --name-only $baseline $main
git ls-files '*.sln' '*.csproj' '*/packages.config' '*.targets' '*.props' '*.cmd' '*.bat'
rg -n --glob '*.csproj' '<(TargetFrameworkVersion|OutputType|ProjectTypeGuids|Import)\b' src

$vswhere = Join-Path ${env:ProgramFiles(x86)} 'Microsoft Visual Studio/Installer/vswhere.exe'
& $vswhere -version '[17.0,18.0)' -products '*' -all -format json
& $vswhere -version '[17.0,18.0)' -products '*' -requires Microsoft.VisualStudio.Workload.NetWeb -property productId
& $vswhere -version '[17.0,18.0)' -products '*' -requires Microsoft.Net.Component.4.7.2.TargetingPack -property productId
$msbuild64 = & $vswhere -version '[17.0,18.0)' -products '*' -latest -find 'MSBuild/Current/Bin/amd64/MSBuild.exe'
$msbuild32 = & $vswhere -version '[17.0,18.0)' -products '*' -latest -find 'MSBuild/Current/Bin/MSBuild.exe'
& $msbuild64 -nologo -version
& $msbuild32 -nologo -version
dotnet --list-sdks
(Get-ItemProperty -LiteralPath 'HKLM:/SOFTWARE/Microsoft/NET Framework Setup/NDP/v4/Full').Release
git archive --format=tar --output=$archive $main
tar -xf $archive -C $checkout
```

The isolated restore probe used the NuGet.org v3 service index as its sole source. The successful restore used the same flags with `Offline.NuGet.Config`, a single local source pointing to a `feed` directory next to that file.

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="issue-3-local" value="feed" />
  </packageSources>
</configuration>
```

The network check used the first command below. To assemble the local feed, the investigation read the 24 tracked manifests, deduplicated ID and version pairs, and issued the second command once per package. `$id` and `$version` are the lowercased ID and normalized version from the manifest. `$output` names the package file in the feed directory. `curl` reported `8.23.0`.

```powershell
curl.exe --disable --head --silent --show-error --max-time 20 https://api.nuget.org/v3/index.json
$url = "https://api.nuget.org/v3-flatcontainer/$id/$version/$id.$version.nupkg"
curl.exe --disable --config NUL --proto '=https' --fail --silent --show-error --retry 1 --connect-timeout 12 --max-time 120 --output $output $url
```

Run these from the root of the exported tree. Set `$config` to the absolute path of the standalone NuGet configuration and `$results` to the absolute path of a writable test results directory. The initial run used `$msbuild64`. The successful x86 run also passed `-fileLogger` and `"-fileLoggerParameters:LogFile=$log;Verbosity=normal"` to `Build`, with `$log` outside the exported tree.

```powershell
$msbuild = $msbuild32
$restore = @(
    'src/SmartStoreNET.sln', '-nologo', '-noAutoResponse', '-nodeReuse:false', '-verbosity:minimal',
    '-t:Restore', '-p:RestorePackagesConfig=true', "-p:RestoreConfigFile=$config",
    '-p:RestoreNoHttpCache=true', '-p:RestoreDisableParallel=true', '-p:RestorePackages=false',
    '-p:DownloadNuGetExe=false', '-p:BuildPackage=false'
)
& $msbuild @restore
$LASTEXITCODE

$build = @(
    'src/SmartStoreNET.sln', '-nologo', '-noAutoResponse', '-nodeReuse:false', '-verbosity:minimal',
    '-t:Build', '-p:Configuration=Release', '-p:Platform=Any CPU', '-p:VisualStudioVersion=17.0',
    '-p:UseSharedCompilation=false', '-p:RestorePackages=false', '-p:DownloadNuGetExe=false',
    '-p:BuildPackage=false'
)
& $msbuild @build
$LASTEXITCODE

$vstest = & $vswhere -version '[17.0,18.0)' -products '*' -latest -find 'Common7/IDE/Extensions/TestPlatform/vstest.console.exe'
$adapter = '/TestAdapterPath:src/packages/NUnitTestAdapter.2.2.0/build'
& $vstest src/Tests/SmartStore.Core.Tests/bin/Release/SmartStore.Core.Tests.dll /ListTests /Platform:x86 $adapter
$LASTEXITCODE
$suites = 'SmartStore.Core.Tests', 'SmartStore.Data.Tests', 'SmartStore.Services.Tests', 'SmartStore.Tests', 'SmartStore.Web.MVC.Tests'
$assemblies = foreach ($suite in $suites) { "src/Tests/$suite/bin/Release/$suite.dll" }
& $vstest @assemblies /Platform:x86 $adapter "/ResultsDirectory:$results" '/Logger:trx;LogFileName=baseline.trx'
$LASTEXITCODE
```

The earlier probe `& .\lib\nunit\nunit-console-x86.exe /help` produced the application error dialog in the validation table. The verified test procedure uses VSTest.

## Recommended follow-up

1. Refine [#4, reproducible application build](https://github.com/jasonfigueroa/SmartStoreNET/issues/4) around a clean, short-path checkout, explicit NuGet v3 configuration, and the verified x86 desktop MSBuild commands. Record the x64 task-worker stall separately and confirm whether it reproduces in a normal development session. Treat the root staging and packaging targets as separate checks with their own acceptance criteria.
2. Refine [#11, automated test baseline](https://github.com/jasonfigueroa/SmartStoreNET/issues/11) around the pinned adapter and x86 VSTest. Record the bundled console startup failure, isolate SQL Server Compact fixture creation in a disposable directory, separate the live VIES dependency from repeatable unit tests, and reproduce the legacy ciphertext fixture independently. Track fixes separately once their causes are confirmed.
3. Refine [#5, local development environment](https://github.com/jasonfigueroa/SmartStoreNET/issues/5) after the build sequence has been repeated. Use the existing local database and runtime issues to validate storefront and admin startup with non-production data.
