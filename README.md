# claudeMD

Argos Identity NestJS 백엔드 프로젝트를 위한 **개발 가이드 및 코딩 표준** 저장소입니다.

AI 코딩 어시스턴트(Claude 등)가 일관된 코드를 생성하도록 `CLAUDE.md` 파일에 프로젝트 전반의 규칙과 패턴을 정의합니다.

## 목적

- NestJS 프로젝트의 **코딩 컨벤션 통일**
- AI 어시스턴트에게 **프로젝트 맥락 제공** (CLAUDE.md 참조)
- 신규 개발자 **온보딩 가이드**로 활용

## 프로젝트 구조

```
claudeMD/
├── README.md
└── nestjs-project-claude-md/
    └── CLAUDE.md          # NestJS 개발 가이드 (1,783 lines)
```

## 가이드 목차

`CLAUDE.md`에 포함된 15개 섹션:

| # | 섹션 | 주요 내용 |
|---|------|-----------|
| 1 | Package Manager | 패키지 매니저 일관성 (yarn/pnpm/npm) |
| 2 | Project Structure | 파일 크기 규칙, TRD 참조 |
| 3 | Code Conventions | 네이밍 규칙 (kebab-case, camelCase) |
| 4 | REST API Design | URL 설계, HTTP 메서드, 응답 형식, 페이지네이션 |
| 5 | Module Architecture | Feature Module / Global Module 패턴 |
| 6 | Configuration & Environment | 환경 변수 관리, ConfigModule 설정 |
| 7 | Security | DTO 검증, 인증/인가, CORS, Rate Limiting |
| 8 | Error Handling | 에러 응답 표준, 글로벌 예외 필터 |
| 9 | Logging | 구조화된 로깅, 로그 레벨 관리 |
| 10 | Database (Prisma) | Prisma 스키마, 마이그레이션, 쿼리 최적화 |
| 11 | Caching | 캐싱 전략 및 구현 |
| 12 | Testing | 단위/통합/E2E 테스트 가이드 |
| 13 | AI Integration | AI-First 텍스트 처리, API 연동 패턴 |
| 14 | Git Workflow | 브랜치 전략, 커밋 메시지 규칙 |
| 15 | Code Formatter | ESLint, Prettier 설정 |

## 기술 스택

| 영역 | 기술 |
|------|------|
| Framework | NestJS |
| Language | TypeScript |
| ORM | Prisma |
| API | REST |
| Testing | Jest, Supertest |
| AI | AWS Bedrock, Gemini |

## 사용 방법

1. 새 NestJS 프로젝트 루트에 `CLAUDE.md` 파일을 복사합니다.
2. 프로젝트에 맞게 내용을 수정합니다 (프로젝트 구조, API 기본 URL 등).
3. AI 어시스턴트가 `CLAUDE.md`를 참조하여 프로젝트 규칙에 맞는 코드를 생성합니다.

## 관련 문서

각 프로젝트에서 `CLAUDE.md`와 함께 참조해야 하는 문서:

| 문서 | 경로 | 용도 |
|------|------|------|
| PRD | `docs/prd/prd.md` | 제품 요구사항 |
| TRD | `docs/trd/trd.md` | 기술 요구사항, 디렉토리 구조 |
| API 명세 | `docs/api/*.md` | API 구현 명세 |
| Schema | `prisma/schema.prisma` | DB 스키마 |
