# テスト リファレンス

テスト作成時に参照する。TestClient、dependency_overrides、テスト用設定の構成パターンを含む。

## テストパターン

```python
# tests/conftest.py
import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

from core.config import Settings
from core.dependencies import get_settings
from db.session import get_db
from main import app


# テスト用設定
class TestSettings(Settings):
    """テスト用設定（.envを読み込まない）"""

    model_config = Settings.model_config.copy()
    model_config["env_file"] = None  # .envを読み込まない

    DATABASE_URL: str = "sqlite:///./test.db"
    JWT_SECRET_KEY: str = "test-secret-key"
    DEBUG: bool = True


def get_test_settings():
    """テスト用設定を返す"""
    return TestSettings()


# テスト用DB
engine = create_engine(TestSettings().DATABASE_URL)
TestingSessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)


def override_get_db():
    """テスト用DBセッション"""
    db = TestingSessionLocal()
    try:
        yield db
    finally:
        db.close()


# 依存性のオーバーライド
app.dependency_overrides[get_settings] = get_test_settings
app.dependency_overrides[get_db] = override_get_db


@pytest.fixture
def client():
    """テストクライアント"""
    return TestClient(app)
```

```python
# tests/test_resource.py
class TestResourceEndpoints:
    """リソースエンドポイントのテスト"""

    def test_create_resource(self, client):
        """リソース作成テスト"""
        response = client.post(
            "/api/v1/resources",
            json={"name": "テストリソース", "description": "説明"}
        )
        assert response.status_code == 201
        data = response.json()
        assert data["name"] == "テストリソース"

    def test_get_resource(self, client):
        """リソース取得テスト"""
        response = client.get("/api/v1/resources/1")
        assert response.status_code == 200

    def test_get_resource_not_found(self, client):
        """リソース未発見テスト"""
        response = client.get("/api/v1/resources/9999")
        assert response.status_code == 404
```
