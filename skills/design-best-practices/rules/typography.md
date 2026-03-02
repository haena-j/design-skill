---
title: 타이포그래피 시스템 설계
category: Foundation
priority: 2
tags: typography, font, type-scale, line-height, responsive
---

# 타이포그래피 시스템 설계

프로젝트에 일관된 타이포그래피 시스템을 설계하고 코드로 구현합니다.

## 적용 대상
스킬 호출 시 전달된 파일/패턴

## 설계 원칙

### 1. 위계 구조 (4단계)
사용자가 읽어야 하는 순서를 먼저 정의하고, 그에 맞는 크기·굵기를 설정합니다:
- **Title**: 가장 눈에 띄는 요소, 페이지당 1개
- **Subtitle**: 섹션 구분, Title과 명확한 크기 차이
- **Body**: 핵심 내용 전달, 가독성 최우선
- **Caption**: 부가 정보, 날짜, 태그 등

### 2. 타입 스케일 (비율 1.4)
16px 기본 크기 기준:
```
Caption:  11px  (0.6875rem)
Body:     16px  (1rem)      ← 기준
Subtitle: 22px  (1.375rem)
Heading3: 31px  (1.9375rem)
Heading2: 44px  (2.75rem)
Heading1: 61px  (3.8125rem)
Display:  86px  (5.375rem)
```

### 3. 폰트 제한
- 전체 프로젝트에서 **최대 2종 폰트** (제목용 + 본문용)
- 굵기는 폰트당 **1-2개** (Regular, Bold 또는 Medium, Bold)
- 3종 이상 혼용 금지

### 4. 행간 & 자간
- **제목**: letter-spacing -0.3px, line-height 120% (1.2)
- **본문**: line-height 1.5 이상 (150%)
- **캡션**: line-height 1.4

### 5. 반응형
```
Desktop (1200px+): font-size 기준 1.2rem (19.2px)
Tablet  (768px+):  font-size 기준 1rem   (16px)
Mobile  (~767px):  font-size 기준 0.875rem (14px)
```

### 6. WCAG 대비
- 라이트 모드 제목: 대비 13.3:1 이상
- 라이트 모드 본문: 대비 7.4:1 이상
- 다크 모드에서도 동일 기준 적용
- 최소: AA 기준 일반 텍스트 4.5:1, 큰 텍스트 3:1

## 구현 방식

CSS custom properties로 타이포그래피 토큰을 생성하세요:

```css
:root {
  /* Font Family */
  --font-heading: '제목용 폰트', sans-serif;
  --font-body: '본문용 폰트', sans-serif;

  /* Type Scale (ratio 1.4, base 16px) */
  --text-caption: 0.6875rem;   /* 11px */
  --text-body: 1rem;            /* 16px */
  --text-subtitle: 1.375rem;    /* 22px */
  --text-h3: 1.9375rem;         /* 31px */
  --text-h2: 2.75rem;           /* 44px */
  --text-h1: 3.8125rem;         /* 61px */
  --text-display: 5.375rem;     /* 86px */

  /* Line Height */
  --leading-tight: 1.2;
  --leading-normal: 1.5;
  --leading-relaxed: 1.6;

  /* Letter Spacing */
  --tracking-tight: -0.3px;
  --tracking-normal: 0;

  /* Font Weight */
  --weight-regular: 400;
  --weight-medium: 500;
  --weight-bold: 700;
}
```

유틸리티 클래스 또는 컴포넌트 스타일로 확장하되, 프로젝트의 기존 스타일링 방식(CSS Modules, Tailwind, styled-components 등)에 맞춰 구현하세요.

## 산출물
1. 타이포그래피 토큰 정의 (CSS variables / design tokens)
2. 각 위계별 스타일 적용 코드
3. 반응형 미디어 쿼리
4. 실제 프로젝트 코드에 적용
