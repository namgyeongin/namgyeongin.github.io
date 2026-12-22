---
title: "장고 ORM을 통해 기존 DB 구조 변경 시 마이그레이션 실제 동작 흐름"
slug: "django-migration-schema-change-flow"
date: 2026-12-22T17:40:00+09:00
draft: false
description: "모델과 테이블이 왜 따로 있는지부터 시작해, 칸 하나를 추가할 때 makemigrations와 migrate가 DB 안에서 실제로 하는 일을 SQL로 따라가며 정리했다. NOT NULL 칸을 추가할 때 생기는 문제도 다룬다."
categories: ["백엔드"]
tags: ["django", "orm", "migration", "sqlite"]
---

스터디 모임 사이트의 게시글에 "상단 고정" 기능을 넣으려고 `Post` 모델에 `is_pinned` 한 줄을 추가했다. `migrate`를 하기 전에 실행될 SQL을 먼저 열어 봤는데, 거기에 `DROP TABLE`이 있었다. 칸 하나를 추가하는데 왜 게시글 테이블을 지우는 걸까.

이 질문을 따라가다 보니 더 앞의 질문에 닿았다. 파이썬의 모델과 DB의 테이블은 왜 따로 있고, 왜 서로 변환해야 할까. 개발을 모르는 사람도 따라올 수 있게 여기서부터 정리했다.

## 모델은 빈 신청서 양식이다

동아리 가입 신청서를 떠올리면 쉽다. 양식에는 이름, 연락처 칸이 있고, 사람마다 한 장씩 채워서 낸다. 총무는 받은 신청서를 장부에 한 줄씩 옮겨 적는다.

장고에서 게시글을 다루는 방식이 이것과 같다.

| 비유 | 파이썬(프로그램) | DB(저장소) |
|---|---|---|
| 어떤 칸이 있는지 정한 틀 | `Post` 클래스 = 모델 | `studies_post` 테이블의 구조 |
| 칸 하나 | `title` 같은 필드 | 열(컬럼) |
| 내용을 채운 한 건 | `post` 객체 | 행(로우) |

처음엔 모델을 "데이터를 설명하는 객체"라고만 이해했다. 나눠 보니 모델은 양식이고, 그 양식으로 만든 `post` 객체가 채워진 신청서 한 장이었다.

```python
class Post(models.Model):                      # 양식
    title = models.CharField(max_length=200)
    is_pinned = models.BooleanField(default=False)

post = Post(title="첫 글")                      # 채워진 한 장
```

## 왜 같은 글이 두 가지 모습으로 있을까

하나로 통일하면 편할 것 같지만, 둘은 있는 곳과 잘하는 일이 다르다.

- **파이썬 객체는 책상 위의 종이다.** 메모리에 있어서 바로 꺼내 읽고 고치기 좋다. 대신 프로그램이 끝나면 사라진다.
- **DB의 행은 금고 속 장부의 한 줄이다.** 파일에 있어서 프로그램을 꺼도 남는다. 수많은 글에서 원하는 것을 찾고, 규칙에 어긋난 값을 막는 일도 잘한다.

책상만 있으면 퇴근할 때 전부 사라진다. 금고만 있으면 글 하나를 다룰 때마다 장부의 말로 일해야 한다. 그래서 둘을 다 쓴다.

## 왜 그대로 넣지 않고 변환할까

장부에 적을 수 있는 값의 종류가 정해져 있기 때문이다. SQLite의 칸에는 숫자, 글자, 이진 데이터, 빈 값만 들어간다. 파이썬 객체는 통째로 들어가지 않는다. 또 DB는 파이썬 전용이 아니라 자바 같은 다른 언어의 프로그램도 쓰기 때문에, 특정 언어의 객체 모양에 맞출 수도 없다.

그래서 같은 글도 양쪽에서 이렇게 다르게 적힌다.

| 내용 | 파이썬 객체 | SQLite의 행 |
|---|---|---|
| 제목 | `"첫 글"` | `첫 글` |
| 고정 여부 | `False` | `0` |
| 작성 시각 | `datetime` 객체 | 날짜를 적은 글자 |
| **소속 모임** | `Study` 객체 | 모임 번호 `3` |

색칠한 줄이 가장 큰 차이다. 파이썬에서는 `post.study`가 모임 객체를 바로 가리킨다. 장부의 칸에는 모임을 통째로 넣을 수 없으니 번호만 적는다. 이 번호가 외래 키(Foreign Key)다.

