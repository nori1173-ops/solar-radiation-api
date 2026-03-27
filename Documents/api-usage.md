# API使用例

## 本番環境（2026年2月3日時点）

| 項目 | 値 |
|------|-----|
| **公開URL** | `https://solar-radiation.example.com/api/solar-radiation` |
| カスタムドメイン | `solar-radiation.example.com` |
| CloudFront Distribution ID | `EXXXXXXXXXXXXX` |

> **重要**: API Gateway への直接アクセスは遮断されています。必ず上記のCloudFront URLを使用してください。

## エンドポイント

```
GET /api/solar-radiation
```

## パラメータ

| パラメータ | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| m / mesh | string | No* | 3次メッシュ（8桁） |
| lat | number | No* | 緯度 |
| lon | number | No* | 経度 |

*mesh または lat/lon のいずれか必須

## レスポンス

```json
{
  "mesh": "50342088",
  "monthly": [5.0, 4.92, 4.87, 4.48, 4.49, 3.18, 3.72, 4.15, 3.94, 4.26, 4.38, 4.7],
  "unit": "kWh/m2/day"
}
```

## JavaScript（フロントエンド）

```javascript
const api = 'https://solar-radiation.example.com/api/solar-radiation'

// 緯度経度で取得
const res = await fetch(`${api}?lat=33.57&lon=134.106667`)
const data = await res.json()
console.log(data.monthly)
// => [5.0, 4.92, 4.87, 4.48, 4.49, 3.18, 3.72, 4.15, 3.94, 4.26, 4.38, 4.7]

// 3次メッシュで取得
const res2 = await fetch(`${api}?m=50342088`)
const data2 = await res2.json()
```

## curl

```bash
curl "https://solar-radiation.example.com/api/solar-radiation?m=50342088"
```

## PowerShell

```powershell
Invoke-RestMethod -Uri "https://solar-radiation.example.com/api/solar-radiation?lat=33.57&lon=134.106667"
```

## エラー例

```json
{ "error": "mesh must be 8 digits" }
```

```json
{ "error": "Forbidden: Direct API access not allowed" }
```
