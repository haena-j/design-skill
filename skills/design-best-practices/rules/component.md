---
title: UI 컴포넌트 설계
category: Components
priority: 3
tags: component, ui, button, card, form, animation, glassmorphism
---

# UI 컴포넌트 설계

디자인 원칙에 기반한 고품질 UI 컴포넌트를 설계하고 구현합니다.

## 적용 대상
스킬 호출 시 전달된 파일/패턴

## 실행 흐름

**컴포넌트에 트렌드 스타일을 적용하려면, 구현 전에 아래 질문을 진행하세요:**

### Step 1: 스타일 트렌드 선택 (선택적)

컴포넌트에 트렌드 스타일 효과를 적용할지 AskUserQuestion으로 확인합니다.

질문: "컴포넌트에 적용할 스타일 효과를 선택하세요."
header: "Style Effect"
multiSelect: true (복수 선택 가능)
options:
- label: "없음 (기본 스타일)"
  description: "트렌드 효과 없이 깔끔한 기본 스타일로 구현"
- label: "Glassmorphism (글래스모피즘)"
  description: "반투명 배경 + blur + 미세한 보더. 카드, 모달, 내비게이션에 적합"
- label: "Soft Shadow (소프트 쉐도우)"
  description: "넓고 부드러운 그림자로 부유감 표현. 카드, 버튼에 적합"
- label: "Micro Animation (마이크로 인터랙션)"
  description: "호버/클릭 시 정교한 애니메이션 효과. 버튼, 토글, 아이콘에 적합"

유저가 Glassmorphism을 선택하면 → Glassmorphism 가이드 섹션 적용
유저가 Micro Animation을 선택하면 → 애니메이션 가이드 섹션을 확장 적용
유저가 "없음"을 선택하면 → 기본 설계 원칙만으로 구현

### Step 2: 구현

선택된 스타일 효과를 설계 원칙에 통합하여 코드를 생성합니다.

---

## 설계 원칙

### 1. 기본 수치 규칙
- 8pt 그리드 시스템: 모든 간격은 8의 배수 (4, 8, 16, 24, 32, 48, 64)
- 최소 터치 영역: 44×44px
- 최소 폰트 크기: 12px
- border-radius: 컴포넌트 크기에 비례 (큰 요소 = 큰 radius, 작은 요소 = 작은 radius)

### 2. 시각적 위계
- **메인 CTA**: solid 스타일, 브랜드 컬러, 가장 눈에 띄는 위치
- **보조 버튼**: ghost/outline 스타일
- **텍스트 링크**: underline 또는 브랜드 컬러 텍스트
- 한 화면에 CTA는 1개만 (명확한 행동 유도)

### 3. 상태 관리
모든 인터랙티브 컴포넌트에 4가지 상태 정의:
- **Default**: 기본 상태
- **Hover**: 배경 밝기 변화 또는 그림자 추가
- **Active/Pressed**: 크기 살짝 축소(scale 0.98) 또는 배경 어둡게
- **Disabled**: 투명도 50%, 커서 not-allowed

### 4. Fallback UI
- **아바타**: 이미지 없을 때 이니셜 또는 기본 아이콘 표시
- **이미지**: 로드 실패 시 플레이스홀더 배경 + 아이콘
- **Empty State**: 안내 메시지 + 일러스트 + CTA 포함
  - "아직 항목이 없습니다" + 행동 유도 버튼

### 5. 토글 & 선택 요소
- 토글: 텍스트 + 색상으로 상태 표시 (색상만으로 구분 금지)
- 체크박스/라디오: 선택 시 배경+체크 아이콘+텍스트 굵기 변화
- 선택/비선택 항목: 색상·배경·굵기·보더로 복합 구분

### 6. 폼 설계
- 단일 컬럼 레이아웃 (완료율 향상)
- 라벨은 입력 필드 위에 배치
- 에러 메시지는 필드 바로 아래, 빨간색 텍스트
- 성공 상태: 초록 체크 아이콘
- 관련 필드 그룹핑 (이름+이메일, 주소 정보 등)
- 전화번호: 자동 하이픈 포맷 적용

### 7. 카드 컴포넌트
- 동일 컨테이너 너비 기준 정렬
- 그림자 또는 보더로 영역 구분
- 내부 패딩 일관: 16px 또는 24px
- border-radius 일관된 비율 체계 유지
- 호버 시 미세한 그림자 증가 또는 y축 이동(-2px)

### 8. 소셜 프루프
- 별점 평균 + 리뷰 수를 구체적 수치로 표시 ("4.8 (2,847 reviews)")
- 로고, 통계, 사용자 후기를 신뢰 영역에 배치

## 애니메이션 가이드

### 타이밍
```
빠른/에너지 넘치는: 200ms
일반/표준: 500-800ms
느린/프리미엄 느낌: 800ms+
```

### 원칙
1. **목적 우선**: 피드백(클릭 반응), 가이드(방향 안내), 상태 표현(로딩/완료/에러)
2. **하나의 움직임**: 한 번에 하나의 속성만 애니메이션
3. **정제**: 미세한 움직임이 과한 효과보다 효과적
4. **경량화**: Lottie/dotLottie 포맷 권장, GIF 대신 CSS/SVG 애니메이션

### 이징(Easing)
```css
--ease-standard: cubic-bezier(0.4, 0, 0.2, 1);    /* 일반 전환 */
--ease-decelerate: cubic-bezier(0, 0, 0.2, 1);     /* 요소 등장 */
--ease-accelerate: cubic-bezier(0.4, 0, 1, 1);     /* 요소 퇴장 */
--ease-bounce: cubic-bezier(0.34, 1.56, 0.84, 1);  /* 탄성 효과 */
```

## Glassmorphism 가이드 (선택)
글래스 효과가 필요한 경우:
```css
.glass {
  background: rgba(255, 255, 255, 0.01);
  backdrop-filter: blur(76px);
  box-shadow:
    inset 0 4px 4px rgba(255, 255, 255, 0.25),
    -20px 100px 180px rgba(0, 0, 0, 0.1);
}
```

## 산출물
1. 컴포넌트 코드 (프로젝트 기술 스택에 맞춰)
2. 4가지 상태(default/hover/active/disabled) 스타일
3. Fallback UI 처리
4. 애니메이션/트랜지션 코드
5. 접근성 속성 (role, aria-label, aria-disabled 등)
