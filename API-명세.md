# API 명세

## 1. 개요

- **Base URL:** `/api/v1` (예: `https://snaphaven-app.com/api/v1`)
- **인증 방식:** '인증: 필수' 로 표시된 모든 API 는 HTTP 헤더에 `Authorization: Bearer <JWT_ACCESS_TOKEN>` 을 포함해야 합니다.
- **응답 형식:** 모든 응답은 아래 공통 포맷을 따릅니다.
- **Swagger UI:** [바로가기](https://snaphaven-app.com/api/v1/swagger)

**공통 응답 포맷**
```json
{
  "code": 200,
  "message": "Success",
  "data": {}
}
```

---

## 2. 인증 API (`/auth`)

### `POST /auth/signup`
- **설명:** 이메일로 회원가입합니다.
- **인증:** 불필요

**Request Body**
```json
{
  "email": "newuser@example.com",
  "password": "strongpassword123!",
  "nickname": "CreativeUser"
}
```

**Response (201 Created)**
```json
{
  "code": 201,
  "message": "회원가입이 완료되었습니다.",
  "data": null
}
```

**Response (409 Conflict)** 이미 존재하는 이메일 또는 닉네임

### `POST /auth/signin`
- **설명:** 이메일과 비밀번호로 로그인하고 JWT 를 발급받습니다.
- **인증:** 불필요

**Request Body**
```json
{
  "email": "user@example.com",
  "password": "password1234"
}
```

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "로그인 성공",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

**Response (401 Unauthorized)** 이메일 또는 비밀번호 오류

### `POST /auth/signout`
- **설명:** 로그아웃합니다. 토큰 버전을 올려 기존에 발급된 토큰을 무효화합니다.
- **인증:** 필수

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "로그아웃 되었습니다.",
  "data": null
}
```

### `POST /auth/refresh`
- **설명:** HTTP-Only Cookie 로 전달된 Refresh Token 을 검증하여 새로운 Access Token 을 발급받습니다.
- **인증:** 불필요

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "토큰 갱신 성공",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

**Response (401 Unauthorized)** 유효하지 않거나 만료된 Refresh Token

### `POST /auth/google`
- **설명:** Google 계정으로 로그인 또는 자동 가입합니다.
- **인증:** 불필요

**Request Body**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiI..."
}
```

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "로그인 성공",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

**Response (401 Unauthorized)** Google 토큰 검증 실패

### `GET /auth/check-nickname`
- **설명:** 회원가입 시 사용할 닉네임 중복 여부를 확인합니다.
- **인증:** 불필요
- **Query Params**
  - `nickname` (필수): 중복 확인할 닉네임 (2~20자)

**Response (200 OK)** 사용 가능한 닉네임

**Response (409 Conflict)** 이미 사용 중인 닉네임

### `POST /auth/email-verification/request`
- **설명:** 이메일로 인증 코드를 발송합니다.
- **인증:** 불필요

**Request Body**
```json
{
  "email": "user@example.com"
}
```

**Response (200 OK)**

### `POST /auth/email-verification/verify`
- **설명:** 이메일로 받은 인증 코드를 검증합니다.
- **인증:** 불필요

**Request Body**
```json
{
  "email": "user@example.com",
  "code": "1234abc"
}
```

**Response (200 OK)**

### `POST /auth/send-reset-pw-link`
- **설명:** 이메일을 입력받아 비밀번호 재설정 링크를 발송합니다. 계정 존재 여부와 상관없이 항상 동일한 응답을 반환합니다.
- **인증:** 불필요

**Request Body**
```json
{
  "email": "user@example.com"
}
```

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "이메일이 성공적으로 발송되었습니다.",
  "data": null
}
```

### `POST /auth/reset-password`
- **설명:** 이메일 링크의 토큰으로 새 비밀번호를 설정합니다.
- **인증:** 불필요

**Request Body**
```json
{
  "token": "UNIQUE_RESET_TOKEN",
  "newPassword": "newPassword123!"
}
```

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "비밀번호가 성공적으로 변경되었습니다.",
  "data": null
}
```

**Response (401 Unauthorized)** 유효하지 않거나 만료된 토큰

---

## 3. 사용자 API (`/users`)

