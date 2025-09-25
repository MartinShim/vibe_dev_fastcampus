# RealWorld (Conduit) - Product Requirements Document

## 1. 프로젝트 개요

### 1.1 프로젝트명
**Conduit** - RealWorld 구현체

### 1.2 프로젝트 목표
Medium.com과 동일한 기능을 제공하는 소셜 블로깅 플랫폼 구현

### 1.3 프로젝트 특징
- "The mother of all demo apps" - 실제 애플리케이션 수준의 데모
- 프론트엔드와 백엔드를 자유롭게 조합 가능 (동일한 API 스펙 준수)
- Bootstrap 4 테마 사용으로 일관된 UI/UX 제공
- 단순한 TODO 앱을 넘어선 실제 서비스 수준의 복잡성

## 2. 핵심 기능 요구사항

### 2.1 사용자 인증 (Authentication)
- 회원가입 (Sign up)
- 로그인 (Sign in)
- 로그아웃 (Sign out)
- JWT 토큰 기반 인증

### 2.2 사용자 프로필 (User Profile)
- 프로필 조회
- 프로필 편집
- 사용자별 작성 글 목록
- 팔로우/언팔로우 기능

### 2.3 글 작성 및 관리 (Article Management)
- 글 작성 (Create Article)
- 글 편집 (Edit Article)
- 글 삭제 (Delete Article)
- 글 조회 (View Article)
- 마크다운 지원

### 2.4 피드 및 글 목록 (Feed & Listing)
- 개인 피드 (팔로우한 사용자의 글)
- 전체 글 목록 (Global Feed)
- 태그별 글 필터링
- 페이지네이션

### 2.5 댓글 시스템 (Comments)
- 댓글 작성
- 댓글 삭제
- 댓글 목록 조회

### 2.6 좋아요 시스템 (Favorites)
- 글 좋아요/좋아요 취소
- 좋아요한 글 목록

### 2.7 태그 시스템 (Tags)
- 글에 태그 추가
- 인기 태그 목록
- 태그별 글 필터링

## 3. 페이지 구성

### 3.1 메인 페이지 (Home)
- 글로벌 피드 / 개인 피드 탭
- 인기 태그 사이드바
- 페이지네이션

### 3.2 로그인/회원가입 페이지
- 로그인 폼
- 회원가입 폼

### 3.3 글 상세 페이지 (Article Detail)
- 글 내용 표시 (마크다운 렌더링)
- 작성자 정보
- 좋아요 버튼
- 댓글 섹션

### 3.4 글 작성/편집 페이지
- 제목 입력
- 내용 입력 (마크다운)
- 태그 입력
- 미리보기 기능

### 3.5 프로필 페이지
- 사용자 정보
- 작성한 글 목록
- 좋아요한 글 목록
- 팔로우 버튼

### 3.6 설정 페이지 (Settings)
- 프로필 정보 수정
- 비밀번호 변경

## 4. API 스펙 요구사항

### 4.1 베이스 URL
```
https://api.realworld.io/api
```

### 4.2 인증
- JWT 토큰을 Authorization 헤더에 포함
- `Authorization: Token jwt.token.here`

### 4.3 주요 엔드포인트

#### 인증 관련
- `POST /users/login` - 로그인
- `POST /users` - 회원가입
- `GET /user` - 현재 사용자 정보 조회
- `PUT /user` - 사용자 정보 수정

#### 프로필 관련
- `GET /profiles/:username` - 프로필 조회
- `POST /profiles/:username/follow` - 팔로우
- `DELETE /profiles/:username/follow` - 언팔로우

#### 글 관련
- `GET /articles` - 글 목록 조회
- `GET /articles/feed` - 개인 피드
- `GET /articles/:slug` - 특정 글 조회
- `POST /articles` - 글 작성
- `PUT /articles/:slug` - 글 수정
- `DELETE /articles/:slug` - 글 삭제
- `POST /articles/:slug/favorite` - 좋아요
- `DELETE /articles/:slug/favorite` - 좋아요 취소

#### 댓글 관련
- `GET /articles/:slug/comments` - 댓글 목록
- `POST /articles/:slug/comments` - 댓글 작성
- `DELETE /articles/:slug/comments/:id` - 댓글 삭제

#### 태그 관련
- `GET /tags` - 태그 목록 조회

## 5. 데이터 모델

### 5.1 User (사용자)
```json
{
  "email": "string",
  "username": "string",
  "bio": "string",
  "image": "string"
}
```

### 5.2 Article (글)
```json
{
  "slug": "string",
  "title": "string",
  "description": "string",
  "body": "string",
  "tagList": ["string"],
  "createdAt": "datetime",
  "updatedAt": "datetime",
  "favorited": "boolean",
  "favoritesCount": "integer",
  "author": "Profile"
}
```

