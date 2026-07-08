# API設計書

## 1. 概要

### 1.1 目的
[このドキュメントの目的を記述]

### 1.2 対象スコープ
[対象となるAPI一覧]

### 1.3 バージョン
| バージョン | 日付 | 変更内容 | 作成者 |
|---|---|---|---|
| 1.0 | YYYY-MM-DD | 初版作成 | [作成者名] |

---

## 2. API基本情報

### 2.1 基本設定

| 項目 | 値 |
|---|---|
| **ベースURL** | https://api.example.com/v1 |
| **プロトコル** | HTTPS/REST |
| **レスポンス形式** | JSON |
| **文字コード** | UTF-8 |
| **タイムゾーン** | UTC |

### 2.2 API呼び出しフロー

```
クライアント
    ↓
リクエスト (HTTP + JSON)
    ↓
API Gateway (認証・認可)
    ↓
アプリケーション層
    ↓
ビジネスロジック層
    ↓
データアクセス層
    ↓
データベース
    ↓
レスポンス (JSON)
    ↑
クライアント
```

---

## 3. 認証・認可

### 3.1 認証方式
- **方式**: JWT (JSON Web Token)
- **スキーム**: Bearer Token
- **保存場所**: HTTPヘッダー Authorization

### 3.2 認証フロー

```
1. ログイン
   POST /auth/login
   Request: { email, password }
   Response: { access_token, refresh_token }

2. API呼び出し
   GET /users/me
   Header: Authorization: Bearer {access_token}

3. トークンリフレッシュ
   POST /auth/refresh
   Request: { refresh_token }
   Response: { access_token }
```

### 3.3 認可（権限管理）

| ユーザーロール | 権限 |
|---|---|
| admin | すべての操作 |
| user | 自身のデータのみ操作可 |
| guest | 読み取りのみ |

### 3.4 セキュリティヘッダー

```http
X-API-Key: [APIキー]
X-Request-ID: [リクエスト識別子]
X-Timestamp: [タイムスタンプ]
```

---

## 4. レスポンス形式

### 4.1 標準レスポンス形式

```json
{
  "status": "success",
  "code": 200,
  "message": "リクエストが正常に完了しました",
  "data": {
    "id": 1,
    "name": "太郎"
  },
  "timestamp": "2024-07-08T10:30:00Z",
  "request_id": "abc-123-xyz"
}
```

### 4.2 エラーレスポンス形式

```json
{
  "status": "error",
  "code": 400,
  "message": "バリデーションエラーが発生しました",
  "errors": [
    {
      "field": "email",
      "message": "有効なメールアドレスではありません"
    }
  ],
  "timestamp": "2024-07-08T10:30:00Z",
  "request_id": "abc-123-xyz"
}
```

### 4.3 ページング形式

```json
{
  "status": "success",
  "data": {
    "items": [...],
    "pagination": {
      "current_page": 1,
      "total_pages": 10,
      "page_size": 20,
      "total_items": 200
    }
  }
}
```

---

## 5. HTTPステータスコード

| コード | 説明 | 使用例 |
|---|---|---|
| 200 | OK | リクエスト成功 |
| 201 | Created | リソース作成成功 |
| 204 | No Content | 削除成功 |
| 400 | Bad Request | バリデーション失敗 |
| 401 | Unauthorized | 認証失敗 |
| 403 | Forbidden | 権限不足 |
| 404 | Not Found | リソース未検出 |
| 409 | Conflict | リソース競合 |
| 429 | Too Many Requests | レート制限超過 |
| 500 | Internal Server Error | サーバーエラー |
| 503 | Service Unavailable | サービス利用不可 |

---

## 6. エラーハンドリング

### 6.1 エラーコード一覧

| エラーコード | HTTPステータス | 説明 | 対応方法 |
|---|---|---|---|
| AUTH_001 | 401 | 認証トークン無効 | トークンをリフレッシュ |
| AUTH_002 | 401 | トークン期限切れ | 再ログイン |
| VALID_001 | 400 | 必須フィールド不足 | フィールド確認後再送信 |
| VALID_002 | 400 | フィールド形式不正 | フィールド形式確認 |
| NOT_FOUND_001 | 404 | ユーザーが見つかりません | ユーザーIDを確認 |
| CONFLICT_001 | 409 | メールアドレス重複 | 別のメールアドレスで登録 |
| RATE_LIMIT_001 | 429 | リクエスト制限超過 | 時間をおいて再試行 |

---

## 7. API仕様

### 7.1 認証API

#### 7.1.1 ログイン

**エンドポイント:** `POST /auth/login`

**説明:** ユーザーをログインさせ、アクセストークンを発行

**リクエスト:**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**レスポンス (200):**
```json
{
  "status": "success",
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIs...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
    "expires_in": 3600
  }
}
```

**エラーレスポンス (401):**
```json
{
  "status": "error",
  "code": 401,
  "message": "メールアドレスまたはパスワードが間違っています"
}
```

---

### 7.2 ユーザーAPI

#### 7.2.1 ユーザー一覧取得

**エンドポイント:** `GET /users`

**説明:** ユーザー一覧を取得（管理者のみ）

**クエリパラメータ:**
| パラメータ | 型 | 必須 | 説明 |
|---|---|---|---|
| page | integer | 否 | ページ番号（デフォルト: 1） |
| page_size | integer | 否 | ページサイズ（デフォルト: 20） |
| status | string | 否 | フィルター: active/inactive |
| sort | string | 否 | ソート: id/-id/name/-name |