### `GET /users/me/profile`
- **설명:** 현재 로그인된 사용자의 프로필 상세 정보를 조회합니다. 업로드 수, 좋아요 수, 컬렉션 수 통계 및 대표 썸네일을 포함합니다.
- **인증:** 필수

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "프로필 불러오기 성공",
  "data": {
    "id": 1,
    "nickname": "SnapMaster",
    "profileImageKey": "profiles/unique-image-key.jpg",
    "authProvider": "GOOGLE",
    "stats": {
      "uploads": { "count": 12, "thumbnail": "media/thumb1.jpg" },
      "likes": { "count": 45, "thumbnail": "media/thumb2.jpg" },
      "collections": { "count": 3, "thumbnail": "media/thumb3.jpg" }
    }
  }
}
```

### `PATCH /users/me/profile`
- **설명:** 닉네임 또는 비밀번호를 수정합니다. 현재 비밀번호 확인 후 닉네임과 비밀번호를 선택적으로 수정합니다.
- **인증:** 필수

**Request Body**
```json
{
  "currentPassword": "currentPassword123!",
  "newNickname": "NewCreativeUser",
  "newPassword": "newPassword456!"
}
```

**Response (202 Accepted)**
```json
{
  "code": 202,
  "message": "프로필이 업데이트 되었습니다.",
  "data": null
}
```

**Response (400 Bad Request)** 새 비밀번호가 기존과 동일하거나 변경 내용 누락

**Response (401 Unauthorized)** 현재 비밀번호 불일치

**Response (409 Conflict)** 닉네임 중복

### `POST /users/me/profile-image`
- **설명:** 프로필 이미지를 업로드하고 새로운 프로필 이미지 Key 를 반환받습니다.
- **인증:** 필수

**Request Body** `multipart/form-data`
```
file: (이미지 파일)
```

**Response (202 Accepted)**
```json
{
  "code": 202,
  "message": "프로필 이미지가 변경되었습니다.",
  "data": "profiles/123456....jpg"
}
```

**Response (400 Bad Request)** 파일 누락 또는 잘못된 파일 형식

### `POST /users/me/delete`
- **설명:** 현재 비밀번호를 확인 후 계정을 Soft Delete 처리합니다.
- **인증:** 필수

**Request Body**
```json
{
  "currentPassword": "currentPassword123!"
}
```

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "계정이 삭제되었습니다.",
  "data": null
}
```

**Response (404 Not Found)** 비밀번호 불일치

### `GET /users/uploads`
- **설명:** 내가 업로드한 미디어 및 앨범 대표 항목 목록을 조회합니다.
- **인증:** 필수
- **Query Params**
  - `page` (기본값: 1)
  - `sort`: `LATEST` | `POPULAR` (기본값: `LATEST`)
  - `type`: `ALL` | `IMAGE` | `VIDEO` (기본값: `ALL`)
  - `keyword`: 검색 키워드
  - `tag`: 태그명
  - `lastId`: 커서 기반 페이지네이션용
  - `lastValue`: 커서 기반 페이지네이션용

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "내 업로드 목록 조회 성공",
  "data": {
    "items": [
      {
        "id": 101,
        "title": "My Photo",
        "type": "IMAGE",
        "keyImageMedium": "path/to/img.jpg"
      }
    ],
    "totalCounts": 1
  }
}
```

### `GET /users/likes`
- **설명:** 내가 좋아요 표시한 미디어 및 앨범 목록을 최신순으로 조회합니다.
- **인증:** 필수
- **Query Params** `/users/uploads` 와 동일

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "좋아요 표시한 콘텐츠 조회 성공",
  "data": {
    "items": [
      {
        "id": 202,
        "title": "Awesome View",
        "type": "IMAGE",
        "isLikedByCurrentUser": true
      }
    ]
  }
}
```

---

## 4. 태그 API (`/tags`)

