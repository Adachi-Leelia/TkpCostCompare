# 開発ツール導入TODO

- 対象OS: Windows
- 最終確認日: 2026-08-12
- 方針: Android Studioと必須でないツールは導入せず、VS Codeとコマンドラインで開発する

## 導入先の区分

この文書では、導入先を次のように区別する。

| 区分 | 意味 |
| --- | --- |
| OS環境 | PC本体またはWindowsの現在のユーザー環境へ導入し、ターミナルから使用する |
| ユーザー領域 | 現在のユーザーのフォルダーへ展開し、環境変数で参照する |
| Android SDK内 | `ANDROID_HOME` 以下へ `sdkmanager` で導入する |
| VS Code拡張 | VS Code内だけへ導入する。今回の必須項目はない |

管理者権限が不要な選択肢が提供されている場合は、現在のユーザーだけを対象にする。チーム全員が使用する共有PCでない限り、PC全体への導入は必須としない。

## 現在の確認結果

2026-08-12時点で、このPCから確認できた状態を記録する。導入前に再確認し、既に条件を満たしている項目は再インストールしない。

| 対象 | 現在の状態 |
| --- | --- |
| VS Code | 1.127.0を検出。再インストールおよび必須拡張機能なし |
| Node.js・npm | 未検出 |
| .NET | `dotnet.exe` のみ検出、SDKは0件 |
| JDK | `java`・`javac` ともに未検出 |
| Android SDK | `sdkmanager`・`adb` ともに未検出 |

## 必須インストールTODO

ブラウザで個別にダウンロードするものは、Node.js、.NET SDK、JDK、Android SDK Command-Line Toolsの4件だけである。Android SDKの3パッケージは、Command-Line Tools配置後に1つの `sdkmanager` コマンドで導入する。

| 完了 | 対象 | バージョン | 導入先 | VS Code拡張か | 用途 |
| --- | --- | --- | --- | --- | --- |
| [ ] | Node.js | 22.22.3 | OS環境 | いいえ | AngularとCapacitorの実行。npmを同梱 |
| [ ] | .NET SDK | 10.0.302 | OS環境 | いいえ | C#バックエンドのビルドとテスト |
| [ ] | Microsoft Build of OpenJDK | JDK 17 LTSの最新セキュリティパッチ | OS環境 | いいえ | GradleとAndroid Gradle Pluginの実行 |
| [ ] | Android SDK Command-Line Tools | 安定版 | ユーザー領域 | いいえ | `sdkmanager` によるAndroid SDK管理 |
| [ ] | Android SDK Platform-Tools | 安定版 | Android SDK内 | いいえ | 実機接続に使用する `adb` |
| [ ] | Android SDK Platform | API 36 | Android SDK内 | いいえ | Androidアプリのコンパイル |
| [ ] | Android SDK Build-Tools | 36.0.0 | Android SDK内 | いいえ | APKの生成・署名・検証 |

必須のVS Code拡張機能はない。上表のツールは、VS Codeの拡張機能画面からはインストールしない。

## 導入手順

### 1. CPUアーキテクチャを確認する

```powershell
$env:PROCESSOR_ARCHITECTURE
```

通常のIntel/AMD製Windows PCはx64、Windows on ARM端末はARM64を選択する。以降のインストーラーは結果に合うものを選ぶ。

### 2. Node.jsを導入する

