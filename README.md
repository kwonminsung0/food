# 🍽️ 맛집 리뷰 플랫폼

카카오 OAuth 로그인, Kakao Places API 기반 맛집 데이터 수집, 이미지·별점·태그를 포함한 리뷰 작성, 중첩 댓글, 좋아요/조회수의 Redis 실시간 집계까지 갖춘 맛집 리뷰 플랫폼

> **개발 기간**: 2026.01 ~ 2026.04

---

## 주요 기능

### 회원
- 이메일/비밀번호 회원가입 및 로그인
- **카카오 OAuth 소셜 로그인** — 신규 사용자 자동 가입 처리
- JWT 기반 인증 (Access Token 30분 / Refresh Token 7일)
- 프로필 수정, 비밀번호 변경, 회원 탈퇴

### 맛집
- **Kakao Places API**로 맛집 데이터 수집 및 저장 (관리자 전용 동기화)
- **Naver Image Search API**로 맛집 대표 이미지 자동 수집
- 맛집 목록 검색 및 카테고리별 탐색
- 맛집 상세 — Kakao Maps 지도, 리뷰 갤러리, 평점 분포 차트, 전화번호 조회

### 게시글 (리뷰)
- 맛집 선택 + 이미지 최대 10장 + 별점 + 태그로 리뷰 작성
- 페이지네이션 및 키워드 검색
- 조회수 실시간 집계 (Redis)
- 게시글 좋아요/취소 및 좋아요 수 실시간 집계 (Redis)

### 댓글
- 댓글 및 **대댓글(2단계 중첩)** 작성
- 댓글 좋아요/취소
- 소프트 삭제 (삭제된 댓글 표시 유지)

### 마이페이지
- 내가 쓴 게시글 / 내가 쓴 댓글
- 좋아요한 게시글 / 좋아요한 댓글

### 관리자
- 회원 · 게시글 · 댓글 통합 관리 (목록 조회 및 삭제)
- Kakao Places API 맛집 데이터 동기화 트리거

---

## 기술 스택

### Backend
| 분류 | 기술 |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 3.3.7 |
| ORM | Spring Data JPA (Hibernate) |
| Security | Spring Security + JWT (jjwt 0.12) |
| Database | MySQL (prod/dev), H2 (test) |
| Cache / Session | Redis (Spring Data Redis) |
| Storage | AWS S3 (Spring Cloud AWS 3.1) |
| 외부 API | Kakao Places, Kakao OAuth, Naver Image Search |
| 빌드 | Gradle |
| 문서화 | Swagger (springdoc-openapi 2.3) |

### Frontend
| 분류 | 기술 |
|---|---|
| Language | Vanilla JavaScript (ES Modules) |
| UI | Bootstrap 5.3, Bootstrap Icons |
| 지도 | Kakao Maps JS SDK |

### 인프라
| 분류 | 기술 |
|---|---|
| 서버 | AWS EC2 |
| 이미지 스토리지 | AWS S3 |
| CDN | AWS CloudFront |

---

## 시스템 아키텍처

```
[Browser]
    │
    ├── CloudFront (프론트엔드 정적 파일)
    │       │
    │       └── S3 (HTML / CSS / JS)
    │
    └── EC2 (Spring Boot API 서버)
            ├── MySQL (회원, 게시글, 댓글, 맛집 데이터)
            ├── Redis (Refresh Token / 조회수·좋아요 카운터 / Spring Cache)
            └── S3  (게시글 이미지 / 프로필 이미지 / 맛집 이미지)
```

---

## 주요 구현

### Redis 3-way 활용
| 용도 | 키 패턴 | 설명 |
|---|---|---|
| Refresh Token 저장 | `refresh:token:{memberId}` | TTL = 7일, 로그아웃 시 즉시 삭제 |
| 조회수 실시간 집계 | `view:count:{postId}` | 요청마다 INCR, DB 미스 시 DB 값으로 초기화 |
| 좋아요 수 실시간 집계 | `like:count:{postId}` | 좋아요/취소 시 INCR/DECR |
| Spring Cache | `posts`, `restaurants-*` | 게시글·맛집 목록 10분 TTL 캐싱 |

`PageImpl`은 Jackson 역직렬화가 불가능하여 `CachedPage<T>` 래퍼 클래스를 직접 구현해 Redis 캐싱에 사용했습니다.

### Kakao OAuth 로그인 흐름
```
프론트엔드 → 카카오 인가코드 요청
         ← 인가코드 (redirect_uri로 전달)
         → POST /api/oauth/kakao?code=...
                ↓
           카카오 액세스 토큰 발급
                ↓
           카카오 사용자 정보 조회 (이메일, 닉네임)
                ↓
           DB 조회 → 없으면 자동 회원 가입
                ↓
           JWT (Access + Refresh) 발급 → 응답
```

### 파일 저장 전략
`FileStorage` 인터페이스로 S3(`FileStorageService`)와 로컬(`LocalFileStorage`) 구현을 분리했습니다.  
Naver Image Search로 다운로드한 이미지는 `saveRestaurantImage(byte[], fileName)`으로 S3 `restaurant/` 경로에 저장됩니다.

### 보안
- 소유자 검증: `entity.isWriter(memberId)` 헬퍼 메서드로 일관되게 처리
- 관리자 우회: `!entity.isWriter(memberId) && !requester.isAdmin()` 패턴
- `@AuthenticationPrincipal Long memberId` — JWT 필터에서 raw `Long`을 Principal로 설정

---

## 실행 방법

### 사전 요구 사항
- Java 17
- MySQL
- Redis (`localhost:6379`)
- `application-secret.yml` (DB 자격증명, JWT 시크릿, S3, Kakao/Naver API 키)

### 빌드 및 실행
```bash
# 빌드
./gradlew build

# 개발 서버 실행 (기본 dev 프로파일)
./gradlew bootRun

# 테스트
./gradlew test

# 단일 테스트 실행
./gradlew test --tests "project.food.domain.post.repository.PostRepositoryTest"
```

### API 문서
서버 실행 후 [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html) 접속
