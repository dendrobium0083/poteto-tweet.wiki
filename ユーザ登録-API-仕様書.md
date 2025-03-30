# ユーザ登録 API 仕様書

## 概要
新しいユーザを登録する API。ユーザ名、メールアドレス、パスワードを受け取り、ユーザ情報をデータベースに登録します。

---

## エンドポイント

`POST /api/user/register`

---

## リクエスト

### Content-Type
`application/json`

### リクエストボディ

```json
{
  "userName": "string",
  "email": "string",
  "password": "string"
}
```

| パラメータ | 型     | 必須 | 説明                   |
|------------|--------|------|------------------------|
| userName   | string | ○    | ユーザ名（20文字以内） |
| email      | string | ○    | メールアドレス         |
| password   | string | ○    | パスワード（8文字以上）|

---

## レスポンス

### 成功時（201 Created）

```json
{
  "userId": 123,
  "userName": "string",
  "email": "string",
  "createdAt": "2025-03-30T12:34:56Z"
}
```

| フィールド   | 型      | 説明                         |
|--------------|---------|------------------------------|
| userId       | int     | 登録されたユーザのID         |
| userName     | string  | 登録されたユーザ名           |
| email        | string  | 登録されたメールアドレス     |
| createdAt    | string  | 登録日時（ISO 8601形式）     |

---

### エラー時

#### 400 Bad Request（バリデーションエラー）

```json
{
  "errors": [
    "メールアドレスの形式が不正です。",
    "パスワードは8文字以上である必要があります。"
  ]
}
```

#### 409 Conflict（既に登録済み）

```json
{
  "message": "このメールアドレスは既に登録されています。"
}
```

---

## 備考

- パスワードはハッシュ化して保存されます。
- 同じメールアドレスでの重複登録はできません。