**レスポンス (200):**
```json
{
  "status": "success",
  "data": {
    "items": [
      {
        "id": 1,
        "username": "user1",
        "email": "user1@example.com",
        "status": "active",
        "created_at": "2024-01-01T10:00:00Z"
      }
    ],
    "pagination": {
      "current_page": 1,
      "total_pages": 5,
      "page_size": 20,
      "total_items": 100
    }
  }
}
```

---

#### 7.2.2 ユーザー詳細取得

**エンドポイント:** `GET /users/{id}`

**説明:** 指定したIDのユーザー情報を取得

**パスパラメータ:**
| パラメータ | 型 | 説明 |
|---|---|---|
| id | integer | ユーザーID |

**レスポンス (200):**
```json
{
  "status": "success",
  "data": {
    "id": 1,
    "username": "user1",
    "email": "user1@example.com",
    "first_name": "太郎",
    "last_name": "山田",
    "status": "active",
    "created_at": "2024-01-01T10:00:00Z",
    "updated_at": "2024-07-08T10:00:00Z"
  }
}
```

---

#### 7.2.3 ユーザー作成

**エンドポイント:** `POST /users`

**説明:** 新しいユーザーを作成

**リクエスト:**
```json
{
  "username": "user1",
  "email": "user1@example.com",
  "password": "password123",
  "first_name": "太郎",
  "last_name": "山田"
}
```

**バリデーション:**
- username: 3文字以上50文字以下、英数字とアンダースコアのみ
- email: 有効なメールアドレス形式、ユニーク
- password: 8文字以上、大文字・小文字・数字を含む

**レスポンス (201):**
```json
{
  "status": "success",
  "code": 201,
  "data": {
    "id": 1,
    "username": "user1",
    "email": "user1@example.com",
    "status": "active",
    "created_at": "2024-07-08T10:30:00Z"
  }
}
```

---

#### 7.2.4 ユーザー更新

**エンドポイント:** `PUT /users/{id}`

**説明:** ユーザー情報を更新（自身のデータまたは管理者のみ）

**リクエスト:**
```json
{
  "first_name": "次郎",
  "last_name": "山田"
}
```

**レスポンス (200):**
```json
{
  "status": "success",
  "data": {
    "id": 1,
    "username": "user1",
    "first_name": "次郎",
    "last_name": "山田",
    "updated_at": "2024-07-08T10:35:00Z"
  }
}
```

---

#### 7.2.5 ユーザー削除

**エンドポイント:** `DELETE /users/{id}`

**説明:** ユーザーを削除（論理削除）

**レスポンス (204):** No Content

---

### 7.3 商品API

#### 7.3.1 商品一覧取得

**エンドポイント:** `GET /products`

**クエリパラメータ:**
| パラメータ | 型 | 説明 |
|---|---|---|
| page | integer | ページ番号 |
| category_id | integer | カテゴリーフィルター |
| min_price | number | 最小価格 |
| max_price | number | 最大価格 |

**レスポンス (200):**
```json
{
  "status": "success",
  "data": {
    "items": [
      {
        "id": 1,
        "code": "PROD001",
        "name": "商品A",
        "price": 9999.99,
        "quantity": 100,
        "category_id": 1,
        "status": "active"
      }
    ]
  }
}
```

---

## 8. レート制限

### 8.1 レート制限ポリシー

| ユーザータイプ | リクエスト数 | 期間 | 対応 |
|---|---|---|---|
| 一般ユーザー | 100 | 1時間 | 429エラー返却 |
| 管理者 | 1000 | 1時間 | 429エラー返却 |
| 外部API | 10000 | 1日 | 429エラー返却 |

### 8.2 レート制限ヘッダー

```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1720425600
```

---

## 9. キャッシング戦略

### 9.1 キャッシュ対象

| エンドポイント | キャッシュ期間 | 条件 |
|---|---|---|
| GET /products | 5分 | ステータス200 |
| GET /categories | 1日 | ステータス200 |
| GET /users/{id} | 1分 | 認証ユーザーのみ |

### 9.2 キャッシュ制御ヘッダー

```http
Cache-Control: public, max-age=300
ETag: "abc123def456"
Last-Modified: Mon, 08 Jul 2024 10:00:00 GMT
```

---

## 10. バージョニング

### 10.1 APIバージョン管理

- **現在バージョン**: v1
- **次期バージョン**: v2 (計画中)
- **廃止予定**: v0 (2025年3月30日廃止)

### 10.2 バージョン間の互換性

```http
GET /v1/users       // 現在のバージョン
GET /v2/users       // 新しいバージョン
```

---

## 11. ドキュメント

### 11.1 関連リンク
- [OpenAPI/Swagger]: [リンク]
- [Postmanコレクション]: [リンク]
- [レスポンス例]: [リンク]

### 11.2 テスト環境

| 環境 | ベースURL | 用途 |
|---|---|---|
| 開発 | https://dev-api.example.com/v1 | 開発・テスト |
| ステージング | https://staging-api.example.com/v1 | UAT |
| 本番 | https://api.example.com/v1 | 本番運用 |

---

## 参考資料

### 関連ドキュメント
- [データベース設計書]: [リンク]
- [セキュリティ設計書]: [リンク]