### `GET /tags`
- **설명:** 서비스 내에서 사용되는 모든 태그 목록을 반환합니다.
- **인증:** 불필요

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "태그 목록 조회 성공",
  "data": [
    { "id": 1, "name": "풍경" },
    { "id": 2, "name": "하늘" },
    { "id": 3, "name": "바다" }
  ]
}
```

---

## 5. 업로드 API (`/upload`)

### `POST /upload/request-urls`
- **설명:** 클라이언트가 업로드할 파일 정보 배열을 전송하면 각 파일에 대응하는 S3 업로드용 Presigned URL 을 반환합니다. 이 과정에서 DB 에 `PENDING` 상태의 미디어 레코드가 생성됩니다.
- **인증:** 필수

**Request Body**
```json
{
  "files": [
    {
      "name": "vacation.jpg",
      "size": 5242880,
      "type": "image/jpeg",
      "width": 1920,
      "height": 1080
    }
  ],
  "title": "제주도 여행",
  "description": "2025년 여름 휴가 사진들",
  "tags": ["여행", "바다"],
  "isAlbumUpload": false
}
```

**Response (202 Accepted)**
```json
{
  "code": 202,
  "message": "업로드 준비 및 Presigned Url 발급 완료",
  "data": {
    "urls": [
      {
        "fileIndex": 0,
        "signedUrl": "https://snap-haven-bucket.s3.amazonaws.com/media-items/...",
        "s3Key": "media-items/uuid-1.jpg"
      }
    ],
    "albumId": null,
    "isMultipart": false
  }
}
```

**Response (400 Bad Request)** 지원하지 않는 파일 형식 또는 유효성 검사 실패

### `POST /upload/request-processing`
- **설명:** 클라이언트가 S3 업로드를 완료한 후 호출합니다. 서버는 해당 파일의 상태를 `PROCESSING` 으로 변경하고 백그라운드 변환 파이프라인(썸네일 생성, 트랜스코딩 등)을 시작합니다.
- **인증:** 필수

**Request Body**
```json
{
  "s3Keys": ["media-items/uuid-1.jpg"],
  "albumId": null
}
```

**Response (202 Accepted)**
```json
{
  "code": 202,
  "message": "파일 백그라운드 처리 중",
  "data": null
}
```

**Response (400 Bad Request)** 유효한 `PENDING` 상태의 미디어 항목을 찾을 수 없음

### `POST /upload/initiate-multipart`
- **설명:** 대용량 파일 업로드를 위한 S3 Multipart Upload 를 시작합니다.
- **인증:** 필수

**Request Body**
```json
{
  "fileName": "large-video.mp4",
  "contentType": "video/mp4",
  "s3Key": "media-items/uuid-1.mp4"
}
```

**Response (202 Accepted)**

### `GET /upload/get-presigned-parts`
- **설명:** Multipart Upload 의 각 파트에 대한 Presigned URL 목록을 발급합니다.
- **인증:** 필수
- **Query Params**
  - `uploadId` (필수): Multipart Upload ID
  - `s3Key` (필수): S3 Object Key
  - `partNumbers` (필수): 파트 번호 목록

**Response (202 Accepted)**

### `POST /upload/complete-multipart`
- **설명:** 모든 파트 업로드 완료 후 S3 Multipart Upload 를 최종 완료 처리합니다.
- **인증:** 필수

**Request Body**
```json
{
  "uploadId": "MULTIPART_UPLOAD_ID",
  "s3Key": "media-items/uuid-1.mp4",
  "parts": [
    { "PartNumber": 1, "ETag": "etag-value-1" },
    { "PartNumber": 2, "ETag": "etag-value-2" }
  ]
}
```

**Response (202 Accepted)**

---

## 6. 미디어 API (`/media`)

### `GET /media/items`
- **설명:** 메인 피드 콘텐츠 목록을 조회합니다. 최신순/인기순 정렬 및 타입/키워드/태그 필터링을 지원합니다. (고정 Limit: 40)
- **인증:** 불필요
- **Query Params**
  - `page` (기본값: 1)
  - `sort`: `LATEST` | `POPULAR`
  - `type`: `ALL` | `IMAGE` | `VIDEO`
  - `keyword`: 제목 또는 설명 검색 (예: `파리`)
  - `tag`: 태그명 (예: `여행`)
  - `lastId`: 커서 기반 페이지네이션용
  - `lastValue`: 커서 기반 페이지네이션용
  - `limit`: 페이지당 항목 수 (기본값: 40)

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "전체 콘텐츠 불러오기 성공",
  "data": {
    "items": [
      {
        "id": 1494,
        "title": "파리 에펠탑의 새벽",
        "type": "IMAGE",
        "keyImageSmall": "media-items/1234_1234567890123/small.jpg",
        "keyImageMedium": "media-items/1234_1234567890123/medium.jpg",
        "keyImageLarge": "media-items/1234_1234567890123/large.jpg",
        "keyVideoPreview": null,
        "width": 1920,
        "height": 1080,
        "albumId": 1,
        "isLikedByCurrentUser": true
      }
    ],
    "totalCounts": 1500
  }
}
```

