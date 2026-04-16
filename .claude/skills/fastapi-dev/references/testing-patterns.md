# テスト計画書 → テストコード変換パターン（pytest + httpx）

テスト計画書（test-plan.md / integration-test.md）のテストケースを pytest + httpx の実装コードに変換する際のパターン集。

## 単体テスト実装パターン

### 基本構造

```python
import pytest
from httpx import AsyncClient

# F-001:T-001
@pytest.mark.asyncio
async def test_T001_ユーザー登録_正常系(async_client: AsyncClient, db_session):
    """T-001: メールアドレスとパスワードでアカウント登録ができる"""
    # 前提条件: フィクスチャで準備済み

    # テスト手順
    response = await async_client.post(
        "/api/v1/auth/register",
        json={
            "email": "test@example.com",
            "password": "SecurePass1",
            "display_name": "テストユーザー",
        },
    )

    # 期待結果
    assert response.status_code == 201
    data = response.json()
    assert data["email"] == "test@example.com"
    assert data["email_verified"] is False
```

### バリデーション境界値テスト（パターンテーブル → parametrize）

テスト計画書のパターンテーブルは `@pytest.mark.parametrize` に変換する:

```python
# F-001:T-002
@pytest.mark.asyncio
@pytest.mark.parametrize(
    "email,expected_status",
    [
        ("user@example.com", 201),           # 正常な形式
        ("user@sub.example.com", 201),       # サブドメイン付き
        ("invalid-email", 422),              # @なし
        ("@example.com", 422),               # ローカルパートなし
        ("user@", 422),                      # ドメインなし
        ("", 422),                           # 空文字
    ],
)
async def test_T002_メールバリデーション(
    async_client: AsyncClient, email: str, expected_status: int
):
    """T-002: メールアドレスの形式バリデーション"""
    response = await async_client.post(
        "/api/v1/auth/register",
        json={"email": email, "password": "SecurePass1", "display_name": "test"},
    )
    assert response.status_code == expected_status
```

### エラーハンドリングテスト

```python
# F-001:T-003
@pytest.mark.asyncio
async def test_T003_メールアドレス重複(async_client: AsyncClient, test_user):
    """T-003: 登録済みメールアドレスでの重複登録はエラー"""
    # 前提条件: test_user フィクスチャで既存ユーザーを作成済み
    response = await async_client.post(
        "/api/v1/auth/register",
        json={
            "email": test_user["email"],
            "password": "SecurePass1",
            "display_name": "重複テスト",
        },
    )
    assert response.status_code == 409
    assert response.json()["error_code"] == "EMAIL_ALREADY_EXISTS"
```

### DB状態の検証

```python
# F-001:T-001 の DB検証部分
from sqlalchemy import select
from app.models import User

async def test_T001_DB状態検証(async_client: AsyncClient, db_session):
    response = await async_client.post("/api/v1/auth/register", json={...})
    assert response.status_code == 201

    # DB状態を直接検証
    result = await db_session.execute(
        select(User).where(User.email == "test@example.com")
    )
    user = result.scalar_one()
    assert user is not None
    assert user.password_hash != "SecurePass1"  # ハッシュ化されている
```

## フィクスチャ・テストデータ

### ディレクトリ構成

```
{backend}/
├── tests/
│   ├── conftest.py                    # 全テスト共通フィクスチャ（DB接続、クライアント）
│   ├── F-001/
│   │   ├── conftest.py                # F-001固有のフィクスチャ（必要な場合のみ）
│   │   └── test_user_auth.py
│   ├── F-002/
│   │   └── test_punch.py
│   └── integration/
│       ├── conftest.py                # 結合テスト固有のフィクスチャ
│       ├── test_f001_f002.py
│       └── test_f004_f005.py
```

### 全テスト共通 conftest.py

```python
# tests/conftest.py
import pytest
from httpx import ASGITransport, AsyncClient
from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine, async_sessionmaker

from app.main import app
from app.database import get_db


@pytest.fixture(scope="session")
def anyio_backend():
    return "asyncio"


@pytest.fixture(scope="session")
async def engine():
    """テスト用DBエンジン（セッション単位で共有）"""
    engine = create_async_engine("postgresql+asyncpg://test:test@localhost:5433/testdb")
    yield engine
    await engine.dispose()


@pytest.fixture
async def db_session(engine) -> AsyncSession:
    """テストごとにトランザクションを開始し、終了後にロールバックする"""
    async with engine.connect() as conn:
        trans = await conn.begin()
        session = AsyncSession(bind=conn)
        yield session
        await trans.rollback()
        await session.close()


@pytest.fixture
async def async_client(db_session) -> AsyncClient:
    """テスト用HTTPクライアント（DBセッションを差し替え済み）"""
    def override_get_db():
        yield db_session

    app.dependency_overrides[get_db] = override_get_db
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as client:
        yield client
    app.dependency_overrides.clear()
```

