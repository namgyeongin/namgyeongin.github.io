---
title: "장고 마이그레이션과 ORM: DB를 바꿀 때 무엇이 편하고 무엇은 직접 해야 하나"
slug: "django-migration-and-orm-db-switch"
date: 2026-12-22T00:00:00+09:00
draft: false
description: "makemigrations와 migrate가 하는 일, 그리고 SQLite에서 Oracle로 옮긴다고 가정했을 때 ORM 덕분에 그대로 쓰는 것과 직접 해야 하는 일을 정리했다."
categories: ["백엔드"]
tags: ["django", "orm", "migration", "oracle", "sqlite"]
---

스터디 모임 사이트를 장고로 만들고 있다. 모임(`Study`), 게시글(`Post`), 댓글(`Comment`) 모델을 만들고 데이터를 넣고 나니 질문이 하나 생겼다. 지금은 SQLite인데, 나중에 Oracle로 바꾸면 지금까지 짠 코드는 얼마나 고쳐야 할까.

처음엔 "ORM을 썼으니 설정만 바꾸고 `migrate` 한 번 치면 끝"이라고 생각했다. 절반만 맞는 생각이었다. 이 글은 그 생각이 어디서 틀렸는지, 그리고 실제로 옮긴다면 어떤 순서로 해야 하는지 정리한 기록이다.

## makemigrations와 migrate는 따로 있다

장고에서 테이블 구조는 `models.py`의 클래스로 정한다.

```python
class Study(models.Model):
    title = models.CharField("모임 이름", max_length=100)
    capacity = models.PositiveIntegerField("정원")
    is_open = models.BooleanField("모집 중", default=True)
```

모델을 바꾼 뒤에는 명령을 두 번 실행한다.

```bash
uv run python manage.py makemigrations   # 변경 내용을 파일로 기록
uv run python manage.py migrate          # 기록을 DB에 반영
```

`makemigrations`는 DB를 건드리지 않는다. `models.py`와 이전 마이그레이션을 비교해서 바뀐 점을 `studies/migrations/0001_initial.py` 같은 파이썬 파일로 남길 뿐이다. 실제로 테이블을 만들거나 고치는 것은 `migrate`다.

둘을 나눈 이유는 마이그레이션 파일이 Git에 올라가는 설계도이기 때문이다. 팀원은 내 코드를 받아 `migrate`만 하면 같은 구조의 DB를 갖게 된다. 스프링에서 Flyway나 Liquibase로 관리하는 변경 이력을 장고는 모델에서 자동으로 만들어 준다.

## migrate는 어디까지 했는지 기억한다

장고는 DB 안에 `django_migrations`라는 기록용 테이블을 둔다. 적용한 마이그레이션 이름을 여기에 적어 두고, 다음 `migrate` 때는 기록에 없는 것만 실행한다.

```text
$ uv run python manage.py showmigrations studies
studies
 [X] 0001_initial
```

`[X]`가 그 기록이다. 그래서 같은 DB에서 `Study`에 칸을 하나 추가하고 `migrate`하면, 기존 모임 데이터는 그대로 두고 칸만 늘어난다.

처음엔 이것을 보고 `migrate`가 "같은 DB를 업그레이드하는 명령"이라고 이해했다. 이것도 반만 맞았다. 기록 테이블이 비어 있는 새 DB에서 `migrate`를 실행하면 0001부터 전부 실행해 테이블을 처음부터 만든다. `migrate`는 연결된 DB가 무엇이든 그 구조를 마이그레이션 파일에 맞춰 최신으로 만드는 명령이다.

## ORM 덕분에 코드는 그대로 둔다

게시글과 댓글을 넣고 세는 코드는 이렇게 짰다.

```python
python_study = Study.objects.get(title="파이썬 첫걸음")
Post.objects.create(study=python_study, title="첫 모임 안내", ...)

Study.objects.annotate(post_count=Count("posts")).order_by("id")
```

여기에는 SQL이 한 줄도 없다. 원하는 결과만 적고, SQL은 장고가 연결된 DB에 맞게 만든다. 예를 들어 "최신 글 5개"는 SQLite에서는 `LIMIT 5`로, Oracle에서는 `FETCH FIRST 5 ROWS ONLY`로 바뀐다. SQL을 직접 썼다면 DB를 바꿀 때 이런 문법 차이를 모두 손으로 고쳐야 한다. 그래서 프로젝트 규칙에도 `raw()`와 SQL 문자열을 쓰지 않는다고 적어 두었다.

