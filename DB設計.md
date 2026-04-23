```mermaid
erDiagram

users ||--o{ items : owns
users ||--o{ conversations : has
users ||--o{ feedbacks : gives
users ||--o{ outfits : receives

items ||--o{ feedbacks : referenced_in
items ||--o{ outfit_items : used_in

outfits ||--o{ outfit_items : contains

conversations ||--o{ embeddings : vectorized

%% テーブル

users {
  uuid id PK
  varchar email
  varchar temperature_sensitivity
  timestamp created_at
}

items {
  uuid id PK
  uuid user_id FK
  varchar name
  varchar category
  varchar color
  varchar season
  timestamp created_at
}

outfits {
  uuid id PK
  uuid user_id FK
  varchar title
  text reason
  timestamp created_at
}

outfit_items {
  uuid id PK
  uuid outfit_id FK
  uuid item_id FK
}

conversations {
  uuid id PK
  uuid user_id FK
  text message
  varchar role
  timestamp created_at
}

embeddings {
  uuid id PK
  uuid conversation_id FK
  vector embedding
}

feedbacks {
  uuid id PK
  uuid user_id FK
  uuid item_id FK
  varchar feeling
  timestamp created_at
}
```

# ■ 設計のポイント（重要）

## ① outfits を独立させた理由

👉 ここ、かなり大事です

- AIの提案結果を「履歴として保存」できる
- 後から「このコーデ良かった」を分析できる
- UX改善（お気に入り機能など）に繋がる

---

## ② outfit_items（中間テーブル）

👉 多対多の解決

- 1コーデに複数アイテム
- 1アイテムは複数コーデに使われる

→ 中間テーブル必須

---

## ③ conversations + embeddings 分離

👉 RAG設計の基本

- conversations = 生テキスト
- embeddings = ベクトル

理由：

- 再embeddingやモデル変更に強い
- DB負荷分散

---

## ④ feedback を item単位にした理由

👉 精度向上のキモ

例：

- 「このコーデ暑い」だと曖昧
- 「このジャケット暑い」なら次に活かせる

---

# ■ テーブル定義（SQLレベル）

## users

```sql
CREATETABLE users (
  id UUIDPRIMARYKEY,
  email TEXTUNIQUENOTNULL,
  temperature_sensitivity TEXT,
  created_atTIMESTAMPDEFAULT now()
);
```

---

## items

```sql
CREATETABLE items (
  id UUIDPRIMARYKEY,
  user_id UUIDREFERENCES users(id),
  name TEXT,
  category TEXT,
  color TEXT,
  season TEXT,
  created_atTIMESTAMPDEFAULT now()
);
```

---

## outfits

```sql
CREATETABLE outfits (
  id UUIDPRIMARYKEY,
  user_id UUIDREFERENCES users(id),
  title TEXT,
  reason TEXT,
  created_atTIMESTAMPDEFAULT now()
);
```

---

## outfit_items

```sql
CREATETABLE outfit_items (
  id UUIDPRIMARYKEY,
  outfit_id UUIDREFERENCES outfits(id),
  item_id UUIDREFERENCES items(id)
);
```

---

## conversations

```sql
CREATETABLE conversations (
  id UUIDPRIMARYKEY,
  user_id UUIDREFERENCES users(id),
  message TEXT,
role TEXT,
  created_atTIMESTAMPDEFAULT now()
);
```

---

## embeddings（pgvector想定）

```sql
CREATETABLE embeddings (
  id UUIDPRIMARYKEY,
  conversation_id UUIDREFERENCES conversations(id),
  embedding VECTOR(1536)
);
```

---

## feedbacks

```sql
CREATETABLE feedbacks (
  id UUIDPRIMARYKEY,
  user_id UUIDREFERENCES users(id),
  item_id UUIDREFERENCES items(id),
  feeling TEXT,
  created_atTIMESTAMPDEFAULT now()
);
```

---

# ■ インデックス設計（パフォーマンス）

```sql
CREATE INDEX idx_items_userON items(user_id);
CREATE INDEX idx_conversations_userON conversations(user_id);
CREATE INDEX idx_feedbacks_userON feedbacks(user_id);
```

---

## ベクトル検索用

```sql
CREATE INDEX idx_embeddings_vector
ON embeddings
USING ivfflat (embedding vector_cosine_ops);
```

---

# ■ RLS（Supabase必須）

```sql
ALTERTABLE items ENABLEROWLEVEL SECURITY;

CREATE POLICY"Users can access own items"
ON items
FORALL
USING (auth.uid()= user_id);
```

※他テーブルも同様に設定

---

# ■ 正直レビュー（重要）

この設計、かなり良いですが1点だけ注意👇

👉 **「天気データをDBに持ってない」**

現状：

- APIで毎回取得

問題：

- 「過去の服装 × 天気」の分析ができない

---

## 改善案（おすすめ）

### weather_logs テーブル追加

```sql
CREATETABLE weather_logs (
  id UUIDPRIMARYKEY,
  user_id UUID,
dateDATE,
  temperatureFLOAT,
  humidityFLOAT,
  weather TEXT
);
```

👉 これでできること

- 「20度の日に寒いと言ってる」分析
- AI精度が一段上がる