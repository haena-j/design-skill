---
name: design-best-practices
description: 디자인 시스템, 컬러, 타이포그래피, 레이아웃, 컴포넌트, 내비게이션, 반응형, 접근성, 품질 검증을 포괄하는 디자인 베스트 프랙티스 가이드. UI/UX 코드를 작성, 리뷰, 리팩토링할 때 사용합니다. 디자인 시스템 생성, 컴포넌트 설계, 접근성 감사, 디자인 리뷰, 런치 체크리스트 등의 작업에서 트리거됩니다.
license: MIT
metadata:
  author: jeonghyeyoon
  version: "1.1.0"
---

# Design Best Practices

UI/UX 디자인 품질을 보장하기 위한 포괄적인 베스트 프랙티스 가이드. 9개 룰을 5개 카테고리로 분류하여 디자인 시스템 구축부터 배포 전 품질 검증까지 전 과정을 다룹니다.

## When to Apply

아래 상황에서 이 가이드를 참조하세요:
- 새로운 디자인 시스템 또는 UI 컴포넌트를 생성할 때
- 컬러, 타이포그래피, 레이아웃 토큰을 설계할 때
- 내비게이션, 반응형 디자인을 구현할 때
- UI/UX 접근성 감사 또는 디자인 리뷰를 수행할 때
- 프로젝트 배포 전 디자인 품질을 최종 점검할 때

## Rule Categories by Priority

| Priority | Category | Rules | Description |
|----------|----------|-------|-------------|
| 1 | Design System | `system` | 디자인 시스템 생성 (토큰, 컴포넌트, 레이아웃 통합) |
| 2 | Foundation | `color`, `typography`, `layout` | 컬러·타이포·레이아웃 토큰 설계 |
| 3 | Components | `component`, `nav` | UI 컴포넌트·내비게이션 설계 |
| 4 | Responsive | `responsive` | 반응형 통합 레퍼런스·소셜 미디어 사이즈 |
| 5 | Quality | `quality-check`, `accessibility` | 품질 검증(리뷰+체크리스트)·접근성 감사 |

## Quick Reference

### 1. Design System (Priority 1)

- `system` - 디자인 시스템 생성: 토큰(타이포, 컬러, 스페이싱), 컴포넌트 규칙, 레이아웃, 접근성, 반응형을 하나의 통일된 시스템으로 구축

### 2. Foundation (Priority 2)

- `color` - 컬러 시스템 설계: Main/Sub/Accent 3단계 위계, 시맨틱 컬러, 뉴트럴 스케일, 다크 모드, WCAG 접근성
- `typography` - 타이포그래피 시스템 설계: 4단계 위계, 타입 스케일(비율 1.4), 폰트 제한, 행간/자간, 반응형
- `layout` - 레이아웃 & 그리드 시스템: 8pt 그리드, 그리드 유형 선택, 컨테이너 규칙, 구텐베르크 원칙

### 3. Components (Priority 3)

- `component` - UI 컴포넌트 설계: 시각적 위계, 상태 관리, Fallback UI, 폼 설계, 애니메이션, Glassmorphism
- `nav` - 내비게이션 & 메뉴 설계: 유형 선택 가이드, 사이즈 가이드, 사이드바 설계, 반응형 전환

### 4. Responsive (Priority 4)

- `responsive` - 반응형 통합 레퍼런스: 브레이크포인트별 레이아웃·타이포·내비 요약 테이블, 소셜 미디어 콘텐츠 사이즈 (상세 규칙은 layout/typography/nav 참조)

### 5. Quality (Priority 5)

- `quality-check` - 디자인 품질 검증: 9개 영역 점수 평가 + 48개 항목 체크리스트 (디자인 리뷰와 런치 점검 통합)
- `accessibility` - 접근성 & UX 감사: WCAG AA 기준, 키보드 접근성, ARIA 속성, UX 패턴 감사

## How to Use

개별 룰 파일에서 상세한 설명과 코드 예제를 확인하세요:

```
rules/system.md
rules/color.md
rules/quality-check.md
```

각 룰 파일에는 다음이 포함됩니다:
- 설계 원칙과 상세 가이드라인
- 구체적인 수치 규칙 (px, rem, 대비 비율 등)
- CSS 구현 예제
- 산출물 목록

## Full Compiled Document

전체 가이드가 하나로 합쳐진 문서: `AGENTS.md`
