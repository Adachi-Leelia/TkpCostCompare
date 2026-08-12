# ADR 0001: AngularとCapacitorによるAndroid配布

- ステータス: 承認
- 決定日: 2026-08-12

## 背景

本リポジトリはAngularフロントエンドとAndroid配布用の領域を持つ一方、Android化の方式が未決定だった。方式が決まらないまま実装を始めると、画面の二重実装、ディレクトリ責務の重複、ビルド手順の分岐が発生する。

## 決定

- UIの正本は `src/frontend/angular-app` のAngularアプリケーションとする。
- Android版はCapacitor 8系でAngularのビルド成果物をラップする。
- `src/mobile` をCapacitorワークスペース、`src/mobile/android` を将来生成するAndroidネイティブプロジェクトの配置先とする。
- パッケージ管理にはnpmを使用し、依存関係を追加する際はlockfileをコミットする。
- Androidネイティブプロジェクトは、Angularがサポート対象バージョンへ更新され、最小のWebビルドが成功してから生成する。
- Google Playは使用せず、署名済みのRelease APKを利用者が直接ダウンロードしてインストールする。
- APKのビルドと署名にはAndroid SDK Command-Line Tools、JDK 17、Gradle Wrapperを使用する。Android Studioは任意とする。
- 更新版は同一のApplication IDとアプリ署名鍵を使用し、`versionCode` を増加させる。
- アプリ署名鍵はプロジェクトが管理し、リポジトリおよび公開配布先へ保存しない。
- APKはHTTPSで提供し、バージョン情報とSHA-256チェックサムを併記する。

## 理由

- Angularの画面をWeb版とAndroid版で共有できる。
- CapacitorはWebアプリケーションへ後から導入でき、必要な場合だけネイティブAPIを追加できる。
- Android Studioを必須にせず、VS Codeと標準のコマンドラインツールだけでビルドできる。
- ストア審査やストア公開を経ず、想定利用者へ直接配布できる。

## 影響

- WebViewで満たせない要件は、Capacitorプラグインまたは限定的なネイティブコードとして別途判断する。
- オフライン動作、端末権限、バックグラウンド処理、通知などは、要件確定後に個別のADRを作成する。
- 現在のAngular 18設定はサポート対象外であるため、アプリケーション実装前に更新する。
- 利用者はAPKを取得したアプリに対して「不明なアプリのインストール」を許可する必要がある。
- 自動更新は提供せず、利用者が更新版APKをダウンロードして上書きインストールする。
- 署名鍵を失うと既存インストールへの更新を継続できないため、バックアップとアクセス管理が必要になる。
- Androidの開発者確認制度を定期的に確認し、直接配布へ適用される前にAndroid Developer Consoleで必要な確認とパッケージ登録を行う。

## 今回の対象外

- Angularの画面、ルーティングおよび状態管理
- API、ドメインおよびデータベース実装
- Capacitor依存関係と設定ファイル
- Gradleプロジェクト、AndroidManifestおよびネイティブコード
- 署名鍵、APK配布サーバー、Android Developer ConsoleおよびCI/CDの実設定

## 参照

- [Capacitor公式ドキュメント](https://capacitorjs.com/docs)
- [Capacitor Android公式ドキュメント](https://capacitorjs.com/docs/android)
- [Android公式アプリ署名ガイド](https://developer.android.com/studio/publish/app-signing)
- [Android公式コマンドラインビルド](https://developer.android.com/build/building-cmdline)
- [Android SDK Manager公式ガイド](https://developer.android.com/tools/sdkmanager)
- [Android公式JDK要件](https://developer.android.com/build/jdks)
- [Android開発者確認](https://developer.android.com/developer-verification)
