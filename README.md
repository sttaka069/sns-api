# SNS API

FastAPI・SQLite・JWT認証で作ったSNS風のREST APIです。ユーザー登録、ログイン、投稿の作成・取得・削除ができます。Dockerでも起動できます。

リポジトリ: https://github.com/sttaka069/sns-api

## 使用技術

| 分類 | 技術 |
|------|------|
| 言語 | Python 3.11（Docker）|
| フレームワーク | FastAPI / Uvicorn |
| DB | SQLite / SQLAlchemy |
| バリデーション | Pydantic（`EmailStr`）|
| 認証 | JWT（python-jose, HS256）/ bcrypt（passlib）|
| コンテナ | Docker / docker-compose |

## ディレクトリ構成

```
api_project/
├── app/
│   ├── main.py       # エンドポイント
│   ├── models.py     # テーブル定義（User, Post）
│   ├── schemas.py    # リクエスト・レスポンスの型
│   ├── database.py   # DB接続
│   └── auth.py       # パスワードのハッシュ化・JWTの発行と検証
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
```

## 起動方法

### ローカル（Windows / PowerShell）

```powershell
git clone https://github.com/sttaka069/sns-api.git
cd sns-api
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### Docker

```powershell
docker-compose up --build
```

起動後、http://localhost:8000/docs を開くと Swagger UI から全エンドポイントを試せます。停止は `Ctrl+C` です。

## エンドポイント

| メソッド | パス | 認証 | 内容 |
|----------|------|------|------|
| POST | `/users/` | 不要 | ユーザー登録 |
| GET | `/users/` | 不要 | ユーザー一覧（`skip`, `limit`）|
| GET | `/users/{user_id}` | 不要 | ユーザー取得 |
| PUT | `/users/{user_id}` | 不要 | ユーザー更新 |
| DELETE | `/users/{user_id}` | 不要 | ユーザー削除 |
| POST | `/login` | 不要 | ログイン、JWTを発行 |
| POST | `/posts/` | 必要 | 投稿作成 |
| GET | `/posts/` | 不要 | 投稿一覧（`skip`, `limit`）|
| DELETE | `/posts/{post_id}` | 必要 | 投稿削除（自分の投稿のみ）|

認証が必要なエンドポイントは、`/login` で取得したトークンを `Authorization: Bearer <token>` ヘッダーに付けて呼び出します（Swagger UIでは「Authorize」ボタンから設定できます）。

## テーブル設計

```
users                      posts
├── id (PK)                ├── id (PK)
├── name                   ├── content
├── email (unique)         └── user_id (FK → users.id)
├── hashed_password
└── is_active
```

1人のユーザーが複数の投稿を持つ1対多の関係です。

## セキュリティ面の工夫

- **パスワードのハッシュ化**: bcryptでハッシュ化して保存しているので、平文のパスワードはDBに残りません。
- **レスポンスからの除外**: `UserResponse` に `hashed_password` を含めていないため、APIのレスポンスでパスワード情報が返ることはありません。
- **JWT認証**: トークンの有効期限は30分です。改ざんされたトークンや期限切れのトークンは401で弾かれます。
- **認証と認可の分離**: 投稿の削除ではログインしているかどうかに加えて投稿者本人かどうかも確認し、他人の投稿の場合は403を返します。
- **入力検証**: メールアドレスの形式は `EmailStr` でチェックし、同じメールアドレスでの重複登録は400を返します。

## 既知の課題

- `SECRET_KEY` を `auth.py` に直書きしている → `.env` などの環境変数で管理する必要がある
- パスワードの強度チェック（最低文字数など）がない
- レートリミットがない
- HTTPS化していない（本番環境で使うなら必須）
- ユーザーの更新・削除に認証と本人確認がない
- テストコードがない
