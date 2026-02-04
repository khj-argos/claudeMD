# NestJS Project Development Guide

## Table of Contents

- [1. Package Manager](#1-package-manager)
- [2. Project Structure](#2-project-structure)
- [3. Code Conventions](#3-code-conventions)
- [4. REST API Design](#4-rest-api-design)
- [5. Module Architecture](#5-module-architecture)
- [6. Configuration & Environment](#6-configuration--environment)
- [7. Security](#7-security)
- [8. Error Handling](#8-error-handling)
- [9. Logging](#9-logging)
- [10. Database (Prisma)](#10-database-prisma)
- [11. Caching](#11-caching)
- [12. Testing](#12-testing)
- [13. AI Integration](#13-ai-integration)
- [14. Git Workflow](#14-git-workflow)
- [15. Code Formatter](#15-code-formatter)

---

### 필수 참조 문서
| 문서 | 경로 | 용도 |
|------|------|------|
| **API 명세** | `docs/api/*.md` | API 구현 명세 |
| **PRD** | `docs/prd/prd.md` | 제품 요구사항 |
| **TRD** | `docs/trd/trd.md` | 기술 요구사항 |
| **Schema** | `prisma/schema.prisma` | DB 스키마 |

---

## AI Assistant Guidelines

1. **Plan Before Code**: Before writing any code, describe your approach and wait for approval. Always ask clarifying questions before writing any code if requirements are ambiguous.

2. **Limit Scope**: If a task requires changes to more than 3 files, stop and break it into smaller tasks first.

3. **Identify Risks**: After writing code, list what could break and suggest tests to cover it.

4. **Bug Fix with Tests**: When there's a bug, start by writing a test that reproduces it, then fix it until the test passes.

5. **Learn from Corrections**: Every time I correct you, add a new rule to the CLAUDE.md file so it never happens again.

---

## 1. Package Manager

**CRITICAL: Always use the same package manager consistently**

- Check for `yarn.lock` → use `yarn`
- Check for `pnpm-lock.yaml` → use `pnpm`
- Check for `package-lock.json` → use `npm`
- **NEVER mix** package managers in the same project

---

## 2. Project Structure

> **프로젝트별 구조는 `TRD.md` 파일을 참조하세요.**
>
> 각 프로젝트의 디렉토리 구조, 모듈 구성, 주요 파일 위치는 해당 프로젝트의 `TRD.md` (Technical Requirements Document)에 정의되어 있습니다.

### File Size Rules

- Keep files under **500 lines**
- One file = one responsibility
- Extract when growing beyond 500 lines

---

## 3. Code Conventions

### Naming Principles

- `kebab-case`
  - URL Path
  - 폴더명 (Folder names)
- `camelCase`
  - Request & Response Parameter
  - 변수명, 함수명 (Variable names, function names)
  - DB 필드 → snake_case가 권장되지만, 이미 대부분의 필드가 camelCase이므로 기조 유지

### SOLID 원칙

1. **Single Responsibility Principle (단일 책임 원칙)**
   - 클래스는 하나의 책임만 가져야 하며, 변경 사유도 하나여야 한다.

2. **Open/Closed Principle (개방-폐쇄 원칙)**
   - 확장에는 열려 있고, 수정에는 닫혀 있어야 한다.

3. **Liskov Substitution Principle (리스코프 치환 원칙)**
   - 자식 클래스는 부모 클래스를 대체할 수 있어야 한다.

4. **Interface Segregation Principle (인터페이스 분리 원칙)**
   - 불필요한 인터페이스를 강요하지 말 것. 클라이언트에 맞게 인터페이스를 분리해야 한다.

5. **Dependency Inversion Principle (구현 말고 추상에 의존)**
   - 구현(구체 클래스)에 의존하지 말고, 인터페이스/추상에 의존하라.

---

## 4. REST API Design

> **범위**: 이 문서는 REST API를 제공하는 모든 프로젝트에 적용 가능합니다.
>
> **내용**: RESTful 원칙, HTTP 메서드, 상태 코드, URL 설계, 응답 형식
>
> **핵심**: 일관된 REST API 설계 및 응답 표준

### 4.1 Basic Principles

#### RESTful Principles

- **무상태성(Stateless)**: 각 요청은 독립적이며 완전한 정보 포함
- **리소스 중심**: URL은 리소스를 나타내며, HTTP 메서드로 행위 표현
- **일관성**: 전체 API에서 동일한 규칙과 패턴 사용
- **계층 구조**: 리소스 간의 관계를 URL 구조로 표현

### 4.2 URL Design Rules

#### Basic Structure

`https://rest-api.argosidentity.com/v4/{resource}/{id}/{sub-resource}`

#### Naming Rules

- **소문자 사용**: `/users` (O), `/Users` (X)
- **하이픈 사용**: `/user-profiles` (O), `/user_profiles` (X)
- **복수형 사용**: `/users` (O), `/user` (X)
- **동사 사용 금지**: `/users` (O), `/getUsers` (X)

#### Resource Structure Examples

```
GET    /users                 # 사용자 목록 조회
GET    /users/123             # 특정 사용자 조회
POST   /users                 # 사용자 생성
PUT    /users/123             # 사용자 전체 수정
PATCH  /users/123             # 사용자 부분 수정
DELETE /users/123             # 사용자 삭제

GET    /users/123/orders      # 특정 사용자의 주문 목록
GET    /users/123/orders/456  # 특정 사용자의 특정 주문
```

### 4.3 Hybrid Pattern (Nested for List, Flat for Single)

부모-자식 관계가 있는 리소스의 경우, **하이브리드 패턴**을 적용합니다:

| 작업          | URL 패턴                          | 설명                        |
| ------------- | --------------------------------- | --------------------------- |
| **목록 조회** | `/{parent}/{parentId}/{children}` | 부모 컨텍스트 필수 (Nested) |
| **단일 조회** | `/{children}/{childId}`           | 직접 접근 (Flat)            |
| **생성**      | `/{parent}/{parentId}/{children}` | 부모 컨텍스트 필수 (Nested) |
| **수정/삭제** | `/{children}/{childId}`           | 직접 접근 (Flat)            |

#### Example: Profile → Analysis Relationship

```
# 목록 조회 (Nested) - 부모 컨텍스트로 범위 제한
GET    /profiles/:profileId/analyses       # 프로파일의 분석 목록

# 단일 조회/수정/삭제 (Flat) - ID로 직접 접근
GET    /analyses/:analysisId               # 분석 상세 조회
DELETE /analyses/:analysisId               # 분석 삭제
GET    /analyses/:analysisId/report        # 분석 리포트 다운로드

# 생성 - Analyses 도메인에서 처리
POST   /analyses/:profileId/analyze        # 새 분석 요청
```

#### Pattern Benefits

1. **컨텍스트 명확성**: 목록 조회 시 "누구의" 데이터인지 URL만으로 파악 가능
2. **권한 검증 용이**: Nested URL에서 부모 리소스 접근 권한을 먼저 검증
3. **URL 효율성**: 단일 리소스는 globally unique ID로 직접 접근하여 URL 단순화
4. **API 일관성**: 모든 리소스에 동일한 패턴 적용으로 예측 가능한 API 구조

### 4.4 HTTP Methods

#### Method Usage

| 메서드 | 용도         | 멱등성 | 안전성 | 본문 |
| ------ | ------------ | ------ | ------ | ---- |
| GET    | 조회         | O      | O      | X    |
| POST   | 생성, action | X      | X      | O    |
| PUT    | 전체 수정    | O      | X      | O    |
| PATCH  | 부분 수정    | X      | X      | O    |
| DELETE | 삭제         | O      | X      | X    |

#### Usage Rules

- **GET**: 절대 데이터 변경 없음, 캐시 가능
- **POST**: 새 리소스 생성, 매번 다른 결과 가능
- **PUT**: 리소스 전체 교체, 없으면 생성
- **PATCH**: 일부 필드만 수정
- **DELETE**: 리소스 삭제, 여러 번 호출해도 같은 결과

### 4.5 Status Codes

#### Success Responses (2xx)

- **200 OK**: 요청 성공 (GET, PUT, PATCH)
- **201 Created**: 생성 성공 (POST)
- **202 Accepted**: 요청 접수, 비동기 처리 예정
- **204 No Content**: 성공했지만 응답 본문 없음 (DELETE)

#### Redirection (3xx)

- **301 Moved Permanently**: 영구 이동
- **302 Found**: 임시 이동
- **304 Not Modified**: 캐시된 데이터 사용

#### Client Errors (4xx)

- **400 Bad Request**: 잘못된 요청
- **401 Unauthorized**: 인증 필요
- **403 Forbidden**: 권한 없음
- **404 Not Found**: 리소스 없음
- **405 Method Not Allowed**: 허용되지 않은 메서드
- **409 Conflict**: 충돌 (중복 등)
- **422 Unprocessable Entity**: 유효성 검증 실패
- **429 Too Many Requests**: 요청 제한 초과

#### Server Errors (5xx)

- **500 Internal Server Error**: 서버 내부 오류
- **502 Bad Gateway**: 게이트웨이 오류
- **503 Service Unavailable**: 서비스 일시 중단
- **504 Gateway Timeout**: 게이트웨이 시간 초과

### 4.6 Request/Response Format

#### Request Headers

**Common Headers**

```bash
Content-Type: application/json
Accept: application/json
```

**Authentication Headers (Dual Auth)**

| 헤더         | 타입   | 용도       | 설명                              |
| ------------ | ------ | ---------- | --------------------------------- |
| Content-Type | string | 공통       | 요청 본문 형식 (application/json) |
| Accept       | string | 공통       | 응답 형식 (application/json)      |
| token        | string | Dashboard  | JWT 토큰 (Login API에서 발급)     |
| x-api-key    | string | 고객사 API | Project API Key (UUID)            |

**Dashboard API Request Example**

```http
GET /v1/projects HTTP/1.1
Host: api.argosidentity.com
Content-Type: application/json
token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Customer API Request Example**

```http
POST /v1/analyses/pf_abc123/analyze HTTP/1.1
Host: api.argosidentity.com
Content-Type: application/json
x-api-key: pk_live_550e8400-e29b-41d4-a716-446655440000
```

#### Response Headers

**All responses include**

```bash
X-Trace-Id: 018dc974-5e39-7370-a683-1234567890ab  # UUID v7 형식
Content-Type: application/json
```

#### Response Body Format

**GET Response (Single Object)**

```json
{
  "id": 123,
  "name": "John Doe",
  "email": "john@example.com"
}
```

**GET Response (List)**

```json
{
  "count": 123,
  "nextCursor": "dXNlcjpVMDYxTkZUVDI",
  "items": [
    { "id": 1, "name": "Item 1" },
    { "id": 2, "name": "Item 2" }
  ]
}
```

**POST PATCH DELETE PUT Response**

```json
{
  "id": 123
}
```

**Error Response**

```json
{
  "code": "INVALID_REQUEST",
  "message": "Invalid email format"
}
```

> **중요**: `traceId`는 응답 본문이 아닌 `X-Trace-Id` 헤더로 전달됩니다.

### 4.7 Filtering, Sorting, Pagination

- array는 querystring에서 comma로 구분하여 표현하여 전달합니다.
- object는 querystring에 전달하지 않습니다. userName, userId 처럼 flat한 형태로 전달합니다.

#### Filtering

```
GET /users?status=active&role=admin
GET /users?startDate=2024-01-01&endDate=2024-12-31
```

#### Sorting

```
GET /users?sort=createdAt&order=asc
```

#### Pagination

```
# Offset 기반
GET /users?page=2&limit=20

# Cursor 기반
GET /users?cursor=eyJpZCI6MTAwfQ&limit=20
```

#### Field Selection

```
GET /users?fields=id,name,email
GET /users?exclude=password,sensitiveData
```

### 4.8 Controller Structure

```typescript
// modules/policies/policies.controller.ts
import {
  Controller,
  Get,
  Post,
  Put,
  Delete,
  Body,
  Param,
  Query,
  HttpCode,
  HttpStatus,
} from '@nestjs/common';
import { PoliciesService } from './policies.service';
import { CreatePolicyDto } from './dto/create-policy.dto';
import { UpdatePolicyDto } from './dto/update-policy.dto';
import { PaginationDto } from '../../common/dto/pagination.dto';

@Controller('api/v1/policies')
export class PoliciesController {
  constructor(private readonly policiesService: PoliciesService) {}

  @Post()
  @HttpCode(HttpStatus.CREATED)
  async create(@Body() createPolicyDto: CreatePolicyDto) {
    const item = await this.policiesService.create(createPolicyDto);
    return { traceId: crypto.randomUUID(), item };
  }

  @Get()
  async findAll(@Query() pagination: PaginationDto) {
    const { items, count, nextCursor } = await this.policiesService.findAll(pagination);
    return { traceId: crypto.randomUUID(), count, nextCursor, items };
  }

  @Get(':id')
  async findOne(@Param('id') id: string) {
    const item = await this.policiesService.findById(id);
    return { traceId: crypto.randomUUID(), item };
  }

  @Put(':id')
  async update(@Param('id') id: string, @Body() updatePolicyDto: UpdatePolicyDto) {
    const item = await this.policiesService.update(id, updatePolicyDto);
    return { traceId: crypto.randomUUID(), item };
  }

  @Delete(':id')
  @HttpCode(HttpStatus.NO_CONTENT)
  async remove(@Param('id') id: string) {
    await this.policiesService.remove(id);
  }
}
```

### 4.9 Response Interceptor

```typescript
// common/interceptors/transform.interceptor.ts
import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler,
} from '@nestjs/common';
import { Observable } from 'rxjs';
import { map } from 'rxjs/operators';

export interface Response<T> {
  traceId: string;
  item?: T;
  items?: T[];
  count?: number;
  nextCursor?: string;
}

@Injectable()
export class TransformInterceptor<T> implements NestInterceptor<T, Response<T>> {
  intercept(context: ExecutionContext, next: CallHandler): Observable<Response<T>> {
    const request = context.switchToHttp().getRequest();
    const traceId = request.headers['x-trace-id'] || crypto.randomUUID();

    return next.handle().pipe(
      map((data) => ({
        traceId,
        ...data,
      })),
    );
  }
}
```

---

## 5. Module Architecture

### Feature Module Pattern

```typescript
// modules/policies/policies.module.ts
import { Module } from '@nestjs/common';
import { PoliciesController } from './policies.controller';
import { PoliciesService } from './policies.service';
import { PoliciesRepository } from './policies.repository';
import { PrismaModule } from '../../prisma/prisma.module';

@Module({
  imports: [PrismaModule],
  controllers: [PoliciesController],
  providers: [PoliciesService, PoliciesRepository],
  exports: [PoliciesService], // Export if needed by other modules
})
export class PoliciesModule {}
```

### Global Module Pattern

```typescript
// core/core.module.ts
import { Global, Module } from '@nestjs/common';
import { RagConnectorService } from './rag/rag-connector.service';
import { BedrockClientService } from './bedrock/bedrock-client.service';

@Global()
@Module({
  providers: [RagConnectorService, BedrockClientService],
  exports: [RagConnectorService, BedrockClientService],
})
export class CoreModule {}
```

---

## 6. Configuration & Environment

### Configuration Validation with Class-Validator

```typescript
// config/validation.ts
import { plainToInstance } from 'class-transformer';
import {
  IsEnum,
  IsNumber,
  IsString,
  Min,
  Max,
  MinLength,
  validateSync,
} from 'class-validator';

enum Environment {
  Development = 'development',
  Test = 'test',
  Production = 'production',
}

class EnvironmentVariables {
  @IsEnum(Environment)
  NODE_ENV: Environment;

  @IsNumber()
  @Min(0)
  @Max(65535)
  PORT: number;

  @IsString()
  DATABASE_URL: string;

  @IsString()
  REDIS_URL: string;

  @IsString()
  @MinLength(32)
  JWT_SECRET: string;

  @IsString()
  AWS_ACCESS_KEY_ID: string;

  @IsString()
  AWS_SECRET_ACCESS_KEY: string;

  @IsString()
  GEMINI_API_KEY: string;
}

export function validate(config: Record<string, unknown>) {
  const validatedConfig = plainToInstance(EnvironmentVariables, config, {
    enableImplicitConversion: true,
  });

  const errors = validateSync(validatedConfig, {
    skipMissingProperties: false,
  });

  if (errors.length > 0) {
    throw new Error(`Config validation error: ${errors.toString()}`);
  }

  return validatedConfig;
}
```

### Configuration Module Setup

```typescript
// config/config.module.ts
import { Module } from '@nestjs/common';
import { ConfigModule as NestConfigModule } from '@nestjs/config';
import { validate } from './validation';
import databaseConfig from './database.config';
import redisConfig from './redis.config';

@Module({
  imports: [
    NestConfigModule.forRoot({
      isGlobal: true,
      validate,
      load: [databaseConfig, redisConfig],
      cache: true, // Enable caching for performance
    }),
  ],
})
export class ConfigModule {}
```

### Security Rules

- **NEVER commit `.env` files** - add to `.gitignore`
- Provide `.env.example` with empty values
- Validate ALL required variables on startup
- Use `@nestjs/config` for type-safe configuration

---

## 7. Security

### Input Validation with DTOs

```typescript
// modules/policies/dto/create-policy.dto.ts
import { IsString, IsNotEmpty, IsObject, ValidateNested } from 'class-validator';
import { Type } from 'class-transformer';

export class CreatePolicyDto {
  @IsString()
  @IsNotEmpty()
  name: string;

  @IsObject()
  @ValidateNested()
  @Type(() => PolicyDataDto)
  policyData: PolicyDataDto;

  @IsString()
  @IsNotEmpty()
  customerId: string;
}
```

### Global Validation Pipe

```typescript
// main.ts
import { ValidationPipe } from '@nestjs/common';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,           // Strip non-whitelisted properties
      forbidNonWhitelisted: true, // Throw error on non-whitelisted
      transform: true,           // Auto-transform payloads
      transformOptions: {
        enableImplicitConversion: true,
      },
    }),
  );

  await app.listen(process.env.PORT ?? 3000);
}
```

### Security Middleware Setup

```typescript
// main.ts
import helmet from 'helmet';
import { rateLimit } from 'express-rate-limit';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // Security headers
  app.use(helmet());

  // CORS
  app.enableCors({
    origin: process.env.ALLOWED_ORIGINS?.split(','),
    credentials: true,
  });

  // Rate limiting (15분당 100 요청)
  app.use(
    '/api/',
    rateLimit({
      windowMs: 15 * 60 * 1000,
      max: 100,
      message: { code: 'RATE_LIMIT_EXCEEDED', message: 'Too many requests' },
    }),
  );

  await app.listen(process.env.PORT ?? 3000);
}
```

### JWT Authentication Guard

```typescript
// modules/auth/guards/jwt-auth.guard.ts
import {
  Injectable,
  ExecutionContext,
  UnauthorizedException,
} from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';
import { Reflector } from '@nestjs/core';
import { IS_PUBLIC_KEY } from '../decorators/public.decorator';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {
  constructor(private reflector: Reflector) {
    super();
  }

  canActivate(context: ExecutionContext) {
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);

    if (isPublic) {
      return true;
    }

    return super.canActivate(context);
  }

  handleRequest(err: any, user: any) {
    if (err || !user) {
      throw err || new UnauthorizedException();
    }
    return user;
  }
}
```

### Public Route Decorator

```typescript
// modules/auth/decorators/public.decorator.ts
import { SetMetadata } from '@nestjs/common';

export const IS_PUBLIC_KEY = 'isPublic';
export const Public = () => SetMetadata(IS_PUBLIC_KEY, true);

// Usage in controller
@Public()
@Get('health')
health() {
  return { status: 'ok' };
}
```

---

## 8. Error Handling

### Custom Exception Filter

```typescript
// common/filters/http-exception.filter.ts
import {
  ExceptionFilter,
  Catch,
  ArgumentsHost,
  HttpException,
  HttpStatus,
  Logger,
} from '@nestjs/common';
import { Request, Response } from 'express';

@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  private readonly logger = new Logger(AllExceptionsFilter.name);

  catch(exception: unknown, host: ArgumentsHost): void {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getRequest<Request>();

    const status =
      exception instanceof HttpException
        ? exception.getStatus()
        : HttpStatus.INTERNAL_SERVER_ERROR;

    const message =
      exception instanceof HttpException
        ? exception.getResponse()
        : 'Internal server error';

    // Log error with context
    this.logger.error(
      `${request.method} ${request.url}`,
      exception instanceof Error ? exception.stack : exception,
    );

    // Don't expose internal errors in production
    const errorResponse = {
      traceId: request.headers['x-trace-id'] || crypto.randomUUID(),
      code: this.getErrorCode(exception),
      message:
        process.env.NODE_ENV === 'production' && status >= 500
          ? 'Internal server error'
          : typeof message === 'string'
            ? message
            : (message as any).message,
      timestamp: new Date().toISOString(),
      path: request.url,
    };

    response.status(status).json(errorResponse);
  }

  private getErrorCode(exception: unknown): string {
    if (exception instanceof HttpException) {
      const response = exception.getResponse();
      if (typeof response === 'object' && 'code' in response) {
        return (response as any).code;
      }
    }
    return 'INTERNAL_ERROR';
  }
}
```

### Custom Application Exception

```typescript
// common/exceptions/app.exception.ts
import { HttpException, HttpStatus } from '@nestjs/common';

export class AppException extends HttpException {
  constructor(
    public readonly code: string,
    message: string,
    status: HttpStatus = HttpStatus.BAD_REQUEST,
    public readonly details?: Record<string, any>[],
  ) {
    super({ code, message, details }, status);
  }
}

// Usage
throw new AppException(
  'VALIDATION_ERROR',
  'Invalid request data',
  HttpStatus.BAD_REQUEST,
  [{ field: 'email', message: 'Invalid email format' }],
);
```

### Global Filter Registration

```typescript
// main.ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { AllExceptionsFilter } from './common/filters/http-exception.filter';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalFilters(new AllExceptionsFilter());

  await app.listen(process.env.PORT ?? 3000);
}
bootstrap();
```

### Error Handling Rules

- ✅ Always use exception filters for consistent error responses
- ✅ Log errors with full context (stack traces, request info)
- ✅ Return structured error responses with trace IDs
- ❌ Never expose internal errors in production
- ❌ Never silent failures

---

## 9. Logging

### 9.1 Logging Architecture

본 문서는 로깅 정책을 정의합니다. Pino 기반의 LoggerService를 사용하여 구조화된 로깅을 구현하고 있으며, 환경별로 최적화된 출력 형식을 지원합니다.

```
┌─────────────────────────────────────────────────────────────┐
│                    NestJS Application                        │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────────────┐    ┌──────────────────────┐       │
│  │  HTTP Logging        │    │  Exception Filter    │       │
│  │  Interceptor         │    │  (Global)            │       │
│  └──────────┬───────────┘    └──────────┬───────────┘       │
│             │                            │                   │
│             v                            v                   │
│  ┌──────────────────────────────────────────────────┐       │
│  │         LoggerService (Pino Wrapper)             │       │
│  ├──────────────────────────────────────────────────┤       │
│  │ • 자동 Trace ID 주입                              │       │
│  │ • 환경별 출력 형식 (JSON/Pretty)                   │       │
│  │ • 민감 필드 자동 마스킹                            │       │
│  │ • 구조화된 메타데이터 지원                         │       │
│  └──────────────────────────────────────────────────┘       │
│             ^                                                │
│             │                                                │
│  ┌──────────┴──────────────────────────────────┐            │
│  │      RequestContextService                   │            │
│  │      (AsyncLocalStorage 기반 Trace ID)       │            │
│  └──────────────────────────────────────────────┘            │
└─────────────────────────────────────────────────────────────┘
```

### 9.2 File Locations

| 컴포넌트                 | 경로                                   |
| ------------------------ | -------------------------------------- |
| LoggerService            | `src/core/logger.service.ts`           |
| RequestContextService    | `src/core/request-context.service.ts`  |
| HTTP Logging Interceptor | `src/core/http-logging.interceptor.ts` |
| All Exceptions Filter    | `src/core/all-exceptions.filter.ts`    |
| Logging Config           | `src/config/logging.config.ts`         |
| Logging Types            | `src/shared/types/logging.type.ts`     |

### 9.3 Log Levels (3 Levels)

| 레벨      | 메서드    | 용도                        | 질문                       | 예시                        |
| --------- | --------- | --------------------------- | -------------------------- | --------------------------- |
| **ERROR** | `error()` | 시스템이 정상 동작하지 않음 | "지금 당장 조치해야 하나?" | DB 연결 실패, 외부 API 오류 |
| **WARN**  | `warn()`  | 비정상·위험 신호            | "곧 문제가 될 수 있나?"    | 인증 실패, 계정 잠금        |
| **INFO**  | `info()`  | 비즈니스 이벤트             | "이 일이 발생했는가?"      | 로그인 성공, 세션 생성      |
| **DEBUG** | `debug()` | 개발 환경 전용 디버깅 정보  | (DEV 전용)                 | 내부 상태, 중간 계산값      |

**제거된 레벨:**

- `TRACE` / `verbose()` - 운영에서 의미 없음
- `log()` - `info()`로 통합 (NestJS 호환을 위해 내부적으로 `info()` 호출)
- `perf()` - WARN/INFO 메타데이터로 흡수
- `event()` - `info()`로 통합

### 9.4 Environment-Specific Default Levels

```typescript
// 환경 변수: LOG_LEVEL
PROD: 'info'; // ERROR, WARN, INFO 출력 (DEBUG 무시)
DEV: 'debug'; // ERROR, WARN, INFO, DEBUG 출력
```

**주의:** `debug()` 메서드는 프로덕션 환경에서 자동으로 무시됩니다.

### 9.5 Log Level Usage Guide

**ERROR 사용 시점:**

- 시스템이 정상 동작하지 않는 경우
- 예외가 발생하여 요청이 실패한 경우
- 외부 서비스 연결 실패

**WARN 사용 시점:**

- 비즈니스 로직 위반 (인증 실패, 잘못된 입력)
- 잠재적 문제 신호 (계정 잠금, 레이트 리밋)
- 비정상적인 상황이지만 시스템은 계속 동작

**INFO 사용 시점:**

- 실제 비즈니스 이벤트 발생 (로그인 성공, 세션 생성, 비밀번호 변경)
- 중요한 상태 변경 (계정 생성, 계정 삭제)
- **주의:** 상태 로그(조회, 시도 시작 등)는 로깅하지 않음

### 9.6 Log Message Convention (Event-Centric)

**이벤트 로그 형식:**

```
[이벤트명] - [메타데이터]
```

**예시:**

```typescript
// ✅ 올바른 예: 비즈니스 이벤트 로깅
this.logger.info(`User login successful`, { email: dto.email, sessionId: session.sessionId });
this.logger.info(`Session created`, { email: data.email, sessionId });
this.logger.info(`Account lockout created`, { email, failureCount: 1 });

// ✅ 경고 로그
this.logger.warn(`Login failed: invalid credentials`, { email: dto.email });

// ✅ 오류 로그
this.logger.error(`Cognito error`, error, { email: dto.email });
```

### 9.7 Sensitive Information Masking

#### Auto-Masked Fields

```typescript
const REDACTED_FIELDS = [
  'http.request.body.password',
  'http.request.headers.authorization',
  'http.request.headers.cookie',
];

// 마스킹 결과: '***REDACTED***'
```

#### Masking Application Points

- HTTP Logging Interceptor에서 요청/응답 로깅 시
- Exception Filter에서 에러 로깅 시
- Production 환경에서 Pino redaction 적용

#### Allowed Identification Information

```typescript
// 추적을 위해 허용됨
email: 'user@example.com'; // 사용자 식별
sessionId: 'uuid-v7'; // 세션 추적
traceId: 'uuid-v7'; // 요청 추적

// 절대 로깅 금지
(password, token, mfaSecret, authorizationHeader);
```

### 9.8 Environment Variables

| 변수                         | 설명                  | 기본값 (Dev) | 기본값 (Prod) |
| ---------------------------- | --------------------- | ------------ | ------------- |
| `LOG_LEVEL`                  | 로그 레벨             | `debug`      | `info`        |
| `LOG_PRETTY`                 | Pretty print 활성화   | `true`       | `false`       |
| `LOG_REQUEST_BODY`           | 요청 바디 로깅        | `true`       | `true`        |
| `LOG_RESPONSE_BODY`          | 응답 바디 로깅        | `false`      | `false`       |
| `LOG_SLOW_REQUEST_THRESHOLD` | 느린 요청 임계값 (ms) | `1000`       | `1000`        |

### 9.9 Output Format

**Production (JSON):**

```json
{
  "level": 30,
  "time": "2026-01-14T09:30:00.000Z",
  "service": "omni-api",
  "env": "prod",
  "traceId": "019...",
  "msg": "User login successful",
  "email": "user@example.com",
  "sessionId": "019..."
}
```

**Development (Pretty):**

```
[2026-01-14 09:30:00.123 +0900] INFO: User login successful
    traceId: "019..."
    email: "user@example.com"
    sessionId: "019..."
```

### 9.10 HTTP Request Logging

#### Auto-Logged Items

**요청 시:**

- HTTP 메서드, 경로, URL
- 헤더, 쿼리 파라미터
- 요청 바디 (마스킹 적용)
- 클라이언트 IP, Content-Length
- 인증된 사용자 이메일

**응답 시:**

- 상태 코드
- 응답 시간 (duration)
- 느린 요청 감지 (> 1000ms)

#### Excluded Paths

```typescript
const EXCLUDED_PATHS = ['/health', '/metrics', '/docs', '/swagger-ui', '/swagger-json', '/sw.js'];
```

#### Slow Request Handling

```typescript
// 1000ms 초과 시 WARN 레벨로 로깅
if (duration > slowRequestThreshold) {
  this.logger.warn('Slow HTTP request detected', { duration });
}
```

### 9.11 Trace ID Management

#### Generation Rules

```typescript
// 우선순위
1. RequestContextService에서 가져오기
2. Request 객체의 traceId
3. x-trace-id 헤더
4. 새로 생성 (UUID v7)
```

#### Propagation Method

- `AsyncLocalStorage`를 사용하여 비동기 컨텍스트 유지
- 모든 로그에 자동 포함

#### Client Delivery

> **중요**: API 응답에서 `traceId`는 응답 본문이 아닌 `X-Trace-Id` **헤더**로 전달됩니다.

```http
HTTP/1.1 200 OK
X-Trace-Id: 019dc974-5e39-7370-a683-1234567890ab
Content-Type: application/json

{
  "id": 123,
  "name": "Example"
}
```

### 9.12 What to Log / Never Log

**What to Log:**

- ✅ Application startup/shutdown
- ✅ Authentication attempts
- ✅ Critical errors with stack traces
- ✅ External API calls (Bedrock, Gemini)
- ✅ Performance metrics
- ✅ Agent execution steps

**Never Log:**

- ❌ Passwords or tokens
- ❌ Credit card numbers
- ❌ Personal data (PII)
- ❌ API keys
- ❌ JWT tokens

---

## 10. Database (Prisma)

### Prisma Service

```typescript
// prisma/prisma.service.ts
import { Injectable, OnModuleInit, OnModuleDestroy } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit, OnModuleDestroy {
  constructor() {
    super({
      log: process.env.NODE_ENV === 'development'
        ? ['query', 'info', 'warn', 'error']
        : ['error'],
    });
  }

  async onModuleInit() {
    await this.$connect();
  }

  async onModuleDestroy() {
    await this.$disconnect();
  }
}
```

### Prisma Module

```typescript
// prisma/prisma.module.ts
import { Global, Module } from '@nestjs/common';
import { PrismaService } from './prisma.service';

@Global()
@Module({
  providers: [PrismaService],
  exports: [PrismaService],
})
export class PrismaModule {}
```

### Repository Pattern with Prisma

```typescript
// modules/policies/policies.repository.ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '../../prisma/prisma.service';
import { Policy, Prisma } from '@prisma/client';

@Injectable()
export class PoliciesRepository {
  constructor(private prisma: PrismaService) {}

  async findById(id: string): Promise<Policy | null> {
    return this.prisma.policy.findUnique({ where: { id } });
  }

  async findByCustomerId(customerId: string): Promise<Policy[]> {
    return this.prisma.policy.findMany({
      where: { customerId },
      orderBy: { createdAt: 'desc' },
    });
  }

  async create(data: Prisma.PolicyCreateInput): Promise<Policy> {
    return this.prisma.policy.create({ data });
  }

  async update(id: string, data: Prisma.PolicyUpdateInput): Promise<Policy> {
    return this.prisma.policy.update({ where: { id }, data });
  }

  // Transaction example
  async createWithWorkflow(
    policyData: Prisma.PolicyCreateInput,
    workflowData: Prisma.WorkflowCreateInput,
  ) {
    return this.prisma.$transaction(async (tx) => {
      const policy = await tx.policy.create({ data: policyData });
      const workflow = await tx.workflow.create({
        data: { ...workflowData, policyId: policy.id },
      });
      return { policy, workflow };
    });
  }
}
```

---

## 11. Caching

### Cache Module Setup

```typescript
// app.module.ts
import { Module } from '@nestjs/common';
import { CacheModule } from '@nestjs/cache-manager';
import KeyvRedis from '@keyv/redis';

@Module({
  imports: [
    CacheModule.registerAsync({
      isGlobal: true,
      useFactory: async () => ({
        stores: [new KeyvRedis(process.env.REDIS_URL)],
        ttl: 3600000, // 1 hour default
      }),
    }),
  ],
})
export class AppModule {}
```

### Service-Level Caching

```typescript
// modules/policies/policies.service.ts
import { Injectable, Inject } from '@nestjs/common';
import { CACHE_MANAGER } from '@nestjs/cache-manager';
import { Cache } from 'cache-manager';
import { PoliciesRepository } from './policies.repository';

@Injectable()
export class PoliciesService {
  constructor(
    private repository: PoliciesRepository,
    @Inject(CACHE_MANAGER) private cacheManager: Cache,
  ) {}

  async findById(id: string) {
    const cacheKey = `policy:${id}`;

    // Try cache first
    let policy = await this.cacheManager.get(cacheKey);
    if (policy) return policy;

    // Fetch from database
    policy = await this.repository.findById(id);
    if (policy) {
      await this.cacheManager.set(cacheKey, policy, 3600000); // 1 hour
    }

    return policy;
  }

  async invalidateCache(id: string) {
    await this.cacheManager.del(`policy:${id}`);
  }
}
```

### Cache Interceptor for Controllers

```typescript
// modules/policies/policies.controller.ts
import { Controller, Get, Param, UseInterceptors } from '@nestjs/common';
import { CacheInterceptor, CacheTTL } from '@nestjs/cache-manager';

@Controller('policies')
@UseInterceptors(CacheInterceptor)
export class PoliciesController {
  @Get(':id')
  @CacheTTL(3600000) // 1 hour
  async findOne(@Param('id') id: string) {
    return this.policiesService.findById(id);
  }
}
```

---

## 12. Testing

### Unit Test Example

```typescript
// modules/policies/policies.service.spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { PoliciesService } from './policies.service';
import { PoliciesRepository } from './policies.repository';
import { CACHE_MANAGER } from '@nestjs/cache-manager';

describe('PoliciesService', () => {
  let service: PoliciesService;
  let repository: jest.Mocked<PoliciesRepository>;
  let cacheManager: jest.Mocked<any>;

  beforeEach(async () => {
    const mockRepository = {
      findById: jest.fn(),
      create: jest.fn(),
    };

    const mockCacheManager = {
      get: jest.fn(),
      set: jest.fn(),
      del: jest.fn(),
    };

    const module: TestingModule = await Test.createTestingModule({
      providers: [
        PoliciesService,
        { provide: PoliciesRepository, useValue: mockRepository },
        { provide: CACHE_MANAGER, useValue: mockCacheManager },
      ],
    }).compile();

    service = module.get<PoliciesService>(PoliciesService);
    repository = module.get(PoliciesRepository);
    cacheManager = module.get(CACHE_MANAGER);
  });

  describe('findById', () => {
    it('should return cached policy if exists', async () => {
      const cachedPolicy = { id: '1', name: 'Test Policy' };
      cacheManager.get.mockResolvedValue(cachedPolicy);

      const result = await service.findById('1');

      expect(result).toEqual(cachedPolicy);
      expect(repository.findById).not.toHaveBeenCalled();
    });

    it('should fetch from database if not cached', async () => {
      const policy = { id: '1', name: 'Test Policy' };
      cacheManager.get.mockResolvedValue(null);
      repository.findById.mockResolvedValue(policy);

      const result = await service.findById('1');

      expect(result).toEqual(policy);
      expect(cacheManager.set).toHaveBeenCalled();
    });
  });
});
```

### E2E Test Example

```typescript
// tests/e2e/policies.e2e-spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { INestApplication, ValidationPipe } from '@nestjs/common';
import * as request from 'supertest';
import { AppModule } from '../../src/app.module';

describe('Policies (e2e)', () => {
  let app: INestApplication;
  let authToken: string;

  beforeAll(async () => {
    const moduleFixture: TestingModule = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();
    app.useGlobalPipes(new ValidationPipe({ whitelist: true }));
    await app.init();

    // Get auth token
    const loginResponse = await request(app.getHttpServer())
      .post('/auth/login')
      .send({ email: 'test@test.com', password: 'password' });
    authToken = loginResponse.body.accessToken;
  });

  afterAll(async () => {
    await app.close();
  });

  describe('/policies (POST)', () => {
    it('should create a new policy', () => {
      return request(app.getHttpServer())
        .post('/policies')
        .set('Authorization', `Bearer ${authToken}`)
        .send({
          name: 'Test Policy',
          customerId: 'customer-123',
          policyData: { rules: [] },
        })
        .expect(201)
        .expect((res) => {
          expect(res.body.item).toHaveProperty('id');
          expect(res.body.item.name).toBe('Test Policy');
        });
    });

    it('should return 401 without auth token', () => {
      return request(app.getHttpServer())
        .post('/policies')
        .send({ name: 'Test' })
        .expect(401);
    });
  });
});
```

---

## 13. AI Integration

### AI Integration Best Practices

#### Text Processing Rules (CRITICAL):

- **ALWAYS USE AI FOR TEXT PROCESSING** - NEVER use keyword-based classification or rule-based processing
- **Always use AI (Gemini, etc.) for**: Email classification, summarization, text analysis
- **No exceptions** - Rules-based approaches are forbidden for text processing
- Secure API key management via environment variables
- Implement caching strategies to minimize API calls
- Robust error handling and backoff strategies for rate limits

#### AI-First Decision Making:

- When dealing with unstructured text → Use AI models
- When categorizing content → Use AI classification
- When extracting insights → Use AI analysis
- When generating content → Use AI generation

### Environment Variables

#### AI API Configuration:

```env
# AI APIs
GEMINI_API_KEY=
OPENAI_API_KEY=
ANTHROPIC_API_KEY=

# Other AI Services
PERPLEXITY_API_KEY=
```

### AI Performance Optimization

#### Caching Strategy:

```typescript
// Cache AI responses to minimize API calls
const cache = new Map();

async function getAIResponse(prompt: string) {
  if (cache.has(prompt)) {
    return cache.get(prompt);
  }

  const response = await callAI(prompt);
  cache.set(prompt, response);
  return response;
}
```

#### Error Handling:

```typescript
async function callAIWithRetry(prompt: string, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await callAI(prompt);
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      await new Promise(resolve => setTimeout(resolve, Math.pow(2, i) * 1000));
    }
  }
}
```

### Security Best Practices

#### API Key Management:

- Never hardcode API keys
- Use environment variables
- Rotate keys regularly
- Monitor usage and set limits
- Implement rate limiting on your end

#### Data Privacy:

- Never send sensitive user data to AI without consent
- Implement data anonymization where possible
- Follow GDPR/privacy regulations
- Log AI interactions for audit purposes

---

## 14. Git Workflow

### 14.1 Commit Message Examples

```
feat: 로그인 기능 구현
fix: 회원가입 시 이메일 중복 체크 오류 수정
chore: 패키지 의존성 업데이트
test: 결제 모듈 테스트 코드 추가
docs: API 문서 업데이트
```

### 14.2 Branch Naming Examples

```
feature/ARG-123-user-authentication
bugfix/ARG-456-payment-calculation-error
hotfix/ARG-789-security-vulnerability
docs/ARG-234-api-documentation
```

### 14.3 Branch Strategy Scenarios

#### Scenario 1: New Feature Development

1. Create new branch from develop

   ```
   git checkout develop
   git pull
   git checkout -b feature/ARG-123-user-authentication
   ```

2. Commit & push after development

   ```
   git add .
   git commit -m "feat: 사용자 인증 기능 구현"
   git push origin feature/ARG-123-user-authentication
   ```

3. Create PR and merge after work is complete

   ```
   feature/ARG-123-user-authentication -> GitHub에 접속 한 다음 develop 브랜치로 Pull Request 생성
   PR 제목은 변경사항이 명확히 드러나게 작성

   Squash merge로 병합
   ```

#### Scenario 2: Bug Fix

1. Create new branch from develop

   ```
   git checkout develop
   git pull
   git checkout -b bugfix/ARG-456-payment-calculation-error
   ```

2. Commit & push after bug fix

   ```
   git add .
   git commit -m "fix: 결제 금액 계산 오류 수정"
   git push origin bugfix/ARG-456-payment-calculation-error
   ```

3. Create PR and merge
   - GitHub에서 PR 생성 (develop 브랜치로)
   - PR 제목: "결제 금액 계산 오류 수정"
   - 반드시 1명 이상의 리뷰어 지정
   - 리뷰 승인 후 Squash merge 옵션 선택하여 병합

#### Scenario 3: Hotfix (Emergency)

1. Create new branch from main

   ```
   git checkout main
   git pull
   git checkout -b hotfix/ARG-789-security-vulnerability
   ```

2. Commit & push after fix

   ```
   git commit -m "fix: 보안 취약점 패치"
   git push origin hotfix/ARG-789-security-vulnerability
   ```

3. Create PR and merge to main, then merge to develop

#### Scenario 4: Release

1. Create PR from develop to main
   - PR 제목: "Release: 2023년 3월 첫 번째 릴리스"
2. 리뷰 후 **일반 merge** (Squash merge 아님)
   ```
   # GitHub에 접속 한 다음 "Create a merge commit" 옵션 선택
   ```

### 14.4 PR Review Guidelines

- 리뷰어는 코드 품질, 테스트 여부, 코딩 컨벤션 준수를 확인
- 예: "로그인 실패 시 에러 처리가 누락되었습니다. 추가해주세요."

### 14.5 Branch Strategy Diagram

```mermaid
%%{init:
{
  "theme": "dark",
  "gitGraph": {
    "showCommitLabel": false
  }
}
}%%

gitGraph LR:
    commit
    commit
    branch develop
    checkout develop
    commit
    branch feature/ARG-1
    checkout feature/ARG-1
    commit
    commit
    checkout develop
    merge feature/ARG-1
    checkout main
    merge develop
    commit
    branch hotfix/ARG-2
    checkout hotfix/ARG-2
    commit
    checkout main
    merge hotfix/ARG-2
    checkout develop
    merge main
    commit
    branch bugfix/ARG-3
    checkout bugfix/ARG-3
    commit
    checkout develop
    merge bugfix/ARG-3
    checkout main
    merge develop
    commit
```

### 14.6 Branch Role Summary

| 브랜치     | 역할                            | 생성 기준        | 병합 대상                     | 병합 전략    |
| ---------- | ------------------------------- | ---------------- | ----------------------------- | ------------ |
| main       | 운영 환경 배포용                | -                | -                             |              |
| develop    | 기본 브랜치, 개발 환경          | -                | main으로 릴리스               |              |
| release/qa | QA 환경 배포용 (직접 커밋 금지) | -                | -                             |              |
| feature/\* | 새 기능 개발                    | develop에서 생성 | develop으로 PR                | squash merge |
| bugfix/\*  | 버그 수정                       | develop에서 생성 | develop으로 PR                | squash merge |
| hotfix/\*  | 긴급 수정                       | main에서 생성    | main으로 PR 후 develop에 병합 |              |

---

## 15. Code Formatter

### Prettierrc

`.prettierrc`

```json
{
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 120,
  "semi": true,
  "tabWidth": 2,
  "endOfLine": "lf",
  "bracketSpacing": true
}
```

### ESLint - TypeScript Projects

`eslint.config.js` - eslint 9.x

```javascript
import tseslint from 'typescript-eslint';
import prettierConfig from 'eslint-config-prettier';
import prettierPlugin from 'eslint-plugin-prettier';
import globals from 'globals';

export default [
  ...tseslint.configs.recommended,
  prettierConfig,
  {
    files: ['src/**/*.ts'],
    languageOptions: {
      parser: tseslint.parser,
      parserOptions: {
        project: './tsconfig.json',
        sourceType: 'module',
        ecmaVersion: 2022,
      },
      globals: {
        ...globals.node,
        ...globals.jest,
      },
    },
    plugins: {
      '@typescript-eslint': tseslint.plugin,
      prettier: prettierPlugin,
    },
    rules: {
      // === error ===
      curly: ['error', 'multi-line', 'consistent'],
      '@typescript-eslint/no-unused-vars': [
        'error',
        { argsIgnorePattern: '^_', caughtErrorsIgnorePattern: '^_', varsIgnorePattern: '^_' },
      ],
      'no-duplicate-imports': 'error',
      'no-var': 'error',
      'prefer-const': 'error',

      // === warn ===
      'no-console': 'warn',
      '@typescript-eslint/no-explicit-any': 'error',

      // Prettier integration
      'prettier/prettier': 'error',
    },
  },
  {
    ignores: ['node_modules/', 'dist/', 'build/', 'coverage/', '*.config.js'],
  },
];
```

### VS Code settings.json (Global)

```json
{
  // 에디터 - 포맷팅
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.tabSize": 2,
  "editor.minimap.size": "fill",

  // 에디터 - 코드 액션
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  },

  // prettier 설정 -> .prettierrc가 우선시 됨. 해당 파일 없는 개인 작업의 포맷팅을 위한 fallback
  "prettier.singleQuote": true,
  "prettier.trailingComma": "all",
  "prettier.printWidth": 120,
  "prettier.semi": true,
  "prettier.tabWidth": 2,
  "prettier.endOfLine": "lf",
  "prettier.bracketSpacing": true,

  // eslint 설정
  "eslint.enable": true,
  "eslint.validate": ["javascript", "typescript", "javascriptreact", "typescriptreact"],

  // 언어별 Import 설정
  "typescript.updateImportsOnFileMove.enabled": "always",
  "javascript.updateImportsOnFileMove.enabled": "always"
}
```

---

## Core Principles Summary

1. **Package Manager**: Use one consistently, never mix
2. **Project Structure**: Feature-based modules with clear boundaries
3. **Code Conventions**: kebab-case for URLs/folders, camelCase for code
4. **REST API**: Hybrid pattern for parent-child resources, consistent response format
5. **Module Structure**: Feature-based modules with clear boundaries
6. **Dependency Injection**: Leverage NestJS DI for testability
7. **Configuration**: Validate environment variables at startup
8. **Security**: DTOs with validation, guards, rate limiting
9. **Error Handling**: Global exception filters with structured responses
10. **Logging**: Pino-based structured JSON logging, never log sensitive data
11. **Database**: Prisma with repository pattern, transactions for multi-table
12. **Caching**: Redis with cache-manager, invalidation strategies
13. **Testing**: Unit tests with mocks, E2E tests for critical paths
14. **AI Integration**: AI-first for text processing, proper caching and error handling
15. **Git Workflow**: Feature branches, squash merge, PR reviews

---

**Remember**: These practices ensure your NestJS application is **modular**, **secure**, **maintainable**, **testable**, and **production-ready**.