### ロール別テストユーザー

```python
# tests/conftest.py（続き）
from app.models import User
from app.auth import create_access_token, hash_password


async def _create_test_user(db_session: AsyncSession, email: str, role: str) -> dict:
    """テストユーザーを作成してトークン付きで返す"""
    user = User(
        email=email,
        password_hash=hash_password("TestPass1"),
        display_name=f"Test {role.title()}",
        role=role,
        email_verified=True,
    )
    db_session.add(user)
    await db_session.flush()
    token = create_access_token(user_id=str(user.id), role=user.role)
    return {"id": str(user.id), "email": email, "role": role, "token": token}


@pytest.fixture
async def test_employee(db_session) -> dict:
    return await _create_test_user(db_session, "employee@test.com", "employee")


@pytest.fixture
async def test_leader(db_session) -> dict:
    return await _create_test_user(db_session, "leader@test.com", "leader")


@pytest.fixture
async def test_hr(db_session) -> dict:
    return await _create_test_user(db_session, "hr@test.com", "hr")


@pytest.fixture
async def test_admin(db_session) -> dict:
    return await _create_test_user(db_session, "admin@test.com", "admin")
```

### 機能固有のフィクスチャ

```python
# tests/F-002/conftest.py
from app.models import Shift

@pytest.fixture
async def test_shift(db_session, test_employee) -> dict:
    """テスト用シフトデータ"""
    shift = Shift(
        user_id=test_employee["id"],
        date="2026-03-29",
        start_time="09:00",
        end_time="18:00",
    )
    db_session.add(shift)
    await db_session.flush()
    return {"id": str(shift.id), "user_id": test_employee["id"]}
```

### ファクトリパターン（柔軟なデータ生成が必要な場合）

```python
# tests/factories.py
from dataclasses import dataclass, field
from uuid import uuid4


@dataclass
class UserFactory:
    email: str = field(default_factory=lambda: f"user-{uuid4().hex[:8]}@test.com")
    password: str = "TestPass1"
    display_name: str = "Test User"
    role: str = "employee"
    email_verified: bool = True

    async def create(self, db_session) -> dict:
        from app.models import User
        from app.auth import hash_password, create_access_token

        user = User(
            email=self.email,
            password_hash=hash_password(self.password),
            display_name=self.display_name,
            role=self.role,
            email_verified=self.email_verified,
        )
        db_session.add(user)
        await db_session.flush()
        token = create_access_token(user_id=str(user.id), role=user.role)
        return {"id": str(user.id), "email": self.email, "role": self.role, "token": token}
```

使用例:

```python
async def test_カスタムユーザーでの操作(db_session, async_client):
    user = await UserFactory(role="admin", display_name="管理者テスト").create(db_session)
    headers = {"Authorization": f"Bearer {user['token']}"}
    resp = await async_client.get("/api/v1/admin/users", headers=headers)
    assert resp.status_code == 200
```

## モック・スタブ戦略

### 外部APIのモック（unittest.mock）

```python
from unittest.mock import AsyncMock, patch

# F-001:T-005
@pytest.mark.asyncio
async def test_T005_確認メール送信(async_client: AsyncClient):
    """確認メール送信のモック"""
    with patch("app.services.email.send_verification_email", new_callable=AsyncMock) as mock_send:
        mock_send.return_value = True

        response = await async_client.post("/api/v1/auth/register", json={...})
        assert response.status_code == 201

        # モックの呼び出しを検証
        mock_send.assert_called_once()
        call_args = mock_send.call_args
        assert call_args[1]["to"] == "test@example.com"
        assert "verify" in call_args[1]["body"]
```

### 外部APIのモック（respx — HTTPレベル）

外部のHTTP APIを呼び出す場合は `respx` でHTTPレベルでモックする:

```python
import respx
from httpx import Response

@pytest.mark.asyncio
async def test_外部API連携(async_client: AsyncClient):
    with respx.mock:
        respx.post("https://api.external.com/notify").mock(
            return_value=Response(200, json={"status": "ok"})
        )
        response = await async_client.post("/api/v1/some-endpoint", json={...})
        assert response.status_code == 200
```

### 時刻の固定（freezegun）

```python
from freezegun import freeze_time

# F-001:T-008
@freeze_time("2026-03-29 09:00:00")
@pytest.mark.asyncio
async def test_T008_アカウントロック(async_client: AsyncClient, test_user):
    """30分間ロックの検証で時刻固定が必要"""
    # 5回失敗
    for _ in range(5):
        await async_client.post("/api/v1/auth/login", json={"email": test_user["email"], "password": "wrong"})

    # ロック中
    resp = await async_client.post("/api/v1/auth/login", json={"email": test_user["email"], "password": "correct"})
    assert resp.status_code == 423

    # 30分後に解除
    with freeze_time("2026-03-29 09:31:00"):
        resp = await async_client.post("/api/v1/auth/login", json={"email": test_user["email"], "password": "correct"})
        assert resp.status_code == 200
```

### フィクスチャでのモック注入

テスト全体で共通のモックは `conftest.py` のフィクスチャで設定する:

```python
# conftest.py
@pytest.fixture(autouse=True)
def mock_email_service():
    """全テストでメール送信をモックする"""
    with patch("app.services.email.send_email", new_callable=AsyncMock) as mock:
        mock.return_value = True
        yield mock
```

## 結合テスト実装パターン

### ファイル分割規則

結合テスト計画書のH3グループ（機能ペア）単位でファイルを分割する:

```
specs/integration-test.md:
  ### F-001 × F-002: 打刻 → 勤怠表連携  →  tests/integration/test_f001_f002.py
  ### F-004 × F-005: 休暇 → 承認連携     →  tests/integration/test_f004_f005.py
```

スラグ生成: `test_f{XXX}_f{YYY}.py`（F- を除去し小文字化）

### 基本構造

```python
"""F-001 × F-002: 打刻 → 勤怠表連携テスト"""
import pytest
from datetime import date
from httpx import AsyncClient
from sqlalchemy.ext.asyncio import AsyncSession

pytestmark = pytest.mark.integration


# INT-001
@pytest.mark.asyncio
async def test_INT001_打刻データが勤怠表に反映(
    async_client: AsyncClient,
    test_employee: dict,
    db_session: AsyncSession,
):
    """INT-001: 打刻データが月次勤怠表に正しく反映される"""
    headers = {"Authorization": f"Bearer {test_employee['token']}"}

    # テスト手順1: 出勤打刻
    resp = await async_client.post(
        "/api/v1/attendances/punch",
        json={"punch_type": "clock_in"},
        headers=headers,
    )
    assert resp.status_code == 200

    # テスト手順2: 退勤打刻
    resp = await async_client.post(
        "/api/v1/attendances/punch",
        json={"punch_type": "clock_out"},
        headers=headers,
    )
    assert resp.status_code == 200

    # テスト手順3: 勤怠表を取得して反映を検証
    resp = await async_client.get("/api/v1/timesheets/current", headers=headers)
    assert resp.status_code == 200
    data = resp.json()
    today_record = next(r for r in data["records"] if r["date"] == str(date.today()))
    assert today_record["clock_in"] is not None
    assert today_record["clock_out"] is not None
```

### トランザクション整合性テスト

複数テーブルの更新が正しくコミット/ロールバックされるかを検証する:

```python
# INT-005
@pytest.mark.asyncio
async def test_INT005_休暇承認でシフト自動調整(
    async_client: AsyncClient,
    test_employee: dict,
    test_leader: dict,
    db_session: AsyncSession,
):
    """INT-005: 休暇が承認されるとシフトテーブルが自動調整される"""
    # 前提条件: employeeが翌日のシフトを持っている

    # テスト手順1: 休暇申請
    resp = await async_client.post(
        "/api/v1/leaves",
        json={"date": "2026-04-01", "leave_type": "paid"},
        headers={"Authorization": f"Bearer {test_employee['token']}"},
    )
    assert resp.status_code == 201
    leave_id = resp.json()["id"]

    # テスト手順2: 上長が承認
    resp = await async_client.patch(
        f"/api/v1/leaves/{leave_id}/approve",
        headers={"Authorization": f"Bearer {test_leader['token']}"},
    )
    assert resp.status_code == 200

    # テスト手順3: シフトテーブルが更新されているか検証
    resp = await async_client.get(
        "/api/v1/shifts?date=2026-04-01",
        headers={"Authorization": f"Bearer {test_employee['token']}"},
    )
    assert resp.status_code == 200
    shift = resp.json()
    assert shift["status"] == "leave"  # シフトが休暇に変更されている
```

