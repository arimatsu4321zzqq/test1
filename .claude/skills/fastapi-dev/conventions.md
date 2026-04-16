# FastAPI Project Conventions

プロジェクト固有の命名規則とフォーマット設定。Python一般の規約（snake_case、型ヒント、import順序等）はClaudeが既知のため省略。

## 命名規則（FastAPI固有）

| 対象 | 規則 | 例 |
|------|------|-----|
| URLパス | kebab-case | `/api/v1/user-profiles` |
| クエリパラメータ | snake_case | `?page_size=10&sort_by=name` |
| JSONフィールド | snake_case | `{"user_name": "...", "created_at": "..."}` |
| ルーター変数 | `router` | `router = APIRouter()` |

## ファイル命名

| ディレクトリ | 規則 | 例 |
|-------------|------|-----|
| schemas/ | 単数形 | `user.py`, `resource.py` |
| cruds/ | 単数形 | `user.py`, `resource.py` |
| routers/ | 単数形 | `user.py`, `resource.py` |
| utils/ | 機能名 | `auth.py`, `helpers.py` |

## ruff設定

```toml
# pyproject.toml
[tool.ruff]
line-length = 100
target-version = "py313"

[tool.ruff.lint]
select = ["E", "F", "I", "W", "B", "UP", "RUF"]
ignore = ["E501"]

[tool.ruff.lint.isort]
known-first-party = ["app", "schemas", "cruds", "routers"]
```