스프링과 비교하면 `models.Model` 상속은 `@Entity`, `Post.objects`는 `PostRepository`에 해당한다. 장고는 상속 하나로 엔티티와 조회 창구를 함께 받는다.

## migrate는 데이터를 옮기지 않는다

여기서 처음 생각이 틀렸다. Oracle을 준비하고 설정을 바꾼 뒤 `migrate`를 치면, 지금 SQLite에 있는 모임 3개, 게시글 3개, 댓글 2개가 따라올 줄 알았다.

`migrate`는 구조만 다룬다. 새 Oracle에는 빈 테이블만 생긴다. 이사에 비유하면 `migrate`는 새 집에 빈 책장을 설치하는 일이고, 책을 옮기는 일은 따로 해야 한다. 장고에서는 `dumpdata`와 `loaddata`가 그 일을 한다.

- `dumpdata`: 지금 DB의 데이터를 DB 종류와 무관한 JSON 파일로 꺼낸다.
- `loaddata`: 그 파일을 읽어 새 DB에 넣는다.

## 순서를 한 번 틀렸다

옮기는 순서를 처음엔 이렇게 잡았다.

1. Oracle 클라이언트 설치
2. `settings.py`의 DB를 Oracle로 변경
3. `dumpdata`로 SQLite 데이터를 JSON으로 꺼내기
4. `migrate`로 Oracle에 테이블 만들기
5. `loaddata`로 데이터 넣기

2번과 3번이 거꾸로였다. `dumpdata`는 지금 `settings.py`에 연결된 DB에서 데이터를 꺼낸다. 설정을 먼저 Oracle로 바꾸면 비어 있는 Oracle에서 꺼내려 하게 된다. SQLite에 연결된 상태에서 먼저 꺼내 두고 설정을 바꿔야 한다.

고친 순서는 이렇다.

| 순서 | 작업 | 연결된 DB |
|---|---|---|
| 1 | Oracle 서버·계정 준비, 드라이버 설치 | SQLite |
| 2 | `dumpdata`로 데이터 꺼내기 | SQLite |
| 3 | `settings.py`를 Oracle로 변경 | Oracle |
| 4 | `migrate`로 빈 테이블 만들기 | Oracle |
| 5 | `loaddata`로 데이터 넣기 | Oracle |
| 6 | 테스트와 관리자 화면으로 확인 | Oracle |

꺼내고, 갈아타고, 책장을 만들고, 넣는다. 연결된 DB를 기준으로 나누면 흐름이 더 잘 보인다.

```mermaid
flowchart TB
    subgraph S["SQLite에 연결된 상태"]
        A["1. Oracle 서버·계정 준비, 드라이버 설치"] --> B["2. dumpdata로 data.json에 꺼내기"]
    end
    B --> C["3. settings.py를 Oracle로 변경"]
    subgraph O["Oracle에 연결된 상태"]
        D["4. migrate로 빈 테이블 만들기"] --> E["5. loaddata로 data.json 넣기"]
        E --> F["6. 테스트와 관리자 화면으로 확인"]
    end
    C --> D
```

핵심은 2번이 3번보다 앞에 있다는 점이다. 데이터는 SQLite에 연결되어 있을 때만 꺼낼 수 있다.

## 1단계: 무엇을 설치해야 하나

"Oracle 클라이언트 설치"라고 뭉뚱그려 적었던 1단계는 실제로 세 가지였다.

**Oracle DB 서버.** 데이터를 저장하는 본체다. 회사에서는 보통 DBA나 인프라팀이 운영하고 있어서 개발자는 접속 정보만 받는다. 개발용으로 내 컴퓨터에 띄운다면 무료 버전인 Oracle Database Free를 Docker로 실행하는 방법이 간단하다.

```bash
docker run -d --name oracle-free -p 1521:1521 \
  -e ORACLE_PWD=관리자비밀번호 \
  container-registry.oracle.com/database/free:latest
```