### `GET /media/item/{id}`
- **설명:** 단일 미디어 아이템의 상세 정보를 조회합니다.
- **인증:** 불필요

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "미디어 아이템 상세 조회 성공",
  "data": {
    "id": 1494,
    "title": "파리 에펠탑의 새벽",
    "description": "2025년 5월에 촬영된 에펠탑 사진입니다.",
    "type": "IMAGE",
    "width": 1920,
    "height": 1080,
    "keyImageSmall": "media-items/1234_1234567890123/small.jpg",
    "keyImageMedium": "media-items/1234_1234567890123/medium.jpg",
    "keyImageLarge": "media-items/1234_1234567890123/large.jpg",
    "keyVideoPlayback": null,
    "likeCount": 89,
    "downloadCount": 12,
    "ownerNickname": "PhotoMaster",
    "ownerProfileImageKey": "profiles/a1234567-1a2b-12cd-a123-a1bc12345678.jpeg",
    "createdAt": "2025-11-20T10:00:00.000Z",
    "tags": ["여행", "파리", "새벽"],
    "isLikedByCurrentUser": true
  }
}
```

**Response (404 Not Found)** 콘텐츠를 찾을 수 없거나 삭제됨

### `POST /media/item/update`
- **설명:** 본인이 업로드한 미디어 아이템의 제목과 내용을 수정하고 캐시를 갱신합니다.
- **인증:** 필수

**Request Body**
```json
{
  "contentId": 123,
  "title": "new title",
  "description": "new description!"
}
```

**Response (202 Accepted)**
```json
{
  "code": 202,
  "message": "수정이 완료되었습니다.",
  "data": null
}
```

**Response (403 Forbidden)** 수정 권한 없음

**Response (404 Not Found)** 아이템을 찾을 수 없음

### `DELETE /media/item/{id}`
- **설명:** 콘텐츠 상태를 `DELETED` 로 변경(Soft Delete)하고 S3 원본 파일을 제거합니다.
- **인증:** 필수 (콘텐츠 소유자만 가능)

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "삭제되었습니다.",
  "data": null
}
```

**Response (403 Forbidden)** 삭제 권한 없음

**Response (404 Not Found)** 아이템을 찾을 수 없음

### `GET /media/album/{id}`
- **설명:** 앨범 상세 정보와 포함된 하위 아이템 목록을 조회합니다.
- **인증:** 불필요

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "앨범 상세 조회 성공",
  "data": {
    "id": 101,
    "title": "파리 여행 모음",
    "description": "2025년 여름 파리에서 찍은 모든 사진.",
    "ownerNickname": "PhotoMaster",
    "ownerId": 123,
    "ownerProfileImageKey": "profiles/a1234567-1a2b-12cd-a123-a1bc12345678.jpeg",
    "createdAt": "2025-11-20T10:00:00.000Z",
    "tags": ["여행", "파리", "유럽"],
    "isLikedByCurrentUser": true,
    "representativeItemId": 1234,
    "items": [
      {
        "id": 1240,
        "type": "IMAGE",
        "width": 1920,
        "height": 1080,
        "keyImageSmall": "media-items/1234_1234567890123/small.jpg",
        "keyImageMedium": "media-items/1234_1234567890123/medium.jpg",
        "keyImageLarge": "media-items/1234_1234567890123/large.jpg"
      }
    ]
  }
}
```

**Response (404 Not Found)** 앨범을 찾을 수 없거나 삭제됨

### `POST /media/album/update`
- **설명:** 앨범과 그에 속한 모든 미디어 아이템의 제목 및 내용을 일괄 수정합니다. 트랜잭션을 통해 데이터 일관성을 보장합니다.
- **인증:** 필수 (앨범 소유자만 가능)

**Request Body**
```json
{
  "contentId": 42,
  "title": "new album title",
  "description": "new description!"
}
```

**Response (202 Accepted)**
```json
{
  "code": 202,
  "message": "앨범 및 하위 콘텐츠 수정이 완료되었습니다.",
  "data": null
}
```

**Response (403 Forbidden)** 수정 권한 없음

**Response (404 Not Found)** 앨범을 찾을 수 없음

### `DELETE /media/album/{id}`
- **설명:** 앨범과 하위의 모든 미디어 아이템을 Soft Delete 처리하고 S3 파일을 삭제합니다. 트랜잭션 롤백을 지원합니다.
- **인증:** 필수 (앨범 소유자만 가능)

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "삭제되었습니다.",
  "data": null
}
```

**Response (403 Forbidden)** 삭제 권한 없음

**Response (404 Not Found)** 앨범을 찾을 수 없음

### `POST /media/item/like/{id}`
- **설명:** 특정 콘텐츠(단일 아이템, 앨범)에 좋아요를 토글합니다. 좋아요가 없으면 추가하고, 이미 있으면 취소합니다.
- **인증:** 필수

**Response (201 Created)**
```json
// 좋아요 추가 시
{ "code": 201, "message": "좋아요 취소 처리가 완료되었습니다.", "data": { "isLiked": true } }

// 좋아요 취소 시
{ "code": 201, "message": "좋아요 취소 처리가 취소되었습니다.", "data": { "isLiked": false } }
```

**Response (401 Unauthorized)** 로그인된 사용자만 좋아요 가능

**Response (404 Not Found)** 사용자 또는 콘텐츠를 찾을 수 없음

