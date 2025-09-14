```mermaid
---
title: User Table
---
erDiagram
    users {
        uuid id PK
    }
    
    user_email_authorization_token {
        uuid user_id FK
        string token
        date expired_at
    }

    user_email {
        uuid user_id FK
        string email
        bool verified
    }

    user_profile {
        uuid user_id FK
        string name
        date birthday
    }

    user_session_token {
       uuid id PK
    }

    user_carts {
       uuid user_id FK
       uuid product_id FK
    }

    users ||--|| user_email_authorization_token : ""
    users ||--|| user_email : ""
    users ||--|| user_profile : ""
    users ||--|| user_session_token : ""
    users ||--o{ user_carts : ""
```

## ゲストログイン

メールアドレス不要で、サービスを利用可能。
カートや、お気に入りも利用可能

### フロー

```mermaid
sequenceDiagram
autonumber
actor ユーザー
participant フロントエンド
participant バックエンド
participant DB

ユーザー->>フロントエンド: ゲストユーザー作成
フロントエンド->>バックエンド: ゲストユーザー作成
バックエンド->>DB: usersテーブルにユーザー作成
DB->>バックエンド: ID付きのユーザーデータ
バックエンド->>DB: 秘密鍵でJWTトークン発行 & user_tokenテーブルにIDのみ保存
バックエンド->>フロントエンド: JWTトークン
フロントエンド->>ユーザー: サービス利用開始
```

## ゲストログイン -> 会員登録

Emailとパスワード(Passkey)登録で、別端末で同じデータにアクセスできるようにします。
またアプリを消しても、再ログインできるようにします。

### フロー

```mermaid
sequenceDiagram
autonumber
actor ユーザー
participant フロントエンド
participant バックエンド
participant DB

ユーザー->>フロントエンド: Emailを入力
フロントエンド->>バックエンド: UserIDとEmailを送信
バックエンド->>DB: 認証コードを発行して、DBに登録
バックエンド->>フロントエンド: Emailに認証コードを送信
ユーザー->>フロントエンド:認証番号確認画面に認証コードを入力
フロントエンド->> バックエンド: UserIDとEmailを送信して、Email登録
バックエンド->>DB: Email登録
バックエンド->>フロントエンド: チェレンジを発行
バックエンド->>フロントエンド: チェレンジ、UserID, Emailを元にPassKeyを登録
フロントエンド->>バックエンド: PassKeyのデータを送信
バックエンド->>フロントエンド: Passkeyのデータを検証して、検証結果を送信
```


## 新規登録

### 要件

- パスワードは登録不可で、パスキーを標準として使う
- メールアドレス認証は必須

### フロー

```mermaid
sequenceDiagram
autonumber
actor ユーザー
participant フロントエンド
participant バックエンド
participant DB
participant Passage

ユーザー->>フロントエンド: メールアドレスを入力
フロントエンド->>ユーザー: 6桁認証コード入力画面を表示
フロントエンド->>バックエンド: メールアドレスを送信
バックエンド->>DB: usersテーブルにユーザー作成
DB->>バックエンド: ID付きのユーザーデータ
バックエンド->>DB: IDを元にuser_emailテーブルにデータ作成
バックエンド->>ユーザー: 6桁コード付きとリンク付き認証メール送信
ユーザー->>フロントエンド: メールから6桁コードを入力
フロントエンド->>バックエンド: 6桁コードを送信
バックエンド->>DB: user_email.verifiedをtrueに更新
バックエンド->>DB: Passkey用のchallengeを生成&保存
バックエンド->>フロントエンド: メールアドレス認証成功
フロントエンド->>ユーザー:認証成功を表示
ユーザー->>フロントエンド:Passkey登録開始
フロントエンド->>バックエンド:Passkey用データ登録
バックエンド->>DB:Passkey用データ登録
```

## ログイン

