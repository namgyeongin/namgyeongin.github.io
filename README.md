# namgyeongin.github.io

Hugo + PaperMod로 만든 기술 블로그 → https://namgyeongin.github.io

## 구성

| 항목 | 내용 |
|---|---|
| 생성기 | Hugo 0.172.2 (워크플로에 버전 고정) |
| 테마 | PaperMod (`themes/PaperMod`에 포함, 2026-10-25 커밋 `1181196`) |
| 배포 | GitHub Actions → GitHub Pages (`.github/workflows/hugo.yml`) |
| 글 위치 | `content/posts/YYYY-MM-DD-<slug>.md` |

## 기능

- 관련 글 추천(시리즈 > 태그 > 카테고리 가중치), 시리즈 목차, 이전/다음 글
- 블로그 내 검색, 태그·시리즈·아카이브 페이지, RSS, 사이트맵
- 라이트/다크 모드, 코드 복사 버튼, 목차
- 없는 글로 내부 링크(`relref`)를 걸면 빌드 실패 → 깨진 링크가 배포되지 않음
- 미래 날짜 글은 예약 발행 (매일 06:00 KST 재빌드)

## 로컬 실행

```bash
hugo server -D                          # http://localhost:1313
hugo new content posts/2026-12-20-my-post.md
```
