---
title: 레이아웃 & 그리드 시스템 설계
category: Foundation
priority: 2
tags: layout, grid, spacing, 8pt-grid, responsive, container
---

# 레이아웃 & 그리드 시스템 설계

프로젝트에 체계적인 레이아웃과 그리드 시스템을 설계하고 구현합니다.

## 적용 대상
스킬 호출 시 전달된 파일/패턴

## 설계 원칙

### 1. 8pt 그리드 시스템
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

### 2. 그리드 유형 (목적에 따라 선택)

#### Offset Column 그리드
- 히어로 섹션, 스토리텔링 레이아웃에 적합
- 요소를 의도적으로 그리드 밖으로 블리드(bleed)시켜 시각적 임팩트 생성
- 콘텐츠를 좌우 비대칭으로 배치해 역동적 느낌

#### Modular Square 그리드
- 포트폴리오, 갤러리, 카드 레이아웃에 적합
- 동일 크기 모듈의 반복으로 균형감 있는 레이아웃
- CSS Grid의 `grid-template-columns: repeat(auto-fill, minmax(Xpx, 1fr))` 활용

#### Vertical Rhythm 그리드
- 에디토리얼, 텍스트 중심 페이지에 적합
- 모든 요소의 높이와 간격이 기본 단위(예: 8px)의 배수
- `line-height`와 `margin`이 동일 리듬을 공유

#### Golden Ratio (황금비) 분할
- 2단 레이아웃에 적합 (콘텐츠 : 사이드바 = 1.618 : 1)
- 메인 콘텐츠 약 62% / 사이드바 약 38%
- `grid-template-columns: 1.618fr 1fr` 또는 `3fr 2fr`

### 3. 반응형 브레이크포인트
```
Mobile:    ~767px    (1 column, 16px padding)
Tablet:    768~1023px (2 column, 24px padding)
Desktop:   1024~1439px (3-4 column, 32px padding)
Wide:      1440px+   (max-width 제한, 중앙 정렬)
```

### 4. 컨테이너 규칙
- 최대 너비: 1200px 또는 1440px (프로젝트 성격에 따라)
- 좌우 패딩: Mobile 16px, Tablet 24px, Desktop 32px+
- 모든 카드/컴포넌트는 동일 컨테이너 기준으로 정렬

### 5. 간격 일관성
구텐베르크 원칙(Z-패턴 시선 흐름)을 고려한 요소 배치:
- 중요 콘텐츠 → 좌측 상단
- CTA → 우측 하단 또는 콘텐츠 바로 아래
- 관련 요소는 가깝게, 무관한 요소는 멀리 (근접성 원칙)

## 구현 방식

```css
:root {
  /* Spacing Scale (8pt grid) */
  --space-1: 0.25rem;  /* 4px */
  --space-2: 0.5rem;   /* 8px */
  --space-3: 1rem;     /* 16px */
  --space-4: 1.5rem;   /* 24px */
  --space-5: 2rem;     /* 32px */
  --space-6: 3rem;     /* 48px */
  --space-7: 4rem;     /* 64px */
  --space-8: 6rem;     /* 96px */

  /* Container */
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

## 산출물
1. 스페이싱 토큰 정의
2. 그리드 시스템 코드 (CSS Grid / Flexbox)
3. 컨테이너 및 반응형 설정
4. 프로젝트 코드에 적용
