# TkpCostCompare

## ディレクトリ構成

```text
TkpCostCompare/
├─ docs/
│  ├─ architecture/
│  ├─ decisions/
│  └─ requirements/
├─ src/
│  ├─ backend/
│  │  ├─ TkpCostCompare.Api/
│  │  │  └─ TkpCostCompare.Api.csproj
│  │  ├─ TkpCostCompare.Application/
│  │  │  └─ TkpCostCompare.Application.csproj
│  │  ├─ TkpCostCompare.Domain/
│  │  │  └─ TkpCostCompare.Domain.csproj
│  │  ├─ TkpCostCompare.Infrastructure/
│  │  │  └─ TkpCostCompare.Infrastructure.csproj
│  │  ├─ TkpCostCompare.Contracts/
│  │  │  └─ TkpCostCompare.Contracts.csproj
│  │  └─ TkpCostCompare.Shared/
│  │     └─ TkpCostCompare.Shared.csproj
│  ├─ frontend/
│  │  └─ angular-app/
│  │     ├─ angular.json
│  │     ├─ package.json
│  │     ├─ tsconfig.json
│  │     ├─ tsconfig.app.json
│  │     └─ tsconfig.spec.json
│  └─ mobile/
│     ├─ android/
│     └─ package.json
├─ tests/
│  ├─ backend/
│  │  ├─ TkpCostCompare.UnitTests/
│  │  │  └─ TkpCostCompare.UnitTests.csproj
│  │  └─ TkpCostCompare.IntegrationTests/
│  │     └─ TkpCostCompare.IntegrationTests.csproj
│  ├─ frontend/
│  └─ mobile/
├─ deploy/
│  ├─ local/
│  └─ android/
├─ scripts/
├─ tools/
├─ .java-version
├─ .node-version
├─ Directory.Build.props
├─ global.json
└─ TkpCostCompare.sln
```

## アーキテクチャ方針

- バックエンドはC#で、クリーンアーキテクチャのレイヤー境界を守る。
- フロントエンドはAngularを使用する。
- Android版はAngularの成果物をCapacitorでラップして配布する。
- 現時点では実装コードを置かず、ディレクトリ構成のみ作成する。

## 現在のフェーズ

現在は実装前の準備フェーズです。アプリケーションコードおよびAndroidネイティブプロジェクトはまだ作成しません。

- Android配布方式: [ADR 0001](docs/decisions/0001-android-delivery-strategy.md)
- 開発環境と対応バージョン: [開発環境](docs/architecture/development-environment.md)
- 開発ツールの最小インストール手順: [開発ツール導入TODO](docs/requirements/development-tools-todo.md)
- Androidの着手・リリース条件: [Android準備要件](docs/requirements/android-readiness.md)
