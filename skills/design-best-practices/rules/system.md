---
title: 디자인 시스템 생성
category: Design System
priority: 1
tags: design-system, tokens, components, layout, typography, color
---

# 디자인 시스템 생성

프로젝트를 위한 포괄적인 디자인 시스템을 처음부터 생성합니다. 타이포그래피, 컬러, 스페이싱, 컴포넌트 규칙을 하나의 통일된 시스템으로 구축합니다.

## 적용 대상
스킬 호출 시 전달된 파일/패턴

## 실행 흐름

**반드시 아래 순서대로 진행하세요:**

### Step 1: 디자인 방향성 선택

AskUserQuestion 도구를 사용하여 유저에게 3가지 질문을 동시에 제시합니다.

질문 1: "프로젝트에 적용할 2026 그래픽 디자인 트렌드를 선택하세요."
header: "Design Trend"
multiSelect: true (복수 선택 가능)
options:
- label: "Neo-Minimalism (네오 미니멀리즘)"
  description: "불필요한 요소를 극도로 줄이되, 타이포그래피와 여백으로 세련됨을 표현. SaaS, 포트폴리오에 적합"
- label: "Retro-Futurism (레트로 퓨처리즘)"
  description: "과거의 노스탈지아와 미래적 요소를 결합. 크리에이티브, 엔터테인먼트에 적합"
- label: "Sustainability (지속가능성)"
  description: "자연 소재 텍스처, 어스톤, 친환경 메시지. ESG, 친환경 브랜드에 적합"
- label: "Whitespace Maximalism (여백 극대화)"
  description: "대담한 여백과 소수의 강렬한 요소. 럭셔리, 프리미엄 브랜드에 적합"

질문 2: "적용할 디자인 미학 원칙을 선택하세요."
header: "Aesthetics"
multiSelect: true (복수 선택 가능)
options:
- label: "KANSO (간소) — 심플"
  description: "불필요한 요소를 제거하고 본질에 집중. 미니멀 인터페이스, 단순한 구조"
- label: "MA (마) — 여백"
  description: "여백을 적극적 디자인 요소로 활용. 콘텐츠 사이에 호흡과 여유 부여"
- label: "FUKINSEI (불균형) — 비대칭"
  description: "의도적 비대칭으로 시각적 흥미와 역동성 생성. 크리에이티브 레이아웃"
- label: "WABI-SABI (와비사비) — 불완전함"
  description: "핸드메이드 텍스처, 유기적 형태. 인간적이고 따뜻한 디자인"

질문 3: "컬러 팔레트 트렌드를 선택하세요."
header: "Color Trend"
multiSelect: false
options:
- label: "Terracotta (따뜻한 어스톤)"
  description: "#C05E3C 계열 — F&B, 라이프스타일"
- label: "Botanical Green (자연 친화)"
  description: "#4A7C59 계열 — 친환경, 헬스케어"
- label: "Neutral (미니멀 뉴트럴)"
  description: "#B8A99A 계열 — SaaS, 포트폴리오"
- label: "Blue (신뢰/안정)"
  description: "#3D5A80 계열 — 금융, 테크"

### Step 2: 선택 결과 반영

유저가 선택한 트렌드, 미학 원칙, 컬러를 조합하여 디자인 시스템의 방향성을 결정합니다.
- 선택한 트렌드에 맞는 타이포그래피, 스페이싱, 그림자, 애니메이션 톤 조절
- 선택한 미학 원칙을 레이아웃과 컴포넌트 설계에 반영
- 선택한 컬러 트렌드로 전체 팔레트 생성
- "Other" 선택 시 유저 입력값을 존중

### Step 3: 디자인 시스템 구현

아래 구성 요소에 따라 코드를 생성합니다.

---

## 시스템 구성 요소

### 1. Design Tokens (디자인 토큰)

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

### 2. 컴포넌트 규칙

#### 버튼
- 최소 높이: 44px, 좌우 패딩: 24px
- Primary(solid), Secondary(outline), Ghost(text)
- 4가지 상태: default, hover, active, disabled

#### 입력 필드
- 높이: 44px, 패딩: 12px 16px
- 라벨: 필드 위에 배치
- 상태: default, focus, error, disabled
- 에러 메시지: 필드 아래, 빨간색

#### 카드
- 패딩: 16px 또는 24px
- border-radius: Large (12px)
- 그림자: Medium
- 호버: 그림자 증가 + translateY(-2px)

#### 아바타
- 크기: 24, 32, 40, 48, 64px
- Fallback: 이니셜 텍스트 또는 기본 아이콘
- border-radius: Full (원형)

#### Empty State
- 일러스트/아이콘 + 설명 텍스트 + CTA 버튼
- 중앙 정렬, 여유로운 패딩

### 3. 레이아웃 시스템

#### Grid
```
Mobile:  1 column,  16px gap, 16px padding
Tablet:  2 columns, 24px gap, 24px padding
Desktop: 3-4 columns, 32px gap, 32px padding
Max width: 1200px, centered
```

#### 내비게이션
```
Web Nav Bar: 높이 64px, 로고 40px, 메뉴 폰트 16px, 아이템 간격 24px
사이드바 (펼침): 너비 240-280px, 메뉴 높이 44-48px
사이드바 (접힘): 너비 64-72px, 호버 툴팁
모바일 Nav: 높이 56px, 터치 영역 44×44px
```

### 4. 접근성 기준

- 텍스트 대비: WCAG AA 4.5:1 (일반), 3:1 (큰 텍스트)
- 터치 영역: 최소 44×44px
- 폰트 최소 크기: 12px
- 색상만으로 정보 전달 금지
- 토글/선택 요소: 텍스트 레이블 필수
- 포커스 표시: 2px solid outline, offset 2px
- aria 속성: 모든 인터랙티브 요소에 적용

### 5. 반응형 브레이크포인트

```
sm:  640px   (모바일 가로)
md:  768px   (태블릿)
lg:  1024px  (데스크톱)
xl:  1280px  (와이드)
2xl: 1536px  (초와이드)
```

### 6. 디자인 미학 원칙 (Step 1 선택 결과 반영)

유저가 선택한 미학 원칙을 아래 가이드에 따라 적용합니다:

- **KANSO (간소)**: 컴포넌트 수 최소화, 장식 요소 제거, 기능에 집중한 UI. border/shadow 사용 절제, 색상 수 3-4개로 제한
- **MA (마)**: 섹션 간 간격을 기본보다 1.5-2배 확대, 콘텐츠 밀도를 낮추고 여백 비율 40%+ 확보, line-height 1.6-1.8
- **FUKINSEI (불균형)**: 비대칭 그리드(예: 2fr 1fr), 요소를 의도적으로 offset 배치, 정렬 축을 다양하게 활용하되 시각적 균형은 유지
- **WABI-SABI (와비사비)**: 유기적 border-radius(불균일), 텍스처 배경, 핸드라이팅 폰트 악센트, 완벽한 정렬에서 약간 벗어난 자연스러움

## 산출물

프로젝트 기술 스택에 맞춰 아래 파일들을 생성:

1. **토큰 파일**: CSS custom properties 또는 JS/TS 토큰
2. **글로벌 스타일**: reset, base styles, utility classes
3. **컴포넌트 스타일**: 각 컴포넌트별 스타일 코드
4. **다크 모드**: 라이트/다크 전환 시스템
5. **반응형**: 미디어 쿼리 및 브레이크포인트

프로젝트에 이미 스타일링 프레임워크(Tailwind, styled-components 등)가 있으면 해당 방식에 맞춰 구현합니다.
