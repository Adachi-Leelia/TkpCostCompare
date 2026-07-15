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
│     └─ android/
│        └─ package.json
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
├─ Directory.Build.props
└─ TkpCostCompare.sln
```

## アーキテクチャ方針

- バックエンドはC#で、クリーンアーキテクチャのレイヤー境界を守る。
- フロントエンドはAngularを想定する。
- Android向けに配布するアプリケーションを想定するが、Webアプリケーション化やラッピング方式などの決定は遅らせられる構成にする。
- 現時点では実装コードを置かず、ディレクトリ構成のみ作成する。