- [ ] [Node.js公式アーカイブ](https://nodejs.org/en/download/archive/v22.22.3)から22.22.3のWindows用MSIを取得する。
- [ ] インストーラーでNode.jsとnpmを導入する。追加ツールを自動導入するオプションは選択しない。
- [ ] 新しいPowerShellを開き、`node --version` が `v22.22.3`、`npm --version` が値を返すことを確認する。

### 3. .NET SDKを導入する

- [ ] [.NET 10公式ダウンロード](https://dotnet.microsoft.com/download/dotnet/10.0)からSDK 10.0.302のWindows用インストーラーを取得する。
- [ ] 「Runtime」ではなく「SDK」を導入する。SDKに必要なRuntimeが含まれるため、Runtimeを別途導入しない。
- [ ] 新しいPowerShellを開き、`dotnet --list-sdks` に `10.0.302` が表示されることを確認する。

### 4. JDKを導入する

- [ ] [Microsoft Build of OpenJDK公式ダウンロード](https://learn.microsoft.com/java/openjdk/download)からJDK 17 LTSの最新Windows用インストーラーを取得する。
- [ ] `PATH` への追加と `JAVA_HOME` の設定を有効にする。JREはJDKに含まれるため、別途導入しない。
- [ ] 新しいPowerShellを開き、`java -version` と `javac -version` のメジャーバージョンが17であることを確認する。

### 5. Android SDK Command-Line Toolsを配置する

- [ ] [Android公式ダウンロード](https://developer.android.com/studio#command-tools)の「Command line tools only」からWindows用ZIPを取得する。Android Studioは取得しない。
- [ ] ZIPの内容を、最終的に次の構造になるようユーザー領域へ配置する。

```text
%LOCALAPPDATA%\Android\Sdk\
└─ cmdline-tools\
   └─ latest\
      ├─ bin\
      │  └─ sdkmanager.bat
      ├─ lib\
      ├─ NOTICE.txt
      └─ source.properties
```

- [ ] ユーザー環境変数 `ANDROID_HOME` を `%LOCALAPPDATA%\Android\Sdk` に設定する。
- [ ] ユーザー環境変数 `PATH` に `%ANDROID_HOME%\cmdline-tools\latest\bin` と `%ANDROID_HOME%\platform-tools` を追加する。
- [ ] 新しいPowerShellを開き、`sdkmanager --version` が値を返すことを確認する。

`ANDROID_SDK_ROOT` は非推奨のため、新規設定しない。既に設定されている場合は `ANDROID_HOME` と同じ値であることを確認する。

### 6. 必要なAndroid SDKパッケージだけを導入する

```powershell
sdkmanager --sdk_root="$env:ANDROID_HOME" "platform-tools" "platforms;android-36" "build-tools;36.0.0"
sdkmanager --sdk_root="$env:ANDROID_HOME" --licenses
```

- [ ] 1つ目のコマンドが成功する。
- [ ] 使用条件を確認し、同意する場合に限ってライセンスを受諾する。
- [ ] `adb version` が値を返すことを確認する。

## 最終確認

すべてのインストール後に新しいPowerShellを開き、次を実行する。

```powershell
node --version
npm --version
dotnet --list-sdks
java -version
javac -version
sdkmanager --version
adb version
```

次をすべて満たしたら、このTODOを完了とする。

- [ ] Node.jsが22.22.3である。
- [ ] .NET SDK一覧に10.0.302が含まれる。
- [ ] `java` と `javac` のメジャーバージョンが17である。
- [ ] `sdkmanager` と `adb` が実行できる。
- [ ] `sdkmanager --sdk_root="$env:ANDROID_HOME" --list` のInstalled packagesに `platform-tools`、`platforms;android-36`、`build-tools;36.0.0` が表示される。

## インストールしないもの

最小構成を維持するため、次は現時点でインストールしない。

| 対象 | 理由 |
| --- | --- |
| Android Studio | Command-Line Toolsでビルドできるため |
| Android Emulator・System Image | 実機で確認する方針のため |
| Gradleのグローバル版 | 将来生成されるGradle Wrapperを使用するため |
| Angular CLIのグローバル版 | プロジェクトローカル版をnpm scriptsから実行するため |
| Capacitor CLIのグローバル版 | プロジェクトローカル版を `npx` から実行するため |
| npmの個別インストール | Node.jsに同梱されるため |
| .NET Runtime・ASP.NET Core Runtime | .NET SDKに開発に必要なRuntimeが含まれるため |
| JRE | JDKに含まれるため |
| Kotlinコンパイラー | AndroidプロジェクトのGradle依存関係として取得されるため |
| Android NDK・CMake | 現在のCapacitor構成ではネイティブC/C++を使用しないため |
| VS Code拡張機能 | ビルドには不要なため。編集支援が必要になった時点で個別に判断する |

## 条件付きで導入するもの

- Windowsが接続したAndroid実機を認識せず、`adb devices` に表示されない場合だけ、端末メーカー公式のUSBドライバーを導入する。
- ネイティブAndroidコードの調査やGUIによるSDK管理が必要になった場合だけ、Android Studioの導入を別途判断する。
- エミュレーターによる複数APIレベルの検証が必要になった場合だけ、Android Emulatorと対象System Imageを導入する。

## 今は実行しないこと

依存関係のlockfileとアプリケーション実装がまだ存在しないため、現時点では `npm install`、`npm ci`、CapacitorのAndroidプロジェクト生成、Gradleビルドを実行しない。これらは実装開始ゲートを満たした後に別PRで行う。
