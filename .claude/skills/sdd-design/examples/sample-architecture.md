# システムアーキテクチャ設計書

## 1. 全体構成

### 1.1 システム構成図

```mermaid
graph TB
    subgraph Client
        Browser[Webブラウザ]
        Mobile[モバイルブラウザ]
    end

    subgraph CDN
        CF[CDN / 静的アセット配信]
    end

    subgraph Frontend
        FE[フロントエンドアプリケーション<br/>SSR + SPA]
    end

    subgraph Backend
        API[APIサーバー]
        Worker[バックグラウンドワーカー]
    end

    subgraph DataStore
        DB[(RDB)]
        Cache[(キャッシュ)]
        ObjectStorage[オブジェクトストレージ]
    end

    subgraph External
        Mail[メール配信サービス]
        Payment[決済サービス<br/>Stripe]
        Search[全文検索エンジン]
    end

    Browser --> CF
    Mobile --> CF
    CF --> FE
    FE --> API
    API --> DB
    API --> Cache
    API --> ObjectStorage
    API --> Mail
    API --> Payment
    API --> Search
    Worker --> DB
    Worker --> Mail
```

### 1.2 技術選定

| 領域 | 技術 | 選定理由 | 代替候補 |
|------|------|---------|---------|
| フロントエンド | Next.js (React) | SSR対応、SEO要件、エコシステムの充実 | Nuxt.js, Remix |
| バックエンドAPI | Node.js (Express) | フロントエンドとの言語統一、非同期I/Oの効率性 | Go (Gin), Python (FastAPI) |
| RDB | PostgreSQL 16 | JSON型サポート、全文検索機能、信頼性 | MySQL 8 |
| キャッシュ | Redis | セッション管理、レート制限、高速なキャッシュ | Memcached |
| オブジェクトストレージ | AWS S3 | 商品画像の保存、高可用性、低コスト | GCS, Azure Blob |
| 全文検索 | Elasticsearch | 商品検索の高速化、多機能なクエリ | Algolia, Meilisearch |
| メール配信 | SendGrid | 信頼性、テンプレート管理、配信ログ | AWS SES, Mailgun |
| 決済 | Stripe | API品質、ドキュメント充実、PCI DSS準拠 | PayPay, GMO |

### 1.3 レイヤー構成

```
┌─────────────────────────────────────┐
│  Presentation Layer                 │
│  ├── Controllers (リクエスト/レスポンス処理) │
│  └── Middleware (認証、バリデーション、ログ)  │
├─────────────────────────────────────┤
│  Application Layer                  │
│  ├── Use Cases (ビジネスロジック)      │
│  └── DTOs (データ転送オブジェクト)     │
├─────────────────────────────────────┤
│  Domain Layer                       │
│  ├── Entities (ドメインモデル)         │
│  ├── Value Objects                  │
│  └── Domain Services                │
├─────────────────────────────────────┤
│  Infrastructure Layer               │
│  ├── Repositories (データアクセス)     │
│  ├── External Services (外部API連携) │
│  └── Cache, Queue, Storage          │
└─────────────────────────────────────┘
```

## 2. インフラ構成

### 2.1 実行環境
- コンテナオーケストレーション: Docker + AWS ECS Fargate
- リージョン: ap-northeast-1（東京）
- オートスケーリング: CPU使用率70%を閾値

### 2.2 データストア
- RDB: Amazon RDS for PostgreSQL（Multi-AZ配置）
- キャッシュ: Amazon ElastiCache for Redis
- オブジェクトストレージ: Amazon S3 + CloudFront

### 2.3 外部サービス連携
- 決済: Stripe API（Webhook受信対応）
- メール: SendGrid API
- 全文検索: Amazon OpenSearch Service

## 3. 横断的関心事

### 3.1 認証・認可アーキテクチャ
- JWT（JSON Web Token）ベースのステートレス認証
- アクセストークン（短命: 15分）+ リフレッシュトークン（長命: 7日）
- リフレッシュトークンはRedisで管理し、無効化可能にする
- 認可はロールベース（buyer, seller, admin）

### 3.2 エラーハンドリング戦略
- グローバルエラーハンドラーで全例外をキャッチ
- エラーレスポンスは統一フォーマット（api-overview.md参照）
- 4xx: クライアントエラー（ログレベル: WARN）
- 5xx: サーバーエラー（ログレベル: ERROR + アラート通知）

### 3.3 ログ・モニタリング戦略
- 構造化ログ（JSON形式）
- ログレベル: DEBUG, INFO, WARN, ERROR
- リクエストごとにトレースID（X-Request-Id）を付与
- 監視: CloudWatch Metrics + CloudWatch Alarms

### 3.4 キャッシュ戦略
- 商品一覧: Redis TTL 5分
- 商品詳細: Redis TTL 10分（更新時にキャッシュ破棄）
- ユーザーセッション: Redis TTL トークン有効期限に合わせる
- キャッシュキー命名: `{entity}:{id}:{field}`

## 4. 開発環境

### 4.1 ローカル開発環境構成
- Docker Composeで全サービスをローカル起動
- ホットリロード対応
- テスト用DBはDockerコンテナで用意

### 4.2 CI/CDパイプライン
- CI: GitHub Actions（lint → test → build）
- CD: GitHub Actions → ECR push → ECS deploy
- ブランチ戦略: main（本番） / develop（開発） / feature/*（機能開発）

## 5. ADR（アーキテクチャ意思決定記録）

### ADR-001: バックエンド言語をNode.jsに統一
- **ステータス**: 承認
- **コンテキスト**: フロントエンドにNext.js（React）を採用するため、バックエンドの言語選定が必要。チームのスキルセットはTypeScript/JavaScript中心
- **決定**: Node.js（Express）を採用し、フロントエンドとバックエンドの言語を統一する
- **代替案**: Go（Gin）は高パフォーマンスだがチームの学習コストが高い。Python（FastAPI）はデータ処理に強いが型安全性でTypeScriptに劣る
- **影響**: フルスタックTypeScriptにより型定義の共有が可能。ただしCPU集約的な処理のパフォーマンスはGoに劣る

### ADR-002: 認証方式にJWTを採用
- **ステータス**: 承認
- **コンテキスト**: マルチデバイス対応が必要。将来的にモバイルアプリ対応も見据える
- **決定**: JWT（アクセストークン+リフレッシュトークン）によるステートレス認証を採用
- **代替案**: セッションベース認証はサーバー側の状態管理が必要でスケーラビリティに懸念。OAuth2.0のみでは自社認証が不十分
- **影響**: Redisでリフレッシュトークンを管理する必要がある。トークン無効化のためのインフラコスト増

