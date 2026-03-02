---
title: 컬러 시스템 설계
category: Foundation
priority: 2
tags: color, palette, dark-mode, wcag, accessibility, tokens
---

# 컬러 시스템 설계

프로젝트에 체계적인 컬러 시스템을 설계하고 구현합니다.

## 적용 대상
스킬 호출 시 전달된 파일/패턴

## 실행 흐름

**반드시 아래 순서대로 진행하세요:**

### Step 1: 트렌드 컬러 팔레트 선택

AskUserQuestion 도구를 사용하여 유저에게 2026 트렌드 컬러 팔레트를 제시합니다.

질문: "프로젝트에 적용할 2026 트렌드 컬러 팔레트를 선택하세요."
header: "Color Trend"
multiSelect: true (복수 선택 가능)
options:
- label: "Terracotta (테라코타)"
  description: "#C05E3C 계열 — 따뜻하고 자연스러운 느낌. F&B, 라이프스타일, 인테리어 브랜드에 적합"
- label: "Blush/Rose (블러시/로즈)"
  description: "#E8B4B8 계열 — 부드러운 감성. 뷰티, 웰니스, 패션 브랜드에 적합"
- label: "Neutral (뉴트럴)"
  description: "#B8A99A 계열 — 미니멀하고 세련된 톤. SaaS, 포트폴리오, 미니멀 브랜드에 적합"
- label: "Botanical Green (보태니컬 그린)"
  description: "#4A7C59 계열 — 자연 친화적. 친환경, 헬스케어, 교육 브랜드에 적합"

두 번째 질문 (같은 AskUserQuestion 호출에 포함):
질문: "컬러 무드를 선택하세요."
header: "Color Mood"
multiSelect: false
options:
- label: "Vibrant (선명한)"
  description: "채도 높은 색상으로 에너지 넘치는 느낌. 스타트업, 크리에이티브 서비스"
- label: "Muted (차분한)"
  description: "채도 낮춘 톤다운 색상. 프리미엄, 미니멀 서비스"
- label: "Pastel (파스텔)"
  description: "밝고 부드러운 색상. 감성적, 여성 타겟 서비스"
- label: "Deep (딥톤)"
  description: "어둡고 깊은 색상. 럭셔리, 금융, 전문 서비스"

### Step 2: 선택 결과 반영

유저가 선택한 트렌드 팔레트와 무드를 조합하여 Main/Sub/Accent 컬러를 설계합니다.
- 유저가 "Other"를 선택하면 자유 입력값을 존중하여 반영합니다.
- 트렌드 팔레트를 선택하지 않으면 프로젝트 맥락에서 적합한 색상을 직접 제안합니다.

### Step 3: 컬러 시스템 구현

아래 설계 원칙에 따라 코드를 생성합니다.

---

## 설계 원칙

### 1. 3단계 색상 위계

- **Main Color**: 브랜드 아이덴티티, CTA 버튼, 주요 강조 (전체 색상의 60%)
- **Sub Color**: 보조 요소, 섹션 구분, 배경 변화 (전체의 30%)
- **Accent Color**: 알림, 배지, 특별 강조 (전체의 10%)

### 2. 트렌드 팔레트 레퍼런스 (Step 1 선택 결과 참조)

선택된 팔레트의 HEX 값을 기준으로 Main/Sub/Accent 변형을 생성합니다:
- **Terracotta**: Main #C05E3C, Light #E8A98C, Dark #8B3A20, Accent #F4D5C4
- **Blush/Rose**: Main #E8B4B8, Light #F5D5D8, Dark #C78E92, Accent #FFF0F1
- **Neutral**: Main #B8A99A, Light #D9CFC5, Dark #8A7D70, Accent #F0EBE5
- **Botanical Green**: Main #4A7C59, Light #7DB893, Dark #2D5A3A, Accent #E8F5ED
- **Blue**: Main #3D5A80, Light #6B8DB5, Dark #1F3A5C, Accent #E8F0FA

### 3. 시맨틱 컬러
기능적 의미를 가진 색상을 별도로 정의:
```
Success:  #22C55E 계열 (초록)
Warning:  #F59E0B 계열 (노랑/주황)
Error:    #EF4444 계열 (빨강)
Info:     #3B82F6 계열 (파랑)
```

### 4. 뉴트럴 스케일
Gray 스케일을 50~950 단계로 정의:
```
50:  배경 (가장 밝은)
100: 보조 배경
200: 보더, 구분선
300: 비활성 요소
400: 플레이스홀더 텍스트
500: 보조 텍스트
600: 아이콘
700: 본문 텍스트
800: 제목 텍스트
900: 가장 진한 텍스트
950: 거의 검정
```

### 5. 다크 모드
라이트 모드 색상의 다크 모드 대응을 반드시 포함:
- 배경: 순수 검정(#000) 대신 약간 밝은 다크(#0F172A, #1E293B 등) 사용
- 텍스트: 순백(#FFF) 대신 약간 어두운 흰색(#F1F5F9, #E2E8F0 등)
- Main/Accent 색상: 채도를 약간 낮추거나 밝기를 올려 눈의 피로 감소

### 6. WCAG 접근성
- 일반 텍스트 대비: **4.5:1 이상** (AA)
- 큰 텍스트(18px+ bold 또는 24px+) 대비: **3:1 이상**
- 색상만으로 정보 전달 금지 → 텍스트, 아이콘, 모양 병용
- 라이트/다크 모드 모두에서 대비 기준 충족 확인

## 구현 방식

CSS custom properties로 컬러 토큰 생성:

```css
:root {
  /* Brand Colors */
  --color-primary: #...;
  --color-primary-light: #...;
  --color-primary-dark: #...;
  --color-secondary: #...;
  --color-accent: #...;

  /* Semantic Colors */
  --color-success: #...;
  --color-warning: #...;
  --color-error: #...;
  --color-info: #...;

  /* Neutral Scale */
  --color-gray-50: #...;
  --color-gray-100: #...;
  /* ... 50 단위로 950까지 */

  /* Surface & Text */
  --color-bg: var(--color-gray-50);
  --color-surface: #fff;
  --color-text-primary: var(--color-gray-900);
  --color-text-secondary: var(--color-gray-500);
  --color-border: var(--color-gray-200);
}

/* Dark Mode */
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

## 산출물
1. 컬러 토큰 정의 (CSS variables / design tokens)
2. 라이트 + 다크 모드 전체 색상 세트
3. 시맨틱 컬러 정의
4. WCAG 대비 검증 결과
5. 프로젝트 코드에 적용
