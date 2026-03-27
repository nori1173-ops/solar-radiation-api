# セキュリティ仕様書

## 目的

CloudFront経由の静的サイト以外からのAPI利用を防ぐ。
CloudFront経由の保証は **Lambda の x-origin-verify ヘッダー検証** で行う。

## アーキテクチャ構成図

<img src="images/security-architecture.svg" alt="セキュリティアーキテクチャ" width="800" />

**アクセスフロー:**

1. **許可されるアクセス（緑）**: ユーザー → CloudFront → API Gateway → Lambda
   - CloudFrontがオリジンへ転送時に `x-origin-verify` ヘッダーを付与
   - Lambdaがヘッダー値を検証し、一致すれば処理を継続

2. **遮断されるアクセス（赤）**: 攻撃者 → API Gateway（直接）
   - `x-origin-verify` ヘッダーが存在しない、または値が不一致
   - Lambdaが403を返却

## セキュリティ方針

1. **CloudFront経由保証（Lambdaヘッダー検証）** ← 主要な防御
   - CloudFrontがオリジンに転送する際、秘密のカスタムヘッダーを付与
   - Lambdaで値を検証し、不一致なら403を返却
   - クライアントがヘッダーを偽装しても、CloudFrontが設定値で上書きするため安全

2. **静的配信の保護（S3 + CloudFront OAC）**
   - S3バケットは公開禁止
   - CloudFront Origin Access Control (OAC) 経由のみ許可

## 適用範囲

- 対象API: `solar-radiation-api` のREST API (`xxxxxxxxxx`)
- 対象Lambda: `solar-radiation-api-api`

## デプロイ環境情報（2026年2月3日時点）

| 項目 | 値 | 説明 |
|------|-----|------|
| Custom Domain | `solar-radiation.example.com` | 公開エンドポイント |
| CloudFront Distribution ID | `EXXXXXXXXXXXXX` | DistributionのID |
| API Base Path (CloudFront経由) | `/api/solar-radiation` | 推奨アクセス経路 |
| API Gateway REST API ID | `xxxxxxxxxx` | 直接アクセス不可 |
| API Gateway直接URL | `xxxxxxxxxx.execute-api.ap-northeast-1.amazonaws.com/prod/` | 直接アクセス禁止 |
| S3 Bucket | `solar-radiation-web-website-123456789012` | 静的サイトホスト |
| Lambda Function | `solar-radiation-api-api` | API処理 |

**公開API URL:**
```
https://solar-radiation.example.com/api/solar-radiation?m=50342088
```

> **重要**: API Gateway への直接アクセスは遮断されています。必ずCloudFront経由でアクセスしてください。

## Lambdaヘッダー検証（主要防御）

### 仕組み

```
[ユーザー] → [CloudFront] → [API Gateway] → [Lambda]
                  ↓
            x-origin-verify: <秘密値>
                  ↓
            CloudFrontが付与（クライアント値は上書き）
```

### 検証ロジック

```python
def verify_origin(event: dict) -> bool:
    if not ORIGIN_VERIFY_VALUE:
        return True  # 環境変数未設定時はスキップ
    headers = event.get('headers', {})
    header_value = headers.get(ORIGIN_VERIFY_HEADER.lower(), '')
    return header_value == ORIGIN_VERIFY_VALUE
```

### 環境変数

| 変数 | 説明 | 現在の値 |
|------|------|----------|
| ORIGIN_VERIFY_HEADER | ヘッダー名 | `x-origin-verify` |
| ORIGIN_VERIFY_VALUE | 期待値（秘密） | 設定済み |

### CloudFront設定

CloudFrontのオリジン設定で、カスタムヘッダーを追加:

```yaml
Origins:
  - Id: ApiOrigin
    CustomOriginConfig: ...
    OriginCustomHeaders:
      - HeaderName: x-origin-verify
        HeaderValue: <秘密値>
```

> **重要**: この値はCloudFrontがオリジン転送時に付与し、クライアントからの同名ヘッダーを上書きする。

## API Gateway Resource Policy（補足）

現在、以下のResource Policyが設定されているが、**CloudFrontはカスタムオリジンへのリクエストに `AWS:SourceArn` を付与しない**ため、この条件は実質的に機能しない。

```json
{
  "Condition": {
    "StringEquals": {
      "AWS:SourceArn": "arn:aws:cloudfront::...:distribution/..."
    }
  }
}
```

> **技術的背景**: CloudFront → S3 (OAC) ではSigV4署名が付与されるが、CloudFront → カスタムオリジン（API Gateway）では通常のHTTPリクエストとして転送されるため、AWSの条件キーは含まれない。

**結論**: CloudFront経由の保証は Lambda のヘッダー検証に依存する。

## 運用注意

- **秘密値の管理**: `x-origin-verify` の値は秘密として管理
- **ローテーション**: 値を変更する場合、CloudFrontとLambda環境変数の両方を更新
- **監視**: Lambda の403エラーを監視し、不正アクセス試行を検知

## 監査ログ

| コンポーネント | ログ出力先 | 備考 |
|---------------|-----------|------|
| Lambda | CloudWatch Logs | 403エラー含む全リクエスト |
| API Gateway | CloudWatch Logs | 必要に応じて有効化 |
| CloudFront | S3 (標準ログ) | 必要に応じて有効化 |