**앱 전용 계정.** Oracle에서는 계정이 곧 테이블을 담는 스키마다. 관리자 계정으로 앱을 돌리지 않고, 테이블과 시퀀스를 만들 수 있는 권한만 준 계정을 따로 만든다.

```sql
CREATE USER studyclub IDENTIFIED BY "앱계정비밀번호";
GRANT CREATE SESSION, CREATE TABLE, CREATE SEQUENCE,
      CREATE PROCEDURE, CREATE TRIGGER, CREATE VIEW TO studyclub;
ALTER USER studyclub QUOTA UNLIMITED ON USERS;
```

**파이썬 드라이버.** 파이썬과 Oracle 사이의 통역사다. 자바의 JDBC 드라이버(`ojdbc.jar`)와 같은 역할이다.

```bash
uv add oracledb
```

예전에는 파이썬에서 Oracle에 붙으려면 Oracle Instant Client를 따로 깔아야 했다. 지금의 [python-oracledb](https://python-oracledb.readthedocs.io/)는 기본인 Thin 모드에서 별도 클라이언트 없이 접속한다. 그래서 "클라이언트 설치"는 대부분 이 한 줄이면 된다.

SQLite 때 이런 준비가 없었던 이유도 여기서 이해했다. SQLite는 DB가 파일 하나이고, 그 파일을 다루는 모듈이 파이썬에 기본으로 들어 있다.

## 2~5단계: 명령으로 옮기기

```bash
# 2. SQLite에 연결된 상태에서 데이터 꺼내기
uv run python manage.py dumpdata --natural-foreign \
  --exclude contenttypes --exclude auth.permission -o data.json

# 3. settings.py의 DATABASES를 Oracle로 변경

# 4. Oracle에 빈 테이블 만들기
uv run python manage.py migrate

# 5. 데이터 넣기
uv run python manage.py loaddata data.json
```

`--exclude`로 뺀 두 가지는 `migrate`가 새 DB에 자동으로 만드는 데이터다. 같이 꺼내면 넣을 때 겹쳐서 오류가 난다.

3단계의 설정은 이런 모양이 된다. 비밀번호는 코드에 쓰지 않고 환경 변수에서 읽는다.

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.oracle",
        "NAME": "localhost:1521/FREEPDB1",
        "USER": os.environ["DB_USER"],
        "PASSWORD": os.environ["DB_PASSWORD"],
    }
}
```

## ORM이 가려 주지 못하는 것

ORM은 SQL 문법 차이를 가려 주지만, DB마다 동작이 다른 부분까지 모두 가려 주지는 못한다. [장고 공식 문서의 Oracle 항목](https://docs.djangoproject.com/en/6.1/ref/databases/#oracle-notes)에 이런 차이가 정리되어 있다.

- Oracle은 빈 문자열을 `NULL`로 저장한다. `description=""`로 거르는 코드는 결과가 달라질 수 있다.
- `TextField`는 Oracle에서 `NCLOB`이 되고, 이 칸으로는 `distinct()` 같은 일부 조회를 할 수 없다.

그래서 6단계가 필요하다. 옮긴 뒤 `manage.py test`를 새 DB에서 돌리고, 관리자 화면에서 데이터 개수가 그대로인지 확인한다. 테스트를 미리 만들어 두는 것이 DB를 바꿀 때 가장 확실한 대비라는 생각이 들었다.

## 정리하며

처음 기대는 "ORM이니까 DB를 바꿔도 아무것도 안 해도 된다"였다. 정리해 보니 역할이 나뉘어 있었다.

- 조회·저장 코드: ORM 덕분에 거의 그대로 쓴다.
- 테이블 구조: 마이그레이션 파일이 있으니 새 DB에서 `migrate` 한 번이면 된다.
- 데이터: `dumpdata`와 `loaddata`로 직접 옮긴다.
- DB별 동작 차이: 테스트로 확인한다.

SQL을 직접 짰다면 첫 번째와 두 번째를 모두 손으로 다시 해야 했다. 장고가 덜어 주는 부분은 생각보다 크다. 다만 덜어 주지 않는 부분이 어디인지 아는 것이 더 중요했다. 다음에는 Docker로 Oracle을 실제로 띄워 이 순서대로 옮겨 보고 결과를 남길 생각이다.
