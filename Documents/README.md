# Solar Radiation API - デプロイ・起動ガイド

## 概要

外部日射量DBの日射量データを取得するサーバーレスAPIと、デモ用フロントエンドをAWSにデプロイする。

## 前提条件

### ローカル環境

- Node.js 18以上
- AWS CLI v2
- AWS SAM CLI
- Python 3.11（Lambda開発用）

### AWS環境

- AWSアカウント
- 適切なIAM権限を持つプロファイル

## クイックスタート

### 1. 一発デプロイ

```powershell
# プロジェクトルートで実行
.\deploy.bat
```

デプロイ完了後、カスタムドメインURLとCloudFront URLが表示される。

### 2. 手動デプロイ（ステップバイステップ）

#### フロントエンドビルド

```powershell
cd frontend
npm install
npm run build
cd ..
```

#### SAMビルド・デプロイ（APIスタック）

```powershell
sam build
sam deploy --profile your_profile --no-confirm-changeset
```

#### Webスタック（S3 + CloudFront）をデプロイ

```powershell
$REST_API_ID = aws cloudformation describe-stacks `
    --stack-name solar-radiation-api `
    --profile your_profile `
    --query "Stacks[0].Outputs[?OutputKey=='RestApiId'].OutputValue" `
    --output text

$API_DOMAIN = "$REST_API_ID.execute-api.ap-northeast-1.amazonaws.com"

sam deploy `
  --template-file template-web.yaml `
  --stack-name solar-radiation-web `
  --profile your_profile `
  --no-confirm-changeset `
  --parameter-overrides ApiDomainName=$API_DOMAIN OriginVerifyHeader=x-origin-verify OriginVerifyValue=your-secret-value ProjectName=solar-radiation BaseDomainName=example.com SubDomain=solar-radiation HostedZoneId=ZXXXXXXXXXXXXX AcmCertificateArn=arn:aws:acm:us-east-1:123456789012:certificate/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

$DIST_ID = aws cloudformation describe-stacks `
    --stack-name solar-radiation-web `
    --profile your_profile `
    --query "Stacks[0].Outputs[?OutputKey=='CloudFrontDistributionId'].OutputValue" `
    --output text
```

#### API Gateway Resource Policy の適用

```powershell
powershell -NoProfile -File scripts\\apply_api_policy.ps1 -RestApiId $REST_API_ID -DistributionId $DIST_ID -Region ap-northeast-1 -Profile your_profile
```

※ Resource PolicyはCloudFront Distribution ARNを条件にし、Lambda側の `x-origin-verify` で多層防御します。

#### フロントエンドをS3にアップロード

```powershell
# スタック出力からバケット名を取得
$BUCKET = aws cloudformation describe-stacks `
    --stack-name solar-radiation-web `
    --profile your_profile `
    --query "Stacks[0].Outputs[?OutputKey=='WebsiteBucketName'].OutputValue" `
    --output text

# アップロード
aws s3 sync frontend/dist s3://$BUCKET/ --delete --profile your_profile
```

## 設定

### samconfig.toml

```toml
[default.deploy.parameters]
stack_name = "solar-radiation-api"
region = "ap-northeast-1"
profile = "your_profile"
```

### 環境変数（Lambda）

| 変数名 | 説明 | デフォルト |
|--------|------|-----------|
| ORIGIN_VERIFY_HEADER | 検証ヘッダー名 | x-origin-verify |
| ORIGIN_VERIFY_VALUE | 検証ヘッダー値 | your-secret-value |

## ローカル開発

### フロントエンド開発サーバー

```powershell
cd frontend
npm run dev
```

http://localhost:5173 でアクセス可能。

### Lambda関数のローカルテスト

```powershell
sam local invoke SolarRadiationFunction -e events/test.json
```

## スタック削除

```powershell
# WebスタックのS3バケットを空にする
$BUCKET = aws cloudformation describe-stacks `
    --stack-name solar-radiation-web `
    --profile your_profile `
    --query "Stacks[0].Outputs[?OutputKey=='WebsiteBucketName'].OutputValue" `
    --output text

aws s3 rm s3://$BUCKET --recursive --profile your_profile

# Webスタック削除
sam delete --stack-name solar-radiation-web --profile your_profile --no-prompts

# APIスタック削除
sam delete --stack-name solar-radiation-api --profile your_profile --no-prompts
```

## トラブルシューティング

### デプロイエラー

**症状**: `sam deploy` が失敗する

**対処**:
1. AWS CLIの認証情報を確認: `aws sts get-caller-identity --profile your_profile`
2. SAMのキャッシュをクリア: `.aws-sam/` フォルダを削除
3. 再ビルド: `sam build`

### API 403エラー

**症状**: API呼び出しで403が返る

**対処**:
- CloudFront経由でアクセスしているか確認
- API Gateway Resource PolicyでCloudFront以外は拒否される（仕様）
- 直接API Gateway URLにアクセスしている場合は403になる

### フロントエンドが表示されない

**症状**: CloudFront URLにアクセスしても何も表示されない

**対処**:
1. S3バケットにファイルがアップロードされているか確認
2. CloudFrontのキャッシュを無効化:
   ```powershell
   aws cloudfront create-invalidation --distribution-id $DIST_ID --paths "/*" --profile your_profile
   ```

## 関連ドキュメント

- [実装計画書](implementation-plan.md)
- [プログラム仕様書](program-spec.md)
- [画面マニュアル](screen-manual.md)
- [評価試験表](test-plan.md)
- [セキュリティ仕様書](security-spec.md)
- [API使用例](api-usage.md)