둘 사이를 오가며 옮겨 적는 통역사가 ORM이다.

```mermaid
flowchart TB
    A["파이썬 객체 (책상 위 종이)<br/>is_pinned = False<br/>study = Study 객체"]
    B["ORM (통역사)"]
    C["DB의 행 (금고 속 장부)<br/>is_pinned = 0<br/>study_id = 3"]
    A -- "저장: save()" --> B
    B -- "INSERT / UPDATE" --> C
    C -- "조회 결과" --> B
    B -- "객체로 변환" --> A
```

둘은 실시간으로 이어진 하나가 아니다. 책상 위 종이를 고쳤다고 장부가 저절로 바뀌지는 않는다.

```python
post = Post.objects.get(id=1)   # 장부의 한 줄 → 종이
post.is_pinned = True           # 종이만 바뀜
post.save()                     # 이제 장부도 바뀜
```

## 양식을 바꾸면 장부도 바꿔야 한다

여기까지 오면 마이그레이션이 필요한 이유가 보인다. 모델에 `is_pinned`를 적은 것은 신청서 양식에 칸을 하나 추가한 일이다. 장부에는 아직 그 칸이 없다.

장부에 칸이 생기기까지의 전체 흐름은 이렇다.

```mermaid
flowchart TB
    A["1. 모델 수정<br/>코드에만 is_pinned가 있음"]
    B["2. makemigrations<br/>변경 내용을 0002에 기록"]
    C["3. sqlmigrate<br/>실행될 SQL 미리 보기"]
    D["4. migrate<br/>DB의 구조가 실제로 바뀜"]
    E["5. save()<br/>바뀐 구조에 데이터 저장"]
    A --> B --> C --> D --> E
```

1~3번까지는 DB가 그대로다. `makemigrations`는 변경 설명서를 쓸 뿐이고, `sqlmigrate`는 SQL을 보여 주기만 한다. DB는 4번에서 처음 바뀐다. 두 명령의 역할과 적용 기록은 [장고 마이그레이션과 ORM]({{< relref "/posts/2026-12-22-django-migration-and-orm-db-switch.md" >}})에 적어 두었다.

처음엔 `migrate`를 모델과 DB의 "동기화"라고 생각했다. 방향이 있다는 점에서 조금 달랐다. 변경은 모델 → 마이그레이션 파일 → DB 한 방향으로만 전달된다. 그리고 `migrate`가 바꾸는 것은 열(구조)이다. 행(글)은 `save()`를 할 때 늘어난다.

## DROP TABLE이 나온 이유

`sqlmigrate studies 0002`로 본 SQL에서 뼈대만 남기면 이렇다.

```sql
BEGIN;
CREATE TABLE "new__studies_post" (..., "is_pinned" bool NOT NULL, ...);
INSERT INTO "new__studies_post" (..., "is_pinned")
  SELECT ..., 0 FROM "studies_post";
DROP TABLE "studies_post";
ALTER TABLE "new__studies_post" RENAME TO "studies_post";
CREATE INDEX "studies_post_study_id_22634f83" ON "studies_post" ("study_id");
COMMIT;
```

기존 장부에 칸을 끼워 넣는 게 아니라, 칸이 하나 더 있는 새 장부를 만들어 옮겨 적고 있었다.

```mermaid
flowchart TB
    A["1. CREATE<br/>is_pinned 칸이 있는<br/>빈 테이블 생성"]
    B["2. INSERT<br/>기존 글을 복사하고<br/>새 칸은 0으로 채움"]
    C["3. DROP<br/>복사가 끝난 옛 테이블 삭제"]
    D["4. RENAME<br/>새 테이블에 원래 이름을 붙임"]
    A --> B --> C --> D
```

`DROP`은 복사가 끝난 뒤에 나온다. 전체가 `BEGIN`과 `COMMIT` 사이에 있어서 중간에 실패하면 처음 상태로 돌아간다. 글은 사라지지 않는다.

