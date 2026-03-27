# 実装計画書

## プロジェクト概要

| 項目 | 内容 |
|------|------|
| プロジェクト名 | Solar Radiation API |
| 目的 | 外部日射量DBの日射量データをセキュアに取得するAPIの提供 |
| 対象ユーザー | ソーラーバッテリー計算システム（Vue3） |

## システム要件

### 機能要件

1. **日射量データ取得API**
   - 緯度経度または3次メッシュを入力として受け付ける
   - 方位角0°・傾斜角50°の月別日射量（1〜12月）を返却
   - JSON形式でレスポンス

2. **デモ用フロントエンド**
   - 地図連携による位置指定
   - APIの動作確認用UI

### 非機能要件

1. **セキュリティ**
   - CloudFront経由のアクセスのみ許可
   - API Gatewayへの直接アクセスを遮断

2. **パフォーマンス**
   - Lambda関数のタイムアウト: 30秒
   - CloudFrontによるキャッシュ（静的ファイル）

## アーキテクチャ設計

### システム構成図

```mermaid
flowchart LR
    subgraph client [クライアント]
        Browser[ブラウザ]
    end
    
    subgraph aws [AWS Cloud]
        CF[CloudFront]
        S3[S3 Bucket]
        APIGW[API Gateway]
        Lambda[Lambda]
    end
    
    subgraph external [外部]
        外部日射量DB[外部日射量API]
    end
    
    Browser -->|HTTPS| CF
    CF -->|静的ファイル| S3
    CF -->|/api/*| APIGW
    CF -.->|x-origin-verify| APIGW
    APIGW --> Lambda
    Lambda --> 外部日射量DB
```

### セキュリティ設計

多層防御を採用:

1. **API Gateway Resource Policy**  
   CloudFront Distribution以外の `execute-api:Invoke` を拒否（デプロイスクリプトで適用）
2. **CloudFront OAC**  
   S3オリジンへのアクセス制御に利用
3. **Lambdaヘッダー検証**  
   `x-origin-verify` ヘッダーが不一致の場合は403を返却

この方式により、API GatewayのURLを知っていても直接アクセスできない。

## 実装スケジュール

| フェーズ | 作業内容 | 成果物 |
|---------|---------|--------|
| 1 | 既存ファイル退避 | Sample/ |
| 2 | SAMテンプレート作成 | template.yaml / template-web.yaml |
| 3 | Lambda関数実装 | lambda/handler.py |
| 4 | フロントエンド作成 | frontend/ |
| 5 | デプロイスクリプト作成 | deploy.bat / scripts/apply_api_policy.ps1 |
| 6 | ドキュメント作成 | Documents/ |
| 7 | デプロイ・テスト | - |

## 技術スタック

| カテゴリ | 技術 |
|----------|------|
| IaC | AWS SAM（APIスタック + Webスタック） |
| バックエンド | Python 3.11 (Lambda) |
| フロントエンド | Vue 3 + Vuetify 3 + Vite |
| ホスティング | S3 + CloudFront |
| API | API Gateway REST API |

## リスクと対策

| リスク | 影響度 | 対策 |
|--------|--------|------|
| 外部日射量DBのHTML構造変更 | 高 | パーサーの柔軟な設計、エラーハンドリング |
| 外部日射量APIの応答遅延 | 中 | Lambdaタイムアウトを30秒に設定 |
| CloudFront障害 | 低 | AWSのSLAに依存 |