### `GET /media/{id}/download`
- **설명:** 단일 미디어 아이템의 원본 파일을 다운로드하기 위한 Presigned URL 을 발급합니다.
- **인증:** 불필요

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "다운로드 URL 발급 성공",
  "data": {
    "fileName": "파리_에펠탑.jpg",
    "url": "https://s3.amazonaws.com/presigned-url?AWSAccessKeyId=..."
  }
}
```

**Response (404 Not Found)** 아이템을 찾을 수 없음

### `GET /media/albums/{id}/download`
- **설명:** 앨범 내 모든 아이템의 원본 파일을 다운로드하기 위한 Presigned URL 목록을 발급합니다.
- **인증:** 불필요

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "앨범 다운로드 URL 리스트 발급 성공",
  "data": {
    "albumTitle": "여행 모음",
    "files": [
      { "fileName": "파리_에펠탑.jpg", "url": "https://s3.amazonaws.com/presigned-url?AWSAccessKeyId=..." },
      { "fileName": "로마 콜로세움.jpg", "url": "https://s3.amazonaws.com/presigned-url?AWSAccessKeyId=..." }
    ]
  }
}
```

**Response (404 Not Found)** 앨범을 찾을 수 없음

---

## 7. 컬렉션 API (`/collections`)

### `GET /collections`
- **설명:** 사용자가 생성한 모든 컬렉션 목록과 각 컬렉션별 아이템 개수, 썸네일을 조회합니다.
- **인증:** 필수

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "컬렉션 목록 조회 성공",
  "data": [
    {
      "id": 1,
      "name": "좋아하는 사진",
      "itemCount": 12,
      "thumbnailKey": "media/thumb.jpg",
      "isContentContained": false
    }
  ]
}
```

### `GET /collections/contents`
- **설명:** 특정 컬렉션의 상세 내용과 포함된 미디어 아이템 목록을 조회합니다.
- **인증:** 필수
- **Query Params**
  - `collectionId` (필수): 컬렉션 ID
  - `page` (기본값: 1)

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "컬렉션 내 콘텐츠 조회 성공",
  "data": {
    "id": 1,
    "name": "여행 기록",
    "userId": 123,
    "totalItems": 1,
    "items": [
      { "id": 50, "title": "제주 바다", "type": "IMAGE", "keyImageSmall": "..." }
    ]
  }
}
```

**Response (404 Not Found)** 컬렉션 없음 또는 접근 권한 없음

### `POST /collections/create`
- **설명:** 새 컬렉션을 생성합니다. `mediaId` 를 함께 전송하면 생성과 동시에 해당 아이템을 컬렉션에 추가합니다.
- **인증:** 필수

**Request Body**
```json
{
  "name": "My Favorites",
  "mediaId": 1234
}
```

**Response (201 Created)**
```json
{
  "code": 201,
  "message": "새 컬렉션이 생성되었습니다.",
  "data": {
    "id": 7,
    "name": "여행 기록",
    "itemCount": 0,
    "userId": 123
  }
}
```

**Response (409 Conflict)** 동일한 이름의 컬렉션이 이미 존재함

### `PATCH /collections/{collectionId}`
- **설명:** 컬렉션 이름을 수정합니다.
- **인증:** 필수

**Request Body**
```json
{
  "name": "New Collection Name"
}
```

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "컬렉션 이름이 수정되었습니다.",
  "data": {
    "id": 7,
    "name": "수정된 이름",
    "itemCount": 0,
    "userId": 123
  }
}
```

**Response (404 Not Found)** 컬렉션 없음 또는 수정 권한 없음

### `DELETE /collections/{id}`
- **설명:** 컬렉션을 삭제합니다. (Soft Delete)
- **인증:** 필수

**Response (200 OK)**
```json
{
  "code": 200,
  "message": "컬렉션이 삭제되었습니다.",
  "data": { "deletedCollectionId": 7 }
}
```

**Response (404 Not Found)** 삭제 대상 없음 또는 삭제 권한 없음

### `POST /collections/{collectionId}/media/{mediaId}`
- **설명:** 특정 미디어 아이템을 컬렉션에 추가하거나 제거합니다. (토글 방식)
- **인증:** 필수

**Response (200 OK)**
```json
// 추가 시
{ "code": 200, "message": "해당 콘텐츠가 컬렉션에 추가되었습니다.", "data": { "isAdded": true } }

// 제거 시
{ "code": 200, "message": "해당 콘텐츠가 컬렉션에서 제거되었습니다.", "data": { "isAdded": false } }
```

**Response (401 Unauthorized)** 컬렉션에 미디어를 추가할 권한 없음