그렇다고 구조를 바꿀 때마다 테이블을 새로 만드는 것은 아니다. SQLite는 기존 테이블을 고치는 기능이 제한적이라 장고가 이 방식으로 대신한다. [장고 문서](https://docs.djangoproject.com/en/6.1/topics/migrations/#sqlite)에도 같은 순서가 적혀 있다. SQLite라도 비워 둘 수 있는 칸(`null=True`)을 기본값 없이 추가하면 SQL이 한 줄로 끝난다.

```sql
ALTER TABLE "studies_post" ADD COLUMN "memo" varchar(20) NULL;
```

PostgreSQL이나 MySQL은 보통 이렇게 기존 테이블에 바로 추가한다. 다만 MySQL은 구조 변경을 트랜잭션으로 묶지 못해서, 중간에 실패하면 직접 되돌려야 한다.

## 새 칸이 NOT NULL이면 어떻게 될까

`is_pinned`는 기존 글에 `0`을 채우면 됐다. 그런데 반드시 값이 있어야 하는(NOT NULL) 칸인데 기본값이 없다면 어떻게 될까.

```python
phone = models.CharField(max_length=20)
```

한 번은 문제가 없을 거라고 생각했다. 구조만 추가하는 일이고, 새 칸에는 원래 데이터가 없었으니까. 그런데 테이블을 만든 다음에 기존 글을 옮겨 넣는 순간이 있었다. 새 칸이 아니라 이미 저장된 글이 문제였다.

| 단계 | 결과 | 이유 |
|---|---|---|
| `CREATE TABLE` | 성공 | 빈 테이블이라 규칙을 어긴 행이 없다 |
| **`INSERT ... SELECT`** | 실패 | 기존 글에 `phone`으로 넣을 값이 없다 |

NOT NULL은 행이 들어올 때 검사하는 규칙이다. 마이그레이션 파일에서 기본값을 일부러 지우고 연습용 DB에 실행하면 이 오류가 나온다.

```text
django.db.utils.IntegrityError: NOT NULL constraint failed: new__studies_post.phone
```

옛 테이블을 지우기 전에 멈췄고, 전체가 취소되어 기존 글은 그대로 남았다.

### 장고는 미리 물어본다

실제로는 여기까지 가기 전에 `makemigrations`가 멈추고 묻는다.

```text
It is impossible to add a non-nullable field 'phone' to post without specifying a default.
 1) Provide a one-off default now (will be set on all existing rows with a null value for this column)
 2) Quit and manually define a default value in models.py.
```

1번을 고르고 `"미입력"`을 넣으면 그 값이 마이그레이션 파일에 함께 기록된다.

```python
operations = [
    migrations.AddField(
        model_name="post",
        name="phone",
        field=models.CharField(default="미입력", max_length=20),
        preserve_default=False,
    ),
]
```

파일 어디에도 NOT NULL이라는 말은 없다. 장고 필드는 NOT NULL이 기본이고, 비워도 될 때만 `null=True`가 적힌다. [`preserve_default=False`](https://docs.djangoproject.com/en/6.1/ref/migration-operations/#addfield)는 이 기본값을 기존 글을 채우는 데 한 번만 쓰고, 모델에는 남기지 않는다는 표시다.

### 상황별로 고르는 방법

| 상황 | 방법 |
|---|---|
| 모두 같은 값으로 채워도 된다 | `default`를 주거나 한 번만 쓸 값을 입력 |
| 비어 있어도 된다 | `null=True` |
| **글마다 값이 달라야 한다** | 세 번에 나눠서 변경 |

색칠한 줄은 `unique=True`인 칸이 대표적이다. 모든 글에 같은 값을 넣으면 중복이라 실패한다. 이때는 잠깐 비워 둘 수 있게 했다가, 다 채운 뒤에 잠근다.

```mermaid
flowchart TB
    A["1. null=True로 칸 추가<br/>기존 글은 모두 빈 값"]
    B["2. RunPython으로<br/>글마다 알맞은 값 채우기"]
    C["3. null=True 제거<br/>NOT NULL로 변경"]
    A --> B --> C
```

## 정리하며

- 모델은 양식, 객체는 채워진 종이, 테이블은 장부다. 있는 곳과 쓰임이 달라서 ORM이 사이에서 옮겨 적는다.
- 모델을 고쳐도 DB는 그대로다. `makemigrations`가 설명서를 쓰고, `migrate`가 그대로 고친다.
- SQLite에서는 새 테이블을 만들어 복사하고 바꿔치기하는 경우가 많다. `DROP TABLE`은 그 과정의 일부다.
- 구조를 바꿀 때 어려운 부분은 새 칸이 아니라 이미 들어 있는 데이터다.

칸을 추가할 때는 "이 칸에 기존 데이터는 어떤 값을 가져야 하지"를 먼저 정하고, `migrate` 전에 `sqlmigrate`로 SQL을 한 번 읽는다.
