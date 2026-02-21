# PPT Social Plugin Specification

## 프로젝트 개요

PowerPoint 프레젠테이션을 이미지로 변환하고 다양한 소셜 미디어 플랫폼에 자동으로 포스팅할 수 있는 플러그인입니다.

## 핵심 기능

### 1. PPT to Image Export
- **슬라이드 선택**: 전체 슬라이드 또는 선택한 슬라이드만 export
- **이미지 포맷**: PNG, JPEG, WebP 지원
- **해상도 설정**: 저해상도(720p), 중간(1080p), 고해상도(4K) 옵션
- **배치 처리**: 여러 슬라이드를 동시에 이미지로 변환
- **미리보기**: export 전 이미지 미리보기 기능

### 2. 소셜 미디어 연계

#### 지원 플랫폼 (Phase 1)
- Instagram
- Twitter/X
- Facebook
- LinkedIn

#### 지원 플랫폼 (Phase 2)
- Threads
- Pinterest
- Tumblr
- 카카오스토리
- 네이버 블로그

### 3. 포스팅 기능
- **멀티 포스팅**: 여러 플랫폼에 동시 게시
- **캡션 작성**: 플랫폼별 맞춤 캡션 설정
- **해시태그 관리**: 자주 사용하는 해시태그 저장 및 추천
- **예약 포스팅**: 특정 시간에 자동 게시
- **포스팅 히스토리**: 게시 기록 및 성과 추적

## 기술 스택

### Frontend
- **Framework**: React + TypeScript
- **UI Library**: Material-UI 또는 Ant Design
- **State Management**: Redux Toolkit 또는 Zustand
- **API Client**: Axios

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js 또는 Fastify
- **Language**: TypeScript
- **Authentication**: OAuth 2.0

### PPT 처리
- **Office Add-in**: Office.js API
- **이미지 변환**:
  - PowerPoint API (Windows/Mac)
  - node-pptx 또는 pptxgenjs (서버 사이드 처리)
  - Sharp (이미지 최적화)

### 소셜 미디어 API
- Instagram Graph API
- Twitter API v2
- Facebook Graph API
- LinkedIn API

### 저장소
- **Database**: PostgreSQL 또는 MongoDB
- **File Storage**: AWS S3 또는 Cloudinary
- **Cache**: Redis

## 시스템 아키텍처

```
[PowerPoint Client]
        |
        v
[Office Add-in Panel]
        |
        v
[Frontend React App]
        |
        v
[Backend API Server]
        |
        +-- [PPT Processing Service]
        +-- [Image Conversion Service]
        +-- [Social Media Integration Service]
        +-- [Scheduling Service]
        |
        v
[External APIs]
    - Instagram
    - Twitter
    - Facebook
    - LinkedIn
```

## API 설계

### PPT Export API
```
POST /api/v1/export
Request:
{
  "presentationId": "string",
  "slides": [1, 2, 3],
  "format": "png" | "jpeg" | "webp",
  "quality": "low" | "medium" | "high"
}

Response:
{
  "exportId": "string",
  "images": [
    {
      "slideNumber": 1,
      "url": "string",
      "thumbnailUrl": "string"
    }
  ]
}
```

### Social Media Posting API
```
POST /api/v1/post
Request:
{
  "platforms": ["instagram", "twitter"],
  "images": ["url1", "url2"],
  "captions": {
    "instagram": "string",
    "twitter": "string"
  },
  "hashtags": ["tag1", "tag2"],
  "scheduleAt": "ISO8601 datetime" (optional)
}

Response:
{
  "postId": "string",
  "status": "success" | "scheduled" | "failed",
  "platformResults": {
    "instagram": {
      "success": true,
      "postUrl": "string"
    },
    "twitter": {
      "success": true,
      "postUrl": "string"
    }
  }
}
```

### OAuth 인증 API
```
GET /api/v1/auth/:platform/connect
POST /api/v1/auth/:platform/callback
DELETE /api/v1/auth/:platform/disconnect
GET /api/v1/auth/status
```

