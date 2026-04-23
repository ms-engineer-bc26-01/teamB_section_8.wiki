# ■ 1. 認証API

## ■ POST /auth/signup

| 項目 | 内容 |
| --- | --- |
| エンドポイント | `/auth/signup` |
| メソッド | POST |
| 認証 | 不要 |
| 概要 | ユーザー登録 |
| リクエスト | email, password |
| レスポンス | user_id, access_token |

### Request

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| email | string | ○ | メールアドレス |
| password | string | ○ | パスワード |

### Response

| フィールド | 型 | 説明 |
| --- | --- | --- |
| user_id | string | ユーザーID |
| access_token | string | JWTトークン |

---

## ■ POST /auth/login

| 項目 | 内容 |
| --- | --- |
| エンドポイント | `/auth/login` |
| メソッド | POST |
| 認証 | 不要 |
| 概要 | ログイン |

---

# ■ 2. ユーザーAPI

## ■ GET /users/me

| 項目 | 内容 |
| --- | --- |
| エンドポイント | `/users/me` |
| メソッド | GET |
| 認証 | 必須 |
| 概要 | 自分のプロフィール取得 |

### Response

| フィールド | 型 | 説明 |
| --- | --- | --- |
| id | string | ユーザーID |
| email | string | メール |
| temperature_sensitivity | string | 暑がり/寒がり |

---

## ■ PUT /users/me

| 項目 | 内容 |
| --- | --- |
| エンドポイント | `/users/me` |
| メソッド | PUT |
| 認証 | 必須 |
| 概要 | プロフィール更新 |

---

# ■ 3. クローゼット（items）

## ■ GET /items

| 項目 | 内容 |
| --- | --- |
| エンドポイント | `/items` |
| メソッド | GET |
| 認証 | 必須 |
| 概要 | アイテム一覧取得 |

### Response

| フィールド | 型 | 説明 |
| --- | --- | --- |
| id | string | アイテムID |
| name | string | 名前 |
| category | string | カテゴリ |
| color | string | 色 |
| season | string | 季節 |

---

## ■ POST /items

| 項目 | 内容 |
| --- | --- |
| エンドポイント | `/items` |
| メソッド | POST |
| 認証 | 必須 |
| 概要 | アイテム登録 |

### Request

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| name | string | ○ | アイテム名 |
| category | string | ○ | tops等 |
| color | string | ○ | 色 |
| season | string | ○ | 季節 |

---

## ■ PUT /items/{item_id}

| 項目 | 内容 |
| --- | --- |
| エンドポイント | `/items/{item_id}` |
| メソッド | PUT |
| 認証 | 必須 |
| 概要 | 更新 |

---

## ■ DELETE /items/{item_id}

| 項目 | 内容 |
| --- | --- |
| エンドポイント | `/items/{item_id}` |
| メソッド | DELETE |
| 認証 | 必須 |
| 概要 | 削除 |

---

# ■ 4. 天気API

## ■ GET /weather

| 項目 | 内容 |
| --- | --- |
| エンドポイント | `/weather` |
| メソッド | GET |
| 認証 | 任意 |
| 概要 | 天気取得 |

### Query

| パラメータ | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| lat | float | ○ | 緯度 |
| lon | float | ○ | 経度 |

### Response

| フィールド | 型 | 説明 |
| --- | --- | --- |
| temperature | number | 気温 |
| humidity | number | 湿度 |
| weather | string | 天気 |

---

# ■ 5. AIチャット

## ■ POST /chat

| 項目 | 内容 |
| --- | --- |
| エンドポイント | `/chat` |
| メソッド | POST |
| 認証 | 必須 |
| 概要 | コーデ提案（コア機能） |

---

### Request

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| message | string | ○ | ユーザー入力 |
| lat | number | ○ | 緯度 |
| lon | number | ○ | 経度 |

---

### Response

| フィールド | 型 | 説明 |
| --- | --- | --- |
| outfits | array | コーデ一覧 |
| message | string | 補足メッセージ |

---

### outfits内構造

| フィールド | 型 | 説明 |
| --- | --- | --- |
| items | array | アイテム一覧 |
| reason | string | 提案理由 |

---

# ■ 6. フィードバック

## ■ POST /feedback

| 項目 | 内容 |
| --- | --- |
| エンドポイント | `/feedback` |
| メソッド | POST |
| 認証 | 必須 |
| 概要 | 体感フィードバック登録 |

### Request

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| item_id | string | ○ | アイテムID |
| feeling | string | ○ | hot / cold |

---

# ■ 7. コーデ履歴

## ■ GET /outfits

| 項目 | 内容 |
| --- | --- |
| エンドポイント | `/outfits` |
| メソッド | GET |
| 認証 | 必須 |
| 概要 | コーデ履歴一覧 |

---

## ■ GET /outfits/{id}

| 項目 | 内容 |
| --- | --- |
| エンドポイント | `/outfits/{id}` |
| メソッド | GET |
| 認証 | 必須 |
| 概要 | 詳細取得 |

---

# ■ 8. クローゼット診断

## ■ GET /closet/unused

| 項目 | 内容 |
| --- | --- |
| エンドポイント | `/closet/unused` |
| メソッド | GET |
| 認証 | 必須 |
| 概要 | 未使用アイテム取得 |

---

# ■ 9. チャット履歴取得API

## ■ GET /chat/history

| 項目 | 内容 |
| --- | --- |
| エンドポイント | `/chat/history` |
| メソッド | GET |
| 認証 | 必須 |
| 概要 | 過去の会話を表示 |