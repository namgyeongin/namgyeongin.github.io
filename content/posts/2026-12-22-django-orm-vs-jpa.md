---
title: "자바 스프링 경험으로 본 장고 ORM: JPA와 무엇이 다른가"
slug: "django-orm-vs-jpa"
date: 2026-12-22T11:00:00+09:00
draft: false
description: "스프링에서 JPA를 쓰던 기억을 기준으로 장고 ORM을 비교했다. 서비스·리포지토리 계층, 연결과 커밋, 변경 감지, N+1을 두 쪽이 각각 어떻게 다루는지 정리했다."
categories: ["백엔드"]
tags: ["django", "orm", "jpa", "spring"]
---

스프링을 할 때 DB를 다루는 일은 늘 조심스러웠다. 커밋을 빠뜨리면 데이터가 반영되지 않았고, JDBC를 직접 쓸 때는 `try-finally`로 연결을 꼭 닫아야 했다. JPA로 넘어가서는 엔티티, 리포지토리, 서비스를 계층별로 나눠 만들었다.

장고로 스터디 모임 사이트를 만들면서 이런 코드를 한 줄도 쓰지 않았다는 걸 알아챘다. 리포지토리 파일도, 서비스 파일도, `commit()`도, `close()`도 없었다. 무엇이 이 일을 대신하고 있는지 JPA와 나란히 놓고 정리했다.

## 서비스와 리포지토리가 없어도 되는 이유

처음엔 "장고는 계층을 나눌 필요가 없다"고 생각했다. 반만 맞았다. 장고에도 리포지토리 역할은 있다. 모델 안에 이미 들어 있을 뿐이다.

두 ORM은 설계 방식이 다르다.