## 데이터 모델

### User
```typescript
interface User {
  id: string;
  email: string;
  name: string;
  createdAt: Date;
  connectedPlatforms: SocialAccount[];
}
```

### SocialAccount
```typescript
interface SocialAccount {
  platform: 'instagram' | 'twitter' | 'facebook' | 'linkedin';
  accountId: string;
  accountName: string;
  accessToken: string;
  refreshToken?: string;
  expiresAt: Date;
  connectedAt: Date;
}
```

### Export
```typescript
interface Export {
  id: string;
  userId: string;
  presentationName: string;
  slideCount: number;
  images: ExportedImage[];
  createdAt: Date;
}

interface ExportedImage {
  slideNumber: number;
  url: string;
  thumbnailUrl: string;
  format: string;
  size: number;
}
```

### Post
```typescript
interface Post {
  id: string;
  userId: string;
  exportId: string;
  platforms: string[];
  captions: Record<string, string>;
  hashtags: string[];
  status: 'draft' | 'scheduled' | 'published' | 'failed';
  scheduledAt?: Date;
  publishedAt?: Date;
  results: PostResult[];
}

interface PostResult {
  platform: string;
  success: boolean;
  postUrl?: string;
  error?: string;
}
```

## UI/UX 설계

### 주요 화면

1. **홈 화면**
   - 최근 export 목록
   - 빠른 액션 버튼 (Export, Post)
   - 연결된 소셜 계정 상태

2. **Export 화면**
   - 슬라이드 선택 UI
   - 포맷 및 품질 설정
   - 미리보기 패널
   - Export 진행 상태

3. **포스팅 화면**
   - 이미지 선택 및 정렬
   - 플랫폼별 캡션 입력
   - 해시태그 관리
   - 예약 설정
   - 미리보기

4. **소셜 계정 관리**
   - 계정 연결/해제
   - 권한 확인
   - 연결 상태 모니터링

5. **히스토리**
   - 포스팅 기록
   - 성과 지표 (좋아요, 댓글, 공유 수)
   - 재포스팅 기능

## 보안 고려사항

- **OAuth 2.0**: 모든 소셜 미디어 인증은 OAuth 2.0 사용
- **Token 암호화**: 저장되는 access token은 암호화
- **HTTPS**: 모든 API 통신은 HTTPS 사용
- **Rate Limiting**: API 호출 제한 설정
- **데이터 보관**: 사용자 데이터 및 이미지 보관 정책 수립

## 개발 로드맵

### Phase 1 (MVP)
- [ ] Office Add-in 기본 구조 설정
- [ ] PPT 슬라이드 → 이미지 변환 기능
- [ ] Instagram, Twitter 연동
- [ ] 기본 포스팅 기능

### Phase 2
- [ ] Facebook, LinkedIn 연동
- [ ] 예약 포스팅 기능
- [ ] 포스팅 히스토리 및 분석
- [ ] 해시태그 추천 기능

### Phase 3
- [ ] 추가 플랫폼 지원
- [ ] AI 캡션 생성
- [ ] 이미지 편집 기능
- [ ] 팀 협업 기능

## 기술적 과제

1. **PowerPoint API 제약사항**
   - Office Add-in의 보안 정책
   - 슬라이드 렌더링 품질 유지
   - 크로스 플랫폼 호환성 (Windows/Mac/Web)

2. **소셜 미디어 API 제한**
   - Rate limiting 관리
   - API 버전 변경 대응
   - 플랫폼별 이미지 규격 차이

3. **성능 최적화**
   - 대용량 PPT 파일 처리
   - 이미지 변환 속도
   - 동시 포스팅 처리

## 향후 확장 가능성

- **AI 기능**: 자동 캡션 생성, 이미지 최적화 제안
- **분석 대시보드**: 포스팅 성과 분석 및 인사이트
- **템플릿**: 소셜 미디어용 PPT 템플릿 제공
- **협업**: 팀 단위 계정 관리 및 승인 워크플로우
- **모바일 앱**: iOS/Android 앱 개발
