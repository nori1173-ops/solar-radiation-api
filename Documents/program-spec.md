# プログラム仕様書

## システムアーキテクチャ

### 全体構成図

![全体構成図](images/architecture.svg)

### シーケンス図

![シーケンス図](images/sequence-diagram.svg)

## API仕様

### エンドポイント

```
GET /api/solar-radiation
```

### リクエストパラメータ

| パラメータ | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| m または mesh | string | No* | 3次メッシュコード（8桁） |
| lat | number | No* | 緯度（度） |
| lon | number | No* | 経度（度） |

*mesh または lat/lon のいずれかが必須

### レスポンス

#### 成功時（200 OK）

```json
{
  "mesh": "50342088",
  "monthly": [2.45, 2.89, 3.56, 4.12, 4.67, 4.23, 4.89, 4.56, 3.78, 3.12, 2.67, 2.34],
  "unit": "kWh/m2/day"
}
```

#### エラー時

| ステータス | 説明 |
|-----------|------|
| 400 | パラメータ不正 |
| 403 | 直接アクセス禁止 |
| 500 | 内部エラー |

```json
{
  "error": "mesh must be 8 digits"
}
```

## Lambda関数仕様

### ファイル構成

```
lambda/
├── handler.py      # メインハンドラー
└── requirements.txt # 依存関係（標準ライブラリのみ）
```

### 主要関数

#### `lambda_handler(event, context)`

Lambda エントリーポイント。

**処理フロー**:
1. OPTIONSリクエストの処理（CORS）
2. `x-origin-verify` ヘッダーの検証
3. クエリパラメータの解析
4. 外部日射量APIからHTMLを取得
5. HTMLを解析して日射量データを抽出
6. JSON形式で応答

#### `verify_origin(event)`

CloudFront経由のリクエストかを検証。

**戻り値**: `bool` - 検証成功時 `True`

#### `normalize_mesh(mesh_raw)`

メッシュコードを正規化（数字のみ8桁）。

**引数**: `mesh_raw` - 生のメッシュコード文字列  
**戻り値**: `str` - 正規化されたメッシュコード

#### `mesh_from_latlon(lat, lon)`

緯度経度から3次メッシュコードを計算。

**引数**: `lat`, `lon` - 緯度・経度（度）  
**戻り値**: `str` - 8桁のメッシュコード

#### `fetch_solar_api_html(mesh)`

外部日射量APIからHTMLを取得。

**引数**: `mesh` - 3次メッシュコード  
**戻り値**: `str` - デコードされたHTML

#### `extract_monthly_data(html)`

HTMLから方位角0°・傾斜角50°の月別日射量を抽出。

**引数**: `html` - 外部日射量APIのレスポンスHTML  
**戻り値**: `list[float]` - 12要素の月別日射量配列

## フロントエンド仕様

### ファイル構成

```
frontend/
├── index.html
├── package.json
├── vite.config.ts
└── src/
    ├── main.ts        # エントリーポイント
    ├── App.vue        # メインコンポーネント
    ├── style.css      # グローバルスタイル
    └── vite-env.d.ts  # 型定義
```

### 技術スタック

| 技術 | バージョン | 用途 |
|------|-----------|------|
| Vue | 3.x | UIフレームワーク |
| Vuetify | 3.x | UIコンポーネント |
| Vite | 5.x | ビルドツール |
| Leaflet | 1.9.x | 地図表示 |

### コンポーネント構成

![コンポーネント構成図](images/component-diagram.svg)

### 状態管理

| 状態 | 型 | 説明 |
|------|-----|------|
| inputMode | `'latlon' \| 'mesh'` | 入力モード |
| lat | `number` | 緯度 |
| lon | `number` | 経度 |
| mesh | `string` | 3次メッシュコード |
| loading | `boolean` | ローディング状態 |
| error | `string` | エラーメッセージ |
| monthly | `number[]` | 月別日射量 |

## インフラストラクチャ仕様

### SAMテンプレート

| リソース | タイプ | 説明 |
|----------|--------|------|
| WebsiteBucket | S3::Bucket | 静的ファイルホスティング |
| WebsiteBucketPolicy | S3::BucketPolicy | CloudFrontアクセス許可 |
| CloudFrontOAC | CloudFront::OriginAccessControl | S3アクセス制御 |
| SolarRadiationFunction | Serverless::Function | Lambda関数 |
| RestApi | Serverless::Api | API Gateway (REST) |
| CloudFrontDistribution | CloudFront::Distribution | CDN |
| ApiRewriteFunction | CloudFront::Function | パスリライト |

### セキュリティ設定

多層防御の構成:

1. **API Gateway Resource Policy**
   - CloudFront Distribution ARN以外からの `execute-api:Invoke` を拒否
   - デプロイスクリプトでAPIに適用（スタック循環依存を回避）
2. **CloudFront OAC**
   - S3オリジンへのアクセス制御に利用
3. **Lambdaヘッダー検証**
   - `x-origin-verify` ヘッダーを検証し、直接アクセスを拒否

```yaml
# API Gateway Resource Policy（Distribution ARNチェック）
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontOnly",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "execute-api:Invoke",
      "Resource": "arn:aws:execute-api:ap-northeast-1:ACCOUNT_ID:API_ID/*/*/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::ACCOUNT_ID:distribution/DISTRIBUTION_ID",
          "AWS:SourceAccount": "ACCOUNT_ID"
        }
      }
    }
  ]
}

# CloudFrontオリジンヘッダー
OriginCustomHeaders:
  - HeaderName: x-origin-verify
    HeaderValue: your-secret-value
```

Lambda側でヘッダーを検証し、不一致の場合は403を返却。