- **장고 ORM (Active Record)**: 모델 객체가 스스로 저장하고 삭제한다. [장고 설계 철학 문서](https://docs.djangoproject.com/en/6.1/misc/design-philosophies/#models)에도 이 패턴을 따른다고 적혀 있다.
- **JPA (Data Mapper)**: 엔티티는 데이터만 담는다. 저장은 `EntityManager`나 리포지토리가 맡는다.

코드로 보면 차이가 바로 보인다.

```java
// JPA: 리포지토리 인터페이스를 만들고 서비스에서 주입받는다
public interface PostRepository extends JpaRepository<Post, Long> {
    List<Post> findByStudyId(Long studyId);
}
```

```python
# 장고: 모델만 있으면 된다
posts = Post.objects.filter(study_id=study_id)
post.save()
post.delete()
```

`Post.objects`가 리포지토리 역할을 한다. 장고는 이것을 매니저라고 부르고 모든 모델에 자동으로 붙여 준다.

서비스 계층은 필수가 아니다. 간단한 로직은 뷰 함수에, 데이터와 관련된 로직은 모델 메서드에 둔다. 다만 프로젝트가 커지면 장고에서도 `services.py`를 따로 두는 경우가 있다. 금지된 게 아니라 처음부터 강제하지 않을 뿐이다.

## 같은 문제, 다른 처리

두 ORM이 공통으로 다뤄야 하는 문제를 표로 묶었다.

| 문제 | 장고 ORM | JPA (스프링) |
|---|---|---|
| 연결 열고 닫기 | 요청 단위로 장고가 관리 | 스프링이 커넥션 풀로 관리 |
| 커밋 | 기본이 쿼리마다 자동 커밋 | `@Transactional` 메서드가 끝날 때 커밋 |
| 여러 작업 묶기 | `transaction.atomic` | `@Transactional` |
| 수정 반영 | `save()`를 직접 호출 | 변경 감지로 자동 반영 |
| 양방향 관계 | `related_name`으로 반대쪽 자동 생성 | 양쪽에 매핑, `mappedBy`로 주인 지정 |
| N+1 | `select_related`, `prefetch_related` | fetch join, `@EntityGraph`, 배치 크기 설정 |

이 중 처음에 헷갈렸던 세 가지를 따로 적는다.

### 연결과 커밋

장고는 요청이 들어와 DB를 처음 쓸 때 연결을 열고, 요청이 끝나면 닫는다. 뷰에서 에러가 나도 정리는 실행된다. 내가 `finally`에 쓰던 일을 장고가 대신하는 셈이다. 연결을 잠깐 재사용하고 싶으면 `CONN_MAX_AGE`를 설정한다. [영속 연결 문서](https://docs.djangoproject.com/en/6.1/ref/databases/#persistent-connections)에 설명이 있다.

커밋도 따로 부르지 않는다. 장고는 기본이 자동 커밋이라 `save()`가 실행되는 순간 반영된다. 여러 작업을 하나로 묶어야 할 때만 `transaction.atomic`을 쓴다. 스프링의 `@Transactional`과 같은 자리다.

```python
from django.db import transaction

with transaction.atomic():
    post.save()
    comment.save()   # 여기서 실패하면 post.save()도 롤백
```

### 수정할 때 save()

여기가 가장 크게 다르다. JPA는 트랜잭션 안에서 엔티티 값만 바꿔도 끝날 때 UPDATE가 나간다. 영속성 컨텍스트가 변경을 추적하기 때문이다. 장고에는 이 기능이 없다.

```java
@Transactional
public void edit(Long id) {
    Post post = postRepository.findById(id).orElseThrow();
    post.setTitle("새 제목");   // save() 없이 반영
}
```

```python
post = Post.objects.get(pk=pk)
post.title = "새 제목"
post.save()   # 빠뜨리면 DB는 그대로
```

장고 방식은 명시적이라 읽기 쉽다. 대신 `save()`를 빠뜨리면 아무 일도 일어나지 않는다.

### 연관 관계

장고는 한쪽에만 `ForeignKey`를 적으면 반대쪽에서도 조회할 수 있다.

```python
study = models.ForeignKey(Study, on_delete=models.CASCADE, related_name="posts")
# study.posts.all()로 모임의 게시글 조회
```

JPA에서 양방향으로 쓰려면 양쪽 엔티티에 모두 매핑하고 `mappedBy`로 연관관계의 주인을 정해야 했다. 장고에는 주인이라는 개념이 없다.

## 장고 ORM의 강점과 단점

**강점**

- 모델 하나로 엔티티와 리포지토리가 해결된다. 파일 수가 적다.
- 마이그레이션과 관리자 페이지가 기본으로 들어 있다. 마이그레이션은 [이전 글]({{< relref "/posts/2026-12-22-django-migration-and-orm-db-switch.md" >}})에 정리했다.
- 연관 관계 설정이 단순하다.

**단점**

- 계층을 강제하지 않아서 로직이 뷰와 모델에 흩어지기 쉽다. 팀 규칙이 필요하다.
- 변경 감지가 없어 `save()`를 직접 챙겨야 한다.
- `filter(titel="...")`처럼 필드 이름을 틀려도 실행해 봐야 에러를 알 수 있다.

## JPA의 강점과 단점

**강점**

- 엔티티, 리포지토리, 서비스로 역할이 나뉜다. 여러 사람이 큰 프로젝트를 할 때 구조가 분명하다.
- 변경 감지와 1차 캐시 같은 기능이 있다.
- 자바 타입 덕분에 오류를 일찍 잡는다. QueryDSL을 쓰면 컴파일할 때 잡힌다.

**단점**

- 만들어야 할 파일과 설정이 많다.
- 영속성 컨텍스트, 지연 로딩, 연관관계의 주인처럼 배울 개념이 많다.

## 정리하며

한 줄로 줄이면 장고 ORM은 "모델 하나로 다 한다"이고, JPA는 "역할을 나누고 규칙대로 간다"이다. 그래서 장고 ORM은 빠르고 간단하게 만드는 데 강하고, JPA는 크고 오래가는 시스템에 강하다.

실제로 쓰는 곳을 찾아보니 이 성격과 맞아떨어졌다.

- **장고 ORM**: SNS인 인스타그램은 [2016년 기술 블로그](https://instagram-engineering.com/web-service-efficiency-at-instagram-with-python-4976d078e366)에서 사용자 5억 명 규모의 웹 서비스를 장고로 운영한다고 밝혔다. 댓글 서비스 Disqus도 [웹 트래픽 대부분을 장고로 처리한다](https://blog.disqus.com/scaling-django-to-8-billion-page-views)고 적었다.
- **JPA**: 배달 플랫폼 우아한형제들은 [JPA 엔티티 조회를 개선한 사례](https://techblog.woowahan.com/17221/)를, 핀테크 기업 카카오페이는 [JPA 트랜잭션 성능을 개선한 사례](https://tech.kakaopay.com/post/jpa-transactional-bri/)를 기술 블로그에 공유했다.

인스타그램처럼 큰 서비스도 장고로 돌아가는 걸 보면, 이 구분은 할 수 있다와 없다의 차이가 아니다. 기본 설계가 어느 쪽에 더 잘 맞느냐의 차이다.

어느 쪽이 낫다기보다 무엇을 대신해 주고 무엇을 내가 챙겨야 하는지가 다르다. 장고에서 내가 챙길 것은 수정 후 `save()`, 여러 작업을 묶을 때 `transaction.atomic`, 그리고 로직을 어디에 둘지 정하는 규칙이다.