### ロールバック検証テスト

エラー発生時に関連テーブルの状態が変更前に戻ることを検証する:

```python
# INT-010
@pytest.mark.asyncio
async def test_INT010_承認エラー時のロールバック(
    async_client: AsyncClient,
    test_leader: dict,
    db_session: AsyncSession,
):
    """INT-010: 承認処理中にエラーが発生した場合、関連テーブルがロールバックされる"""
    leave_id = "..."  # セットアップで作成

    # テスト手順1: 承認前のDB状態を記録
    from sqlalchemy import select, func
    from app.models import Shift, LeaveRequest

    leave_before = await db_session.get(LeaveRequest, leave_id)
    assert leave_before.status == "pending"

    # テスト手順2: 外部サービスがエラーを返す状態にする（モック）

    # テスト手順3: 承認を実行（エラーが発生する）
    resp = await async_client.patch(
        f"/api/v1/leaves/{leave_id}/approve",
        headers={"Authorization": f"Bearer {test_leader['token']}"},
    )
    assert resp.status_code == 500

    # テスト手順4: DB状態が変更前に戻っていることを検証
    await db_session.refresh(leave_before)
    assert leave_before.status == "pending"  # ロールバックされている
```

### 認証・認可の連携テスト

```python
# INT-015
@pytest.mark.asyncio
async def test_INT015_トークンが複数APIにまたがって有効(
    async_client: AsyncClient,
    test_employee: dict,
):
    """INT-015: 認証トークンが複数APIで一貫して有効"""
    headers = {"Authorization": f"Bearer {test_employee['token']}"}

    # 異なるAPIエンドポイントで同じトークンが有効
    for endpoint in [
        "/api/v1/attendances/punch",
        "/api/v1/timesheets/current",
        "/api/v1/users/me",
    ]:
        resp = await async_client.get(endpoint, headers=headers)
        assert resp.status_code != 401, f"{endpoint} で認証エラー"
```

### conftest.py の構成

結合テスト用の共通フィクスチャは `tests/integration/conftest.py` に配置する。既存の単体テスト用 `conftest.py` と共通部分がある場合は、上位ディレクトリ（`tests/conftest.py`）に集約し、結合テスト固有のフィクスチャのみ `tests/integration/conftest.py` に配置する。

## テスト関数命名規則

| パターン | 例 |
|---------|-----|
| `test_{T-ID}_{テスト名slug}` | `test_T001_ユーザー登録_正常系` |

- T-IDのハイフンは関数名では除去する（例: `T-001` → `T001`）
- テスト名は日本語のまま使用してよい（pytestは日本語関数名をサポート）

## テスト実行コマンド

```bash
# 単体テスト（機能単位）
python -m pytest {dir}/tests/{F-ID}/ -v --tb=short

# 結合テスト（全件）
python -m pytest {dir}/tests/integration/ -v --tb=short -m integration

# 特定ID実行
python -m pytest -k "T001 or T005"

# 結合テスト特定ID
python -m pytest tests/integration/ -v --tb=short -k "INT001 or INT005"

# 結合テスト特定ファイル（機能ペア単位）
python -m pytest tests/integration/test_f001_f002.py -v --tb=short
```

## 結合テストの分離

結合テストには `@pytest.mark.integration` を付与し、単体テストと分離実行可能にする。`pyproject.toml` の `[tool.pytest.ini_options]` に `markers` として `integration` を登録すること。

## テストインフラセットアップチェックリスト

初めてテストを書く際に確認する:

| 確認項目 | 内容 |
|---------|------|
| テストフレームワーク設定 | `pyproject.toml [tool.pytest.ini_options]` |
| テスト用DB | Docker Compose の test DB サービス |
| 共通フィクスチャ | `tests/conftest.py` |
| テスト用パッケージ | `pytest`, `httpx`, `pytest-asyncio` |
| 結合テストマーカー | `[tool.pytest.ini_options] markers` に `integration` |

存在しない場合のみ最小限の設定を生成する。既存の設定がある場合は最優先で尊重する。
