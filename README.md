<div align="center">

<img src="./docs/images/logo.png" width="220" alt="MCMoments">

# MCMoments

**당신의 첫 MCM, 그 순간을 작품으로.**

첫 MCM 제품 구매의 성취와 감정을 AI 디지털 아트워크 보증서로 기록하고,<br>
나의 컬렉션을 기반으로 다음 시즌 상품까지 추천받는 디지털 럭셔리 다이어리입니다.

[서비스 바로가기](https://maintains-hunter-powerseller-particular.trycloudflare.com)&nbsp;·&nbsp;[프론트엔드](./frontend)&nbsp;·&nbsp;[백엔드](./backend)&nbsp;·&nbsp;[Notion 문서](https://rural-pint-aeb.notion.site/Documents-3c15855575d780489227c26c5d9363f6?source=copy_link)

<br>

<img src="./docs/images/hero.png" width="100%" alt="MCMoments 주요 화면: 홈, 제품 등록, 구매 사연, AI 아트워크 보증서, My Collection, 추천">

<br>

<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React">
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI">
<img src="https://img.shields.io/badge/Google_OAuth-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Google OAuth">
<img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="Nginx">

2026 LIKELION HACKATHON 프로젝트 · 개발 기간 `2026.08.09 ~ 2026.08.19`

</div>

<br>

## 왜 만들었나요

첫 하이엔드 브랜드 구매는 취업, 승진, 졸업, 기념일처럼 개인의 특별한 성취와 연결되는 경우가 많습니다. 하지만 구매 이후 그 감정과 이야기는 사진이나 영수증처럼 흩어진 형태로만 남습니다.

| 불편한 점 | MCMoments의 방법 |
| :-- | :-- |
| 구매의 의미가 영수증과 사진에 흩어져 남는다 | 제품 정보와 구매 사연을 **하나의 디지털 보증서**로 묶어 보관합니다 |
| 제품에 담긴 감정을 표현할 방법이 없다 | 사연과 감정으로 **MCM Visetos 패턴이 반영된 AI 아트워크**를 생성합니다 |
| 구매 후 AS 기간과 관리 방법을 따로 찾아야 한다 | 보증서 안에서 **AS 상태와 관리 가이드**를 바로 확인합니다 |
| 추천이 인기 상품 위주라 내 취향과 거리가 있다 | 내가 등록한 제품의 **모델·색상·카테고리**를 기반으로 다음 시즌 상품을 추천합니다 |

<br>

## 이렇게 사용해요

<div align="center">

<table width="100%">
  <tr>
    <td align="center" width="33%">
      <b>1. 제품 등록</b><br><br>
      <img src="./docs/images/phone-register.png" width="230" alt="시리얼 넘버로 제품 등록"><br><br>
      시리얼 넘버를 입력하면<br>제품 정보를 확인합니다
    </td>
    <td align="center" width="33%">
      <b>2. 구매 사연</b><br><br>
      <img src="./docs/images/phone-story.png" width="230" alt="구매 사연과 감정 선택"><br><br>
      구매하게 된 순간과<br>감정을 기록합니다
    </td>
    <td align="center" width="33%">
      <b>3. AI 아트워크</b><br><br>
      <img src="./docs/images/phone-artwork.png" width="230" alt="AI 디지털 아트워크 보증서"><br><br>
      사연과 감정이 담긴<br>보증서가 만들어집니다
    </td>
  </tr>
</table>

<table width="66%">
  <tr>
    <td align="center" width="50%">
      <b>4. My Collection</b><br><br>
      <img src="./docs/images/phone-collections.png" width="230" alt="My Collection"><br><br>
      보증서를 모아 보고<br>AS 상태를 확인합니다
    </td>
    <td align="center" width="50%">
      <b>5. 다음 시즌 추천</b><br><br>
      <img src="./docs/images/phone-recommendation.png" width="230" alt="등록 제품 기반 추천"><br><br>
      내 컬렉션과 어울리는 상품을<br>최대 3개 추천합니다
    </td>
  </tr>
</table>

</div>

<br>

## 주요 기능

### 제품 등록
제품의 시리얼 넘버를 입력해 등록 가능한 제품인지 확인하고, 이름·모델·색상·카테고리를 조회합니다. 해커톤 MVP에서는 실제 MCM 정품 인증 대신 **데모용 허용 시리얼 목록**을 사용합니다.

### 구매 사연 기록
제품을 구매하게 된 계기를 **20~500자**로 기록하고, 담긴 감정(기쁨, 자부심, 설렘, 감사 등)을 선택합니다.

### AI 디지털 아트워크
제품 정보, 구매 사연, 선택한 감정을 바탕으로 MCM의 Visetos 패턴이 반영된 개인 맞춤형 아트워크를 생성합니다.

```text
Product Information + Purchase Story + Emotion
                    ↓
            AI Artwork Generation
                    ↓
              Digital Artwork
```

생성 상태는 `PENDING`(생성 중) → `COMPLETED`(완료) 또는 `FAILED`(실패)로 관리하며, 실패하면 재시도하거나 사전에 준비한 대체 아트워크를 사용할 수 있게 구성했습니다.

### 디지털 보증서
아트워크와 제품명, 모델, 색상, 카테고리, 시리얼 넘버, 구매일, 구매 사연, 감정, 생성 시각을 하나의 보증서로 보여 줍니다.

### My Collection
만든 보증서를 컬렉션에 저장하고, 상세 화면에서 구매 당시의 이야기와 아트워크를 다시 열람합니다.

### After Care
구매일과 제품별 보증 기간으로 AS 상태와 만료 예정일을 보여 주고, 카테고리에 맞는 세탁·보관 방법을 안내합니다.

### 다음 시즌 상품 추천
등록한 제품의 **모델, 색상, 카테고리**와 이어지는 상품을 최대 3개 추천하고, 각 상품마다 **AI가 작성한 추천 이유**를 함께 보여 줍니다. 단순 인기 순이 아니라 내가 가진 제품에서 출발해 컬렉션을 넓혀 가는 경험을 목표로 합니다.

<br>

## AI가 하는 일

| 기능 | 방법 |
| :-- | :-- |
| 아트워크 생성 | 제품 정보·구매 사연·감정으로 프롬프트를 구성해 OpenAI 이미지 생성 모델(`gpt-image-2`, 1024×1024)로 생성합니다. 실패하면 Mock 생성기로 대체할 수 있습니다 |
| 추천 선정과 이유 | 후보 상품과 내 컬렉션을 `gpt-4o-mini`에 한 번에 전달해 상위 3개와 추천 이유를 받습니다 |
| 신규 상품 탐색 | 서버 시작 시 OpenAI 웹 검색을 `mcmworldwide.com` 도메인으로 제한해 새 카탈로그 상품을 찾고, 상품 페이지 URL을 다시 확인합니다 |

<br>

## 시스템 구성

```mermaid
flowchart LR
    U["브라우저<br/>React + TypeScript"] --> B["백엔드<br/>Spring Boot"]
    B --> D[("PostgreSQL")]
    B --> G["Google OAuth 2.0"]
    B --> O["OpenAI API<br/>이미지 생성 · 추천 · 웹 검색"]
```

- 로그인은 Google OAuth 2.0으로 진행하고, 인증 후 JWT를 발급해 API를 보호합니다.
- 아트워크는 생성 요청 후 상태(`PENDING`/`COMPLETED`/`FAILED`)를 조회하는 방식으로 비동기 처리합니다.
- 로컬 개발은 H2 인메모리 DB(PostgreSQL 모드)로 실행하고, 운영은 PostgreSQL을 사용합니다.

<div align="center">
  <img src="./docs/images/architecture.png" width="900" alt="MCMoments 시스템 아키텍처">
</div>

<br>

## User Flow

<div align="center">
  <img src="./docs/images/userFlow.png" width="100%" alt="MCMoments User Flow">
</div>

<br>

## 기술 스택

| 영역 | 기술 |
| :-- | :-- |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS |
| Backend | Java 25, Spring Boot 4, Spring Security, Spring Data JPA, Gradle |
| Database | PostgreSQL (로컬: H2) |
| Authentication | Google OAuth 2.0, JWT |
| AI | OpenAI API (이미지 생성, 추천 이유 생성, 웹 검색) |
| Infra / Deploy | Gabia, Nginx |
| Design & Collaboration | Figma, GitHub, Notion, Manyfast |

<br>

## API

<details>
<summary><b>엔드포인트 목록 펼치기</b></summary>

<br>

**Authentication**

| Method | URL | 기능 |
| :-- | :-- | :-- |
| GET | `/oauth2/authorization/google` | Google 로그인 시작 |
| GET | `/login/oauth2/code/google` | Google 인증 Callback 및 JWT 발급 |

**Product**

| Method | URL | 기능 |
| :-- | :-- | :-- |
| POST | `/api/v1/products/serial/verify` | 시리얼 번호 검증 및 제품 정보 조회 |
| POST | `/api/v1/user-products` | 제품 및 구매 정보 최종 등록 |

**Artwork**

| Method | URL | 기능 |
| :-- | :-- | :-- |
| POST | `/api/v1/products/{productId}/artworks` | AI 아트워크 생성 |
| GET | `/api/v1/artworks/{artworkId}` | 아트워크 생성 상태 및 결과 조회 |

**Collection**

| Method | URL | 기능 |
| :-- | :-- | :-- |
| GET | `/api/v1/collections` | My Collection 목록 조회 |
| GET | `/api/v1/collections/{artworkId}` | 디지털 보증서 상세 조회 |
| GET | `/api/v1/user-products/{userProductId}/aftercare` | AS 상태 및 관리 방법 조회 |

**Recommendation**

| Method | URL | 기능 |
| :-- | :-- | :-- |
| GET | `/api/v1/users/{userId}/recommendations` | 등록 제품 기반 추천 상품 조회 |

상세 Request / Response는 [Notion](https://rural-pint-aeb.notion.site/Documents-3c15855575d780489227c26c5d9363f6?source=copy_link)의 API 명세 문서에서 관리합니다.

</details>

<br>

## ERD

<div align="center">
  <img src="./docs/images/erd.png" width="700" alt="ERD">
</div>

| Table | 설명 |
| :-- | :-- |
| `users` | Google OAuth 기반 사용자 정보 |
| `products` | MCM 제품 기본 정보 |
| `product_serials` | 제품별 시리얼 정보 |
| `user_products` | 사용자가 등록한 제품 |
| `purchase_stories` | 제품 구매 사연 |
| `story_emotions` | 구매 사연에 선택한 감정 |
| `artwork_certificates` | AI 디지털 아트워크 보증서 |
| `care_guides` | 카테고리별 제품 관리 가이드 |
| `care_guide_items` | 관리 가이드 상세 항목 |
| `product_recommendations` | 제품 간 추천 관계 |

<br>

## 시작하기

**Requirements**: Java 25, Node.js 20+, npm (운영 DB는 PostgreSQL)

```bash
git clone https://github.com/chae-ring/2026_LIKELION_HACKATHON.git
cd 2026_LIKELION_HACKATHON
```

**Frontend**

```bash
cd frontend
npm install
npm run dev
```

**Backend** (기본 `local` 프로필은 H2 인메모리 DB로 실행됩니다)

```bash
cd backend
./gradlew bootRun        # Windows: gradlew.bat bootRun
```

**Environment Variables**

```env
# Database (운영)
DB_URL=
DB_USERNAME=
DB_PASSWORD=

# Google OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# JWT
JWT_SECRET=

# AI
AI_API_KEY=
```

> API Key, Client Secret 등 민감 정보는 Repository에 Commit하지 않습니다.

<br>

## MVP 범위

| 포함 | 제외 |
| :-- | :-- |
| Google OAuth 로그인 | 실제 MCM 정품 인증 |
| 시리얼 넘버 기반 제품 등록 | 실제 AS 접수 및 수선 예약 |
| 구매 사연 입력과 감정 선택 | 개인별 보증 기간 자동 검증 |
| AI 디지털 아트워크 생성, 상태 조회, 재시도·대체 아트워크 | 실시간 재고 및 가격 조회 |
| My Collection 저장·조회, 디지털 보증서 상세 | 실시간 신상품 데이터 수집 |
| AS 상태·만료 예정 안내, 카테고리별 관리 방법 | 실시간 3D 제품 조작 |
| 등록 제품 기반 상품 추천과 AI 추천 이유 | 보증서 외부 공유 |
| 추천 상품 상세 페이지 연결 | 다중 사용자 실시간 동기화 |

<br>

## Team

| 이름 | 역할 | 담당 |
| :-- | :-- | :-- |
| [chae-ring](https://github.com/chae-ring) | Backend | Authentication, Product |
| [junsu02](https://github.com/junsu02) | Backend | Artwork, Recommendation |
| [wowuwewn](https://github.com/wowuwewn) | Backend | Collection |
| [hyoddi](https://github.com/hyoddi) | Frontend | 상품 등록 및 아트워크 생성 UI |
| [waterbell0329](https://github.com/waterbell0329) | Frontend | 컬렉션 등록 및 조회 UI |

<br>

## Git Convention

```text
main
 ├── feature/{issue-number}-{feature}
 └── fix/{issue-number}-{feature}
```

| Type | 설명 |
| :-- | :-- |
| `feat` | 새로운 기능 추가 |
| `fix` | 버그 수정 |
| `refactor` | 코드 리팩토링 |
| `docs` | 문서 수정 |
| `test` | 테스트 코드 |
| `chore` | 설정 및 기타 작업 |

<br>

<div align="center">

**당신의 첫 MCM, 그 순간을 작품으로.**

</div>
