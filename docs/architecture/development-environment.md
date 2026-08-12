# 開発環境

- 最終確認日: 2026-08-12

実際のインストールは、[開発ツール導入TODO](../requirements/development-tools-todo.md) に従う。

## 採用バージョン

| 対象 | 採用範囲 | 備考 |
| --- | --- | --- |
| .NET | .NET SDK 10.0.302 | `global.json` で完全固定、`TargetFramework` は `net10.0` |
| Angular | 22系 | 実装開始前に現在の18系設定を更新する |
| TypeScript | 6.0以上6.1未満 | Angular 22の互換範囲 |
| Node.js | 22.22.3以上23未満 | Angular 22とCapacitor 8の共通範囲 |
| Capacitor | 8系 | Androidラッパーとして採用 |
| JDK | 17 | `.java-version` でメジャーバージョンを固定 |
| Android SDK Command-Line Tools | 安定版 | `sdkmanager` を含む。Android Studioは使用しない |
| Android SDK | API 36 | Capacitor 8の `compileSdk`・`targetSdk` 基準 |
| Android最小API | API 24 | Capacitor 8のサポート下限 |
| Android Studio | 任意 | SDK管理やネイティブ調査が必要な場合だけ使用する |

## 必要なコマンド

次のコマンドがすべて成功することを、実装開始の前提とする。

```powershell
node --version
npm --version
dotnet --info
java -version
javac -version
sdkmanager --version
adb version
```

Android SDK Command-Line Toolsを取得し、`sdkmanager` でAndroid SDK Platform API 36、SDK Build-Tools 36.0.0、Platform-Toolsを導入する。ライセンスは `sdkmanager --licenses` で確認する。

`JAVA_HOME` はJDK 17、`ANDROID_HOME` はAndroid SDKの配置先を指定する。`PATH` にはJDK、Command-Line Tools、Platform-Toolsを追加する。`ANDROID_SDK_ROOT` は新規設定に使用しない。

エミュレーターは任意とする。使用する場合だけEmulatorとAPI 24以上のSystem Imageを導入する。エミュレーターを使用しない場合は、USBデバッグを有効にした実機で確認する。

## 更新ルール

- Angular、Capacitor、Android SDKのメジャー更新は互換表を確認し、別PRで行う。
- バージョン範囲を変更した場合は、この文書の日付と参照情報も更新する。
- Node.jsは `.node-version`、JDKは `.java-version`、.NET SDKは `global.json` を正本とし、文書だけを先に変更しない。
- npm依存関係を追加したPRには `package-lock.json` を含め、CIでは `npm ci` を使用する。
- 開発端末固有のSDKパスや秘密情報をリポジトリへコミットしない。

## 参照

- [Angular公式バージョン互換表](https://angular.dev/reference/versions)
- [Angular公式リリース方針](https://angular.dev/reference/releases)
- [Capacitor公式環境要件](https://capacitorjs.com/docs/getting-started/environment-setup)
- [Android公式環境変数ガイド](https://developer.android.com/tools/variables)
- [Android SDK Manager公式ガイド](https://developer.android.com/tools/sdkmanager)
- [Android公式JDK要件](https://developer.android.com/build/jdks)
- [Android公式コマンドラインビルド](https://developer.android.com/build/building-cmdline)
- [.NET公式サポートポリシー](https://dotnet.microsoft.com/platform/support/policy/dotnet-core)
- [.NET 10公式ダウンロード](https://dotnet.microsoft.com/download/dotnet/10.0)
- [global.json公式リファレンス](https://learn.microsoft.com/dotnet/core/tools/global-json)
