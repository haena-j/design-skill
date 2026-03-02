# Design Best Practices

**Version 1.1.0**
jeonghyeyoon

> **Note:**
> 이 문서는 에이전트와 LLM이 UI/UX 코드를 생성, 리뷰, 리팩토링할 때
> 따라야 하는 디자인 가이드라인입니다. 사람도 참고할 수 있지만,
> AI 지원 워크플로우의 일관성과 자동화에 최적화되어 있습니다.

---

## Abstract

UI/UX 디자인 품질을 보장하기 위한 포괄적인 베스트 프랙티스 가이드. 9개 룰을 5개 카테고리(Design System, Foundation, Components, Responsive, Quality)로 분류하여 디자인 시스템 구축부터 배포 전 품질 검증까지 전 과정을 다룹니다. 각 룰에는 구체적인 수치 규칙, CSS 구현 예제, 산출물 목록이 포함됩니다.

---

## Table of Contents

1. [디자인 시스템 생성](#1-디자인-시스템-생성) — **Priority 1: Design System**
   - 1.1 [Design Tokens](#11-design-tokens)
   - 1.2 [컴포넌트 규칙](#12-컴포넌트-규칙)
   - 1.3 [레이아웃 시스템](#13-레이아웃-시스템)
   - 1.4 [접근성 기준](#14-접근성-기준)
   - 1.5 [반응형 브레이크포인트](#15-반응형-브레이크포인트)
   - 1.6 [디자인 미학 원칙](#16-디자인-미학-원칙)
2. [컬러 시스템 설계](#2-컬러-시스템-설계) — **Priority 2: Foundation**
   - 2.1 [3단계 색상 위계](#21-3단계-색상-위계)
   - 2.2 [트렌드 팔레트 레퍼런스](#22-트렌드-팔레트-레퍼런스)
   - 2.3 [시맨틱 컬러](#23-시맨틱-컬러)
   - 2.4 [뉴트럴 스케일](#24-뉴트럴-스케일)
   - 2.5 [다크 모드](#25-다크-모드)
   - 2.6 [WCAG 접근성](#26-wcag-접근성)
3. [타이포그래피 시스템 설계](#3-타이포그래피-시스템-설계) — **Priority 2: Foundation**
   - 3.1 [위계 구조](#31-위계-구조)
   - 3.2 [타입 스케일](#32-타입-스케일)
   - 3.3 [폰트 제한](#33-폰트-제한)
   - 3.4 [행간 & 자간](#34-행간--자간)
   - 3.5 [반응형 타이포그래피](#35-반응형-타이포그래피)
4. [레이아웃 & 그리드 시스템](#4-레이아웃--그리드-시스템) — **Priority 2: Foundation**
   - 4.1 [8pt 그리드 시스템](#41-8pt-그리드-시스템)
   - 4.2 [그리드 유형](#42-그리드-유형)
   - 4.3 [반응형 브레이크포인트](#43-반응형-브레이크포인트)
   - 4.4 [컨테이너 규칙](#44-컨테이너-규칙)
5. [UI 컴포넌트 설계](#5-ui-컴포넌트-설계) — **Priority 3: Components**
   - 5.1 [기본 수치 규칙](#51-기본-수치-규칙)
   - 5.2 [시각적 위계](#52-시각적-위계)
   - 5.3 [상태 관리](#53-상태-관리)
   - 5.4 [Fallback UI](#54-fallback-ui)
   - 5.5 [폼 설계](#55-폼-설계)
   - 5.6 [카드 컴포넌트](#56-카드-컴포넌트)
   - 5.7 [애니메이션 가이드](#57-애니메이션-가이드)
   - 5.8 [Glassmorphism 가이드](#58-glassmorphism-가이드)
6. [내비게이션 & 메뉴 설계](#6-내비게이션--메뉴-설계) — **Priority 3: Components**
   - 6.1 [유형 선택 가이드](#61-유형-선택-가이드)
   - 6.2 [상세 사이즈 가이드](#62-상세-사이즈-가이드)
   - 6.3 [사이드바 설계 원칙](#63-사이드바-설계-원칙)
   - 6.4 [공통 규칙](#64-공통-규칙)
7. [반응형 디자인 최적화](#7-반응형-디자인-최적화) — **Priority 4: Responsive**
   - 7.1 [브레이크포인트 통합 레퍼런스](#71-브레이크포인트-통합-레퍼런스)
   - 7.2 [소셜 미디어 콘텐츠 사이즈](#72-소셜-미디어-콘텐츠-사이즈)
8. [디자인 품질 검증](#8-디자인-품질-검증) — **Priority 5: Quality**
   - 8.1 [9개 검증 영역 (48개 항목)](#81-9개-검증-영역)
9. [접근성 & UX 감사](#9-접근성--ux-감사) — **Priority 5: Quality**
   - 9.1 [시각적 접근성](#91-시각적-접근성)
   - 9.2 [인터랙션 접근성](#92-인터랙션-접근성)
   - 9.3 [UX 패턴 감사](#93-ux-패턴-감사)

---

## 1. 디자인 시스템 생성

**Priority: 1 — Design System**

프로젝트를 위한 포괄적인 디자인 시스템을 처음부터 생성합니다. 타이포그래피, 컬러, 스페이싱, 컴포넌트 규칙을 하나의 통일된 시스템으로 구축합니다.

### 1.1 Design Tokens

#### Typography

```
폰트: 최대 2종 (제목용 + 본문용)
스케일: 비율 1.4 기준 (11, 16, 22, 31, 44, 61, 86px)
행간: 제목 1.2, 본문 1.5, 캡션 1.4
자간: 제목 -0.3px, 본문 0
굵기: Regular(400), Medium(500), Bold(700)
```

#### Color

```
Brand: Primary, Secondary, Accent
Semantic: Success, Warning, Error, Info
Neutral: Gray 50-950 (50 단위)
Surface: Background, Card, Overlay
Text: Primary, Secondary, Disabled, Inverse
Border: Default, Focus, Error
```

#### Spacing (8pt Grid)

```
4, 8, 16, 24, 32, 48, 64, 96px
```

#### Border Radius

```
Small: 4px (태그, 배지)
Medium: 8px (버튼, 입력 필드)
Large: 12px (카드, 모달)
XLarge: 16px (큰 카드, 팝업)
Full: 9999px (원형, 필)
```

#### Shadow

```
Small: 0 1px 2px rgba(0,0,0,0.05)
Medium: 0 4px 6px rgba(0,0,0,0.07)
Large: 0 10px 15px rgba(0,0,0,0.1)
XLarge: 0 20px 25px rgba(0,0,0,0.15)
```

#### Animation

```
Duration: Fast 200ms, Normal 300ms, Slow 500ms
Easing: Standard cubic-bezier(0.4, 0, 0.2, 1)
```

### 1.2 컴포넌트 규칙

- **버튼**: 최소 높이 44px, 좌우 패딩 24px. Primary(solid), Secondary(outline), Ghost(text). 4가지 상태: default, hover, active, disabled
- **입력 필드**: 높이 44px, 패딩 12px 16px. 라벨은 필드 위. 상태: default, focus, error, disabled
- **카드**: 패딩 16px/24px, border-radius 12px, 그림자 Medium, 호버 시 그림자 증가 + translateY(-2px)
- **아바타**: 크기 24/32/40/48/64px, Fallback 이니셜 또는 기본 아이콘, border-radius Full
- **Empty State**: 일러스트/아이콘 + 설명 텍스트 + CTA 버튼, 중앙 정렬

### 1.3 레이아웃 시스템

```
Mobile:  1 column,  16px gap, 16px padding
Tablet:  2 columns, 24px gap, 24px padding
Desktop: 3-4 columns, 32px gap, 32px padding
Max width: 1200px, centered

Web Nav Bar: 높이 64px, 로고 40px, 메뉴 폰트 16px, 아이템 간격 24px
사이드바 (펼침): 너비 240-280px, 메뉴 높이 44-48px
사이드바 (접힘): 너비 64-72px, 호버 툴팁
모바일 Nav: 높이 56px, 터치 영역 44×44px
```

### 1.4 접근성 기준

- 텍스트 대비: WCAG AA 4.5:1 (일반), 3:1 (큰 텍스트)
- 터치 영역: 최소 44×44px
- 폰트 최소 크기: 12px
- 색상만으로 정보 전달 금지
- 토글/선택 요소: 텍스트 레이블 필수
- 포커스 표시: 2px solid outline, offset 2px
- aria 속성: 모든 인터랙티브 요소에 적용

### 1.5 반응형 브레이크포인트

```
sm:  640px   (모바일 가로)
md:  768px   (태블릿)
lg:  1024px  (데스크톱)
xl:  1280px  (와이드)
2xl: 1536px  (초와이드)
```

### 1.6 디자인 미학 원칙

- **KANSO (간소)**: 컴포넌트 수 최소화, 장식 요소 제거, 기능에 집중한 UI. border/shadow 사용 절제, 색상 수 3-4개로 제한
- **MA (마)**: 섹션 간 간격을 기본보다 1.5-2배 확대, 콘텐츠 밀도를 낮추고 여백 비율 40%+ 확보, line-height 1.6-1.8
- **FUKINSEI (불균형)**: 비대칭 그리드(예: 2fr 1fr), 요소를 의도적으로 offset 배치, 정렬 축을 다양하게 활용하되 시각적 균형은 유지
- **WABI-SABI (와비사비)**: 유기적 border-radius(불균일), 텍스처 배경, 핸드라이팅 폰트 악센트, 완벽한 정렬에서 약간 벗어난 자연스러움

---

## 2. 컬러 시스템 설계

**Priority: 2 — Foundation**

프로젝트에 체계적인 컬러 시스템을 설계하고 구현합니다.

### 2.1 3단계 색상 위계

- **Main Color**: 브랜드 아이덴티티, CTA 버튼, 주요 강조 (전체 색상의 60%)
- **Sub Color**: 보조 요소, 섹션 구분, 배경 변화 (전체의 30%)
- **Accent Color**: 알림, 배지, 특별 강조 (전체의 10%)

### 2.2 트렌드 팔레트 레퍼런스

- **Terracotta**: Main #C05E3C, Light #E8A98C, Dark #8B3A20, Accent #F4D5C4
- **Blush/Rose**: Main #E8B4B8, Light #F5D5D8, Dark #C78E92, Accent #FFF0F1
- **Neutral**: Main #B8A99A, Light #D9CFC5, Dark #8A7D70, Accent #F0EBE5
- **Botanical Green**: Main #4A7C59, Light #7DB893, Dark #2D5A3A, Accent #E8F5ED
- **Blue**: Main #3D5A80, Light #6B8DB5, Dark #1F3A5C, Accent #E8F0FA

### 2.3 시맨틱 컬러

```
Success:  #22C55E 계열 (초록)
Warning:  #F59E0B 계열 (노랑/주황)
Error:    #EF4444 계열 (빨강)
Info:     #3B82F6 계열 (파랑)
```

### 2.4 뉴트럴 스케일

```
50:  배경 (가장 밝은)        500: 보조 텍스트
100: 보조 배경              600: 아이콘
200: 보더, 구분선           700: 본문 텍스트
300: 비활성 요소            800: 제목 텍스트
400: 플레이스홀더 텍스트     900: 가장 진한 텍스트
                           950: 거의 검정
```

### 2.5 다크 모드

- 배경: 순수 검정(#000) 대신 약간 밝은 다크(#0F172A, #1E293B 등) 사용
- 텍스트: 순백(#FFF) 대신 약간 어두운 흰색(#F1F5F9, #E2E8F0 등)
- Main/Accent 색상: 채도를 약간 낮추거나 밝기를 올려 눈의 피로 감소

### 2.6 WCAG 접근성

- 일반 텍스트 대비: **4.5:1 이상** (AA)
- 큰 텍스트(18px+ bold 또는 24px+) 대비: **3:1 이상**
- 색상만으로 정보 전달 금지 → 텍스트, 아이콘, 모양 병용
- 라이트/다크 모드 모두에서 대비 기준 충족 확인

**구현 예제:**

```css
:root {
  --color-primary: #...;
  --color-primary-light: #...;
  --color-primary-dark: #...;
  --color-secondary: #...;
  --color-accent: #...;
  --color-success: #...;
  --color-warning: #...;
  --color-error: #...;
  --color-info: #...;
  --color-gray-50: #...;
  /* ... 50 단위로 950까지 */
  --color-bg: var(--color-gray-50);
  --color-surface: #fff;
  --color-text-primary: var(--color-gray-900);
  --color-text-secondary: var(--color-gray-500);
  --color-border: var(--color-gray-200);
}

@media (prefers-color-scheme: dark) {
  :root {
    --color-bg: var(--color-gray-950);
    --color-surface: var(--color-gray-900);
    --color-text-primary: var(--color-gray-50);
    --color-text-secondary: var(--color-gray-400);
    --color-border: var(--color-gray-700);
  }
}
```

---

## 3. 타이포그래피 시스템 설계

**Priority: 2 — Foundation**

프로젝트에 일관된 타이포그래피 시스템을 설계하고 코드로 구현합니다.

### 3.1 위계 구조

4단계 위계로 사용자가 읽어야 하는 순서를 정의:

- **Title**: 가장 눈에 띄는 요소, 페이지당 1개
- **Subtitle**: 섹션 구분, Title과 명확한 크기 차이
- **Body**: 핵심 내용 전달, 가독성 최우선
- **Caption**: 부가 정보, 날짜, 태그 등

### 3.2 타입 스케일

비율 1.4, 16px 기본 크기 기준:

```
Caption:  11px  (0.6875rem)
Body:     16px  (1rem)       ← 기준
Subtitle: 22px  (1.375rem)
Heading3: 31px  (1.9375rem)
Heading2: 44px  (2.75rem)
Heading1: 61px  (3.8125rem)
Display:  86px  (5.375rem)
```

### 3.3 폰트 제한

- 전체 프로젝트에서 **최대 2종 폰트** (제목용 + 본문용)
- 굵기는 폰트당 **1-2개** (Regular, Bold 또는 Medium, Bold)
- 3종 이상 혼용 금지

### 3.4 행간 & 자간

- **제목**: letter-spacing -0.3px, line-height 120% (1.2)
- **본문**: line-height 1.5 이상 (150%)
- **캡션**: line-height 1.4

### 3.5 반응형 타이포그래피

```
Desktop (1200px+): font-size 기준 1.2rem (19.2px)
Tablet  (768px+):  font-size 기준 1rem   (16px)
Mobile  (~767px):  font-size 기준 0.875rem (14px)
```

**구현 예제:**

```css
:root {
  --font-heading: '제목용 폰트', sans-serif;
  --font-body: '본문용 폰트', sans-serif;
  --text-caption: 0.6875rem;
  --text-body: 1rem;
  --text-subtitle: 1.375rem;
  --text-h3: 1.9375rem;
  --text-h2: 2.75rem;
  --text-h1: 3.8125rem;
  --text-display: 5.375rem;
  --leading-tight: 1.2;
  --leading-normal: 1.5;
  --leading-relaxed: 1.6;
  --tracking-tight: -0.3px;
  --tracking-normal: 0;
  --weight-regular: 400;
  --weight-medium: 500;
  --weight-bold: 700;
}
```

---

## 4. 레이아웃 & 그리드 시스템

**Priority: 2 — Foundation**

프로젝트에 체계적인 레이아웃과 그리드 시스템을 설계하고 구현합니다.

### 4.1 8pt 그리드 시스템

모든 간격(margin, padding, gap)은 **8의 배수**로 설정:

```
4px   - 아이콘 내부 간격 (예외적으로 4px 허용)
8px   - 최소 간격, 인라인 요소 간격
16px  - 기본 간격, 컴포넌트 내부 패딩
24px  - 섹션 내 요소 간격
32px  - 섹션 간 간격
48px  - 대형 섹션 구분
64px  - 페이지 레벨 간격
96px  - 히어로/랜딩 섹션 간격
```

### 4.2 그리드 유형

- **Offset Column 그리드**: 히어로 섹션, 스토리텔링. 의도적 블리드와 비대칭 배치
- **Modular Square 그리드**: 포트폴리오, 갤러리. `repeat(auto-fill, minmax(Xpx, 1fr))`
- **Vertical Rhythm 그리드**: 에디토리얼, 텍스트 중심. 높이와 간격이 기본 단위의 배수
- **Golden Ratio 분할**: 2단 레이아웃. 콘텐츠 62% / 사이드바 38%. `1.618fr 1fr`

### 4.3 반응형 브레이크포인트

```
Mobile:    ~767px    (1 column, 16px padding)
Tablet:    768~1023px (2 column, 24px padding)
Desktop:   1024~1439px (3-4 column, 32px padding)
Wide:      1440px+   (max-width 제한, 중앙 정렬)
```

### 4.4 컨테이너 규칙

- 최대 너비: 1200px 또는 1440px
- 좌우 패딩: Mobile 16px, Tablet 24px, Desktop 32px+
- 구텐베르크 원칙: 중요 콘텐츠 → 좌측 상단, CTA → 우측 하단

**구현 예제:**

```css
:root {
  --space-1: 0.25rem;  /* 4px */
  --space-2: 0.5rem;   /* 8px */
  --space-3: 1rem;     /* 16px */
  --space-4: 1.5rem;   /* 24px */
  --space-5: 2rem;     /* 32px */
  --space-6: 3rem;     /* 48px */
  --space-7: 4rem;     /* 64px */
  --space-8: 6rem;     /* 96px */
  --container-max: 1200px;
  --container-padding: var(--space-3);
}

@media (min-width: 768px) {
  :root { --container-padding: var(--space-4); }
}

@media (min-width: 1024px) {
  :root { --container-padding: var(--space-5); }
}
```

---

## 5. UI 컴포넌트 설계

**Priority: 3 — Components**

디자인 원칙에 기반한 고품질 UI 컴포넌트를 설계하고 구현합니다.

### 5.1 기본 수치 규칙

- 8pt 그리드 시스템: 모든 간격은 8의 배수
- 최소 터치 영역: 44×44px
- 최소 폰트 크기: 12px
- border-radius: 컴포넌트 크기에 비례

### 5.2 시각적 위계

- **메인 CTA**: solid 스타일, 브랜드 컬러, 가장 눈에 띄는 위치
- **보조 버튼**: ghost/outline 스타일
- **텍스트 링크**: underline 또는 브랜드 컬러 텍스트
- 한 화면에 CTA는 1개만

### 5.3 상태 관리

모든 인터랙티브 컴포넌트에 4가지 상태:

- **Default**: 기본 상태
- **Hover**: 배경 밝기 변화 또는 그림자 추가
- **Active/Pressed**: 크기 살짝 축소(scale 0.98) 또는 배경 어둡게
- **Disabled**: 투명도 50%, 커서 not-allowed

### 5.4 Fallback UI

- **아바타**: 이미지 없을 때 이니셜 또는 기본 아이콘
- **이미지**: 로드 실패 시 플레이스홀더 배경 + 아이콘
- **Empty State**: 안내 메시지 + 일러스트 + CTA

### 5.5 폼 설계

- 단일 컬럼 레이아웃 (완료율 향상)
- 라벨은 입력 필드 위에 배치
- 에러 메시지는 필드 바로 아래, 빨간색
- 성공 상태: 초록 체크 아이콘
- 관련 필드 그룹핑
- 전화번호: 자동 하이픈 포맷

### 5.6 카드 컴포넌트

- 동일 컨테이너 너비 기준 정렬
- 내부 패딩 일관: 16px 또는 24px
- border-radius 일관된 비율 체계
- 호버 시 미세한 그림자 증가 또는 translateY(-2px)

### 5.7 애니메이션 가이드

**타이밍:**

```
빠른: 200ms | 일반: 500-800ms | 느린: 800ms+
```

**원칙:**

1. 목적 우선 (피드백, 가이드, 상태 표현)
2. 한 번에 하나의 속성만 애니메이션
3. 미세한 움직임 > 과한 효과
4. Lottie/dotLottie 권장, GIF 대신 CSS/SVG

**이징:**

```css
--ease-standard: cubic-bezier(0.4, 0, 0.2, 1);
--ease-decelerate: cubic-bezier(0, 0, 0.2, 1);
--ease-accelerate: cubic-bezier(0.4, 0, 1, 1);
--ease-bounce: cubic-bezier(0.34, 1.56, 0.84, 1);
```

### 5.8 Glassmorphism 가이드

```css
.glass {
  background: rgba(255, 255, 255, 0.01);
  backdrop-filter: blur(76px);
  box-shadow:
    inset 0 4px 4px rgba(255, 255, 255, 0.25),
    -20px 100px 180px rgba(0, 0, 0, 0.1);
}
```

---

## 6. 내비게이션 & 메뉴 설계

**Priority: 3 — Components**

프로젝트에 적합한 내비게이션과 메뉴 시스템을 설계하고 구현합니다.

### 6.1 유형 선택 가이드

| 유형 | 적합한 경우 | 메뉴 항목 수 |
|------|------------|-------------|
| 하단 탭 바 | 모바일 앱, 핵심 기능 3-5개 | 3-5개 |
| 웹 상단 네비게이션 바 | 마케팅 사이트, 정보 사이트 | 4-7개 |
| 사이드바 (펼침) | 대시보드, 관리자 페이지 | 10개+ |
| 사이드바 (접힘) | 넓은 콘텐츠 영역 필요 | 10개+ |
| 햄버거 메뉴 | 모바일, 보조 메뉴 많음 | 제한 없음 |
| 메가 메뉴 | 이커머스, 대규모 카테고리 | 50개+ |

### 6.2 상세 사이즈 가이드

**웹 상단 네비게이션 바:** 로고 40px, 사이트명 20px, 메뉴 간격 24px, 메뉴 폰트 16px

**펼친 사이드바:** 너비 240-280px, 아이콘 20-24px, 메뉴 아이템 높이 44-48px, 폰트 14-16px

**접힌 사이드바:** 너비 64-72px, 호버 시 툴팁 필수

**모바일 네비게이션:** 로고 32px, 터치 영역 최소 44×44px

### 6.3 사이드바 설계 원칙

**구조:** 브랜딩 → 메인 내비게이션 → 서브 메뉴(2-3단계) → 접기/펼치기 토글 → 다크/라이트 토글 → CTA 카드

**활성 상태:** 색상 하이라이트 또는 왼쪽 액센트 바(3-4px), 배경색 변경

**반응형 전환:** Desktop 펼침 → Tablet 접힘(아이콘) → Mobile 드로어/오버레이

### 6.4 공통 규칙

- 모든 클릭/터치 영역: **최소 44×44px**
- 아이콘만 단독 사용 금지 → 텍스트 레이블 병행
- 접힌 상태에서는 호버 툴팁 필수
- 현재 활성 페이지가 시각적으로 즉시 식별 가능

---

## 7. 반응형 디자인 최적화

**Priority: 4 — Responsive**

프로젝트의 반응형 디자인을 점검하고 최적화합니다.
(개별 상세 규칙은 `layout.md`, `typography.md`, `nav.md` 참조)

### 7.1 브레이크포인트 통합 레퍼런스

| 브레이크포인트 | 컬럼 | 패딩 | 폰트 기준 | 내비게이션 |
|--------------|------|------|----------|-----------|
| xs (~639px) | 1 | 16px | 14px | 드로어/햄버거 |
| sm (640px+) | 1-2 | 16px | 14px | 드로어/햄버거 |
| md (768px+) | 2 | 24px | 16px | 접힌 사이드바 (64-72px) |
| lg (1024px+) | 3-4 | 32px | 19.2px | 펼친 사이드바 (240-280px) |
| xl (1280px+) | max-width | 32px+ | 19.2px | 펼친 사이드바 |

### 7.2 소셜 미디어 콘텐츠 사이즈 (Instagram)

- **Feed Post**: 4:5 (1080×1350px) 권장, 1:1 (1080×1080px) 정사각형
- **Reels**: 9:16 (1080×1920px), 안전 영역 상하 90-100px / 좌우 60-80px
- **Stories**: 9:16 (1080×1920px), 안전 영역 동일
- **공통**: 72 DPI+, 8MB 이하, 영상 24-60fps MP4/MOV

### 7.3 점검 항목

- 모든 브레이크포인트에서 레이아웃이 깨지지 않는다
- 320px 최소 너비에서 가로 스크롤이 없다
- 200% 확대에서도 콘텐츠 접근 가능
- 터치 영역이 모바일에서 44×44px 확보
- 이미지가 뷰포트 너비에 맞게 조절된다
- 내비게이션이 브레이크포인트에 따라 적절히 전환된다
- 폰트 크기가 디바이스에 맞게 반응한다

---

## 8. 디자인 품질 검증

**Priority: 5 — Quality**

프로젝트의 UI 코드를 종합적으로 평가합니다. 디자인 리뷰(점수 평가)와 런치 체크리스트(통과/미달 판정)를 하나의 프로세스로 수행합니다.

### 8.1 검증 영역 (9개, 48항목)

**1. 타이포그래피 (6항목):** 폰트 2종 제한, 4단계 위계, 스케일 1.4, 자간/행간, 반응형 폰트, 최소 12px

**2. 컬러 시스템 (5항목):** 3단계 위계, CSS 변수/토큰, 다크 모드, WCAG AA 4.5:1, 색상 의존 금지

**3. 레이아웃 & 그리드 (5항목):** 8pt 그리드, 컨테이너 최대 너비, 패딩(16/24/32px), 정렬 통일, 브레이크포인트

**4. 내비게이션 & 메뉴 (5항목):** 활성 페이지 표시, 아이콘+텍스트, 44×44px 클릭 영역, 모바일 반응형, 호버 툴팁

**5. CTA & 컴포넌트 (6항목):** 구텐베르크 CTA, solid/outline 구분, 버튼 4상태, Fallback UI, Empty State, border-radius 일관

**6. 폼 (5항목):** 단일 컬럼, 라벨 상단, 에러 메시지, 필드 그룹핑, 텍스트 레이블

**7. 접근성 (7항목):** WCAG AA 대비, 키보드 Tab, 포커스 표시, alt 텍스트, label 연결, 포커스 트랩, aria 속성

**8. 애니메이션 (4항목):** 목적 있는 애니메이션, 단일 속성, 적절한 타이밍(200/300/500ms), prefers-reduced-motion

**9. 성능 & 최적화 (4항목):** 이미지 최적화(WebP, lazy), 폰트 최적화(swap, subset), 불필요한 애니메이션 없음, CSS 변수 테마

### 8.2 출력 형식

**A. 점수 평가 (디자인 리뷰):** 각 영역 1-5점 (총 45점), ✅/⚠️/❌ 상태 표시

**B. 체크리스트 (런치 점검):** 통과/개선 필요/미달 (총 48항목), 미달 항목은 파일:라인과 수정 코드 포함

---

## 9. 접근성 & UX 감사

**Priority: 5 — Quality**

프로젝트의 UI 코드를 접근성과 UX 관점에서 상세하게 감사합니다.

### 9.1 시각적 접근성

- 색상 대비: 일반 텍스트 4.5:1, 큰 텍스트 3:1, 비텍스트 3:1 (WCAG AA)
- 색상 의존성: 에러/성공 상태에 아이콘+텍스트 병용, 토글에 텍스트 레이블
- 텍스트 가독성: 최소 12px, 본문 행간 1.5+, 제목-본문 크기 차이 1.4배+

### 9.2 인터랙션 접근성

- 터치/클릭: 최소 44×44px, 인접 영역 간 8px 간격
- 키보드: Tab 접근, 포커스 표시(2px solid outline), Enter/Space 활성화, Escape 닫기, 포커스 트랩
- ARIA: button/a 태그, alt 텍스트, label 연결, role="dialog", aria-expanded, aria-current, aria-live

### 9.3 UX 패턴 감사

- 내비게이션: 현재 위치 표시, 아이콘+텍스트, 메뉴 그룹핑, 호버 툴팁
- 폼: 단일 컬럼, 라벨 상단 배치, 실시간 유효성 검사, 필드 그룹핑
- 피드백: 로딩 상태, 구체적 에러 메시지, 성공 피드백, Empty State + CTA
- CTA: 구텐베르크 원칙, 메인/보조 위계, 한 화면 1개, 행동 지향적 문구

**출력 형식:** 등급(A/AA/AAA/미달), Critical/Warning/Info 분류, 파일:라인 위치 명시
