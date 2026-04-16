# エンドポイント実装 リファレンス

エンドポイント追加時に参照する。Schemas / Cruds / Routers の3層それぞれの実装パターンとコード例を含む。命名規則・コーディングスタイルは[conventions.md](../conventions.md)を参照。

## Contents

- [Schemas Layer](#schemas-layer) — BaseModel、field_validator、Create/Update/Response
- [Cruds Layer](#cruds-layer) — Raw SQL CRUD、text()、パラメータバインディング
- [Routers Layer](#routers-layer) — APIRouter、エンドポイント定義

## Schemas Layer

```python
from datetime import datetime

from pydantic import BaseModel, ConfigDict, Field, field_validator


class ResourceBase(BaseModel):
    """リソース基底スキーマ"""
    name: str = Field(..., description="リソース名", min_length=1, max_length=100)
    description: str = Field(..., description="リソースの説明")

    @field_validator("name")
    @classmethod
    def validate_name(cls, v: str) -> str:
        if not v or len(v) > 100:
            raise ValueError("名前は1〜100文字")
        return v


class ResourceCreate(ResourceBase):
    """リソース作成用スキーマ"""
    pass


class ResourceUpdate(BaseModel):
    """リソース更新用スキーマ（部分更新対応）"""
    name: str | None = Field(None, description="リソース名", min_length=1, max_length=100)
    description: str | None = Field(None, description="リソースの説明")


class ResourceResponse(ResourceBase):
    """リソースレスポンス用スキーマ"""
    model_config = ConfigDict(from_attributes=True)

    id: int = Field(..., description="リソースID")
    created_at: datetime = Field(..., description="作成日時")
```

## Cruds Layer

```python
import logging
from sqlalchemy import text, Row
from sqlalchemy.orm import Session
from fastapi import HTTPException, status
from schemas.resource import ResourceCreate, ResourceUpdate

logger = logging.getLogger(__name__)


def get_by_id(resource_id: int, db: Session) -> Row:
    """
    IDでリソースを取得する。

    Args:
        resource_id: リソースID
        db: データベースセッション

    Returns:
        リソース情報（Row）

    Raises:
        HTTPException: リソースが見つからない場合（404）
    """
    sql = text("SELECT id, name, description, created_at FROM resources WHERE id = :id")
    result = db.execute(sql, {"id": resource_id}).fetchone()
    # SELECT後はcommit不要
    if not result:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="リソースが見つかりません"
        )
    return result


def get_list(db: Session, skip: int = 0, limit: int = 100) -> list[Row]:
    """
    リソース一覧を取得する。

    Args:
        db: データベースセッション
        skip: オフセット
        limit: 取得件数上限

    Returns:
        リソース一覧（list[Row]）
    """
    sql = text("""
        SELECT id, name, description, created_at
        FROM resources
        ORDER BY created_at DESC
        LIMIT :limit OFFSET :skip
    """)
    return db.execute(sql, {"limit": limit, "skip": skip}).fetchall()


def create(data: ResourceCreate, db: Session) -> int:
    """
    リソースを新規作成する。

    Args:
        data: 作成するリソースデータ
        db: データベースセッション

    Returns:
        作成されたリソースのID

    Raises:
        HTTPException: 作成失敗時（500）
    """
    try:
        sql = text("""
            INSERT INTO resources (name, description)
            VALUES (:name, :description)
            RETURNING id
        """)
        result = db.execute(sql, {
            "name": data.name,
            "description": data.description
        })
        db.commit()
        return result.fetchone()[0]
    except Exception as e:
        logger.error("リソース作成エラー: %s", e)
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail="リソースの作成に失敗しました"
        )


def update(resource_id: int, data: ResourceUpdate, db: Session) -> None:
    """
    リソースを更新する。

    COALESCEパターンで部分更新に対応。
    更新可能なカラムはSQL文内で明示的に指定。

    Args:
        resource_id: リソースID
        data: 更新データ
        db: データベースセッション

    Returns:
        None

    Raises:
        HTTPException: 更新データなし（400）、更新失敗（500）
    """
    update_data = data.model_dump(exclude_unset=True)
    if not update_data:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="更新データがありません"
        )

    try:
        # カラムを明示的に指定（COALESCEで部分更新対応）
        sql = text("""
            UPDATE resources
            SET name = COALESCE(:name, name),
                description = COALESCE(:description, description),
                updated_at = CURRENT_TIMESTAMP
            WHERE id = :resource_id
        """)
        db.execute(sql, {
            "resource_id": resource_id,
            "name": update_data.get("name"),
            "description": update_data.get("description"),
        })
        db.commit()
    except Exception as e:
        logger.error("リソース更新エラー: %s", e)
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail="リソースの更新に失敗しました"
        )


def delete(resource_id: int, db: Session) -> None:
    """
    リソースを削除する。

    Args:
        resource_id: リソースID
        db: データベースセッション

    Returns:
        None

    Raises:
        HTTPException: 削除失敗時（500）
    """
    try:
        sql = text("DELETE FROM resources WHERE id = :resource_id")
        db.execute(sql, {"resource_id": resource_id})
        db.commit()
    except Exception as e:
        logger.error("リソース削除エラー: %s", e)
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail="リソースの削除に失敗しました"
        )
```

## Routers Layer

```python
from fastapi import APIRouter, status

from db.session import DbSession
from schemas.resource import ResourceCreate, ResourceUpdate, ResourceResponse
from cruds import resource as crud_resource
from utils.auth import CurrentUser

router = APIRouter(prefix="/api/v1/resources", tags=["resources"])


@router.get(
    "",
    response_model=list[ResourceResponse],
    summary="リソース一覧取得",
    description="リソースの一覧を取得する。ページネーション対応。"
)
def get_resources(
    current_user: CurrentUser,
    db: DbSession,
    skip: int = 0,
    limit: int = 100,
):
    """リソース一覧を取得。"""
    return crud_resource.get_list(db, skip=skip, limit=limit)


@router.get(
    "/{resource_id}",
    response_model=ResourceResponse,
    summary="リソース取得",
    description="指定IDのリソースを取得する。"
)
def get_resource(
    resource_id: int,
    current_user: CurrentUser,
    db: DbSession,
):
    """IDでリソースを取得。"""
    return crud_resource.get_by_id(resource_id, db)


@router.post(
    "",
    response_model=ResourceResponse,
    status_code=status.HTTP_201_CREATED,
    summary="リソース作成",
    description="新しいリソースを作成する。"
)
def create_resource(
    data: ResourceCreate,
    current_user: CurrentUser,
    db: DbSession,
):
    """リソースを新規作成。"""
    resource_id = crud_resource.create(data, db)
    return crud_resource.get_by_id(resource_id, db)


@router.patch(
    "/{resource_id}",
    response_model=ResourceResponse,
    summary="リソース更新",
    description="リソースを部分更新する。"
)
def update_resource(
    resource_id: int,
    data: ResourceUpdate,
    current_user: CurrentUser,
    db: DbSession,
):
    """リソースを更新。"""
    # 存在確認
    crud_resource.get_by_id(resource_id, db)
    crud_resource.update(resource_id, data, db)
    return crud_resource.get_by_id(resource_id, db)


@router.delete(
    "/{resource_id}",
    status_code=status.HTTP_204_NO_CONTENT,
    summary="リソース削除",
    description="リソースを削除する。"
)
def delete_resource(
    resource_id: int,
    current_user: CurrentUser,
    db: DbSession,
):
    """リソースを削除。"""
    # 存在確認
    crud_resource.get_by_id(resource_id, db)
    crud_resource.delete(resource_id, db)
```