### 5.3 Comment (댓글)
```json
{
  "id": "integer",
  "body": "string",
  "createdAt": "datetime",
  "updatedAt": "datetime",
  "author": "Profile"
}
```

### 5.4 Profile (프로필)
```json
{
  "username": "string",
  "bio": "string",
  "image": "string",
  "following": "boolean"
}
```

## 6. 기술 스택 및 요구사항

### 6.1 기술 스택 선정
에이젠틱 코딩에 최적화된 기술 스택 (Agentic Coding 가이드라인 준수)

#### 6.1.1 백엔드
- **언어**: Go
  - 명시적 컨텍스트 시스템으로 에이전트 친화적
  - 간단한 테스트 캐싱 및 구조적 인터페이스
  - 낮은 생태계 변동성으로 안정성 확보
- **데이터베이스**: SQLite
  - 파일 기반으로 간단한 배포 및 개발 환경 구성
  - 직접 SQL 사용 (ORM 대신)
  - 명확하고 빠른 도구 응답을 위함
  - 에이전트가 쉽게 이해하고 수정 가능한 쿼리

#### 6.1.2 프론트엔드
- **프레임워크**: React
- **라우터**: Tanstack의 파일 기반 라우터
- **스타일링**: shadcn/ui + Tailwind CSS
  - shadcn/ui로 일관된 디자인 시스템 및 재사용 가능한 컴포넌트
  - Tailwind CSS로 유틸리티 기반 스타일링
  - 에이전트가 쉽게 수정할 수 있는 유틸리티 클래스
- **빌드 도구**: Vite
  - 빠른 개발 서버 및 빌드 성능

#### 6.1.3 개발 도구
- **프로세스 관리**: 커스텀 Makefile, forked shoreman
- **브라우저 자동화**: Playwright-MCP
- **AI 코딩 어시스턴트**: Claude Code
- **에이전트 확장**: MCP (Multi-Container Protocol)

### 6.2 에이전트 친화적 설계 원칙
- **단순하고 안정적인 생태계** 우선 선택
- **빠르고 명확한 도구 응답** 최적화
- **쉬운 병렬화 및 리팩토링** 지원
- **컨텍스트 인식 로깅** 구현

### 6.3 UI/UX 요구사항
- shadcn/ui + Tailwind CSS 기반 컴포넌트 시스템
- 반응형 웹 디자인
- 일관된 사용자 경험
- RealWorld 표준 디자인 준수
- 접근성(a11y) 고려된 컴포넌트 사용

### 6.4 보안 요구사항
- JWT 토큰 기반 인증
- CORS 설정
- XSS 방지
- 입력값 검증
- SQL 인젝션 방지 (Prepared Statement 사용)

### 6.5 성능 요구사항
- 페이지네이션으로 성능 최적화
- 이미지 최적화
- API 응답 캐싱
- Go의 동시성을 활용한 효율적인 요청 처리

## 7. 사용자 스토리

### 7.1 비회원 사용자
- 글 목록을 조회할 수 있다
- 특정 글의 상세 내용을 볼 수 있다
- 회원가입을 할 수 있다
- 로그인을 할 수 있다

### 7.2 회원 사용자
- 글을 작성할 수 있다
- 내 글을 수정/삭제할 수 있다
- 다른 사용자를 팔로우할 수 있다
- 글에 좋아요를 누를 수 있다
- 댓글을 작성할 수 있다
- 개인 피드를 볼 수 있다
- 프로필을 수정할 수 있다

## 8. 제약사항

### 8.1 API 제약사항 (2021년 이후)
- 로그아웃된 사용자는 데모 계정의 콘텐츠만 볼 수 있음
- 로그인된 사용자는 본인 콘텐츠와 데모 계정 콘텐츠만 볼 수 있음
- 공개 호스팅 API는 프론트엔드 애플리케이션에서만 사용 가능

### 8.2 개발 제약사항
- RealWorld API 스펙을 정확히 준수해야 함
- Bootstrap 4 테마를 사용해야 함
- 기존 구현체들과 동일한 사용자 경험 제공

## 9. 배포 및 운영

### 9.1 개발 환경
- 로컬 백엔드 API 서버 구동
- GitHub: https://github.com/gothinkster/node-express-prisma-v1-official-app

### 9.2 프로덕션 환경
- Heroku 배포 지원
- 공개 API 엔드포인트: https://api.realworld.build/api

## 10. 성공 지표

### 10.1 기능적 지표
- 모든 핵심 기능 정상 동작
- RealWorld API 스펙 100% 준수
- 기존 구현체와 동일한 사용자 경험

### 10.2 기술적 지표
- 코드 품질 및 유지보수성
- 성능 최적화
- 보안 요구사항 충족