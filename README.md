# <検証プロジェクトのタイトル>

## 概要

### 検証の背景

<背景を記述>

### 検証の内容

<検証内容を記述>

### 検証の目的

<検証の目的を記述>

### 完了日の目標

<完了日の目標を記述（任意）>

### 検証の成功基準/KPI

- KPI 1: <具体的な指標>
- KPI 2: <具体的な指標>

### 検証の範囲/対象リソース

- Azure リソース 1
- Azure リソース 2

### 検証の前提条件

- 前提条件 1
- 前提条件 2

### 想定される結果/仮説

<想定される結果や仮説を記述（任意）>

## 検証環境

### アーキテクチャ

```mermaid
graph TB
    subgraph Azure
        A[リソース A]
        B[リソース B]
    end
    A --> B
```

### 補足図

<通信フローなどの補足図を必要に応じて追加>

### 検証環境のセットアップ

**前提条件**:
- 前提条件 1
- 前提条件 2

1. 環境変数の設定

   ```bash
   # Azure CLI でログイン
   az login
   
   # サブスクリプションの設定
   az account set --subscription $AZURE_SUBSCRIPTION_ID
   ```

2. リソースのプロビジョニング

   ```bash
   # プロビジョニングの実行（非同期）
   ./scripts/provision.sh
   
   # 進捗確認
   ./scripts/provision_status.sh
   ```

3. アプリケーションのデプロイ（必要な場合）

   ```bash
   # デプロイの実行（非同期）
   ./scripts/deploy.sh
   
   # 進捗確認
   ./scripts/deploy_status.sh
   ```

## 検証の実行

1. 検証スクリプトの実行

   ```bash
   ./scripts/run_test_<slug>.sh
   ```

2. 結果の確認

   ```bash
   cat docs/results/<YYYY-MM-DD-slug>.md
   ```

## 検証結果のまとめ

### 結果

<検証完了後に記載>

### 含意

<検証完了後に記載>

### 今後の課題

<検証完了後に記載>

## 参考情報

- [参考リンク 1](https://example.com)
- [参考リンク 2](https://example.com)

