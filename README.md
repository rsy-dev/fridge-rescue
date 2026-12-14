# 냉장고구출 · Fridge Rescue

**먼저 쓸 재료로 오늘 한 끼.** 재료를 직접 기록하고, 날짜가 가까운 재료부터 확인한 뒤, 내장 집밥 레시피를 고르는 서버·계정 없는 하이브리드 앱을 계획합니다.

> 현재 상태: **설계·문서·정적 목업만 존재**합니다. 실행 가능한 앱, package.json, Android 프로젝트, APK, 배포 서비스는 아직 없습니다. 아래 기능은 개발 계획이며 구현 완료를 뜻하지 않습니다.

## 이름과 대상

| 한국어 / 영어 후보 | 판단 |
| --- | --- |
| **냉장고구출 / Fridge Rescue** | 냉장고와 재료 활용 목적이 분명해 추천. 저장소 이름 fridge-rescue와 일치 |
| 한끼구출 / Meal Rescue | 한 끼 선택에 집중하지만 재료 관리 의미는 약함 |
| 남김한끼 / Leftover Plate | 기억하기 쉬우나 조리된 잔반만 다룬다는 오해 가능 |
| 냉장고한끼 / Fridge to Plate | 흐름이 직관적이나 설명형 이름 |
| 알뜰한끼 / Savvy Supper | 절약 동기가 분명하나 할인·배달 서비스와 혼동 가능 |

이름·1~2인 가구 타깃은 제안입니다. 상표·스토어 이름 사용 가능성 및 시장 수요는 검증하지 않았습니다.

재료를 잊어버리거나, 검색한 요리에 추가 구매가 필요하거나, 꼼꼼한 재고 입력이 번거로운 사람을 돕습니다. 한국의 간단한 집밥, 이름만으로 저장하는 짧은 입력, 설명 가능한 날짜 우선 추천, 핵심 기능의 오프라인 작동이 차별화 가설입니다. 재료 추천 자체를 새로운 발명으로 주장하지 않습니다.

## 기능과 단계

- **기본 MVP:** 재료 직접 추가·수정·삭제 → 임박 재료 확인 → 내장 레시피 검색·매칭 → 재료·양념·순서 확인. 재료가 적어도 부족한 재료 1개까지 명확히 보여줍니다.
- **기본 MVP의 전달물:** React + TypeScript + Capacitor 기반 Android 설치 가능 앱, 브라우저 미리보기, 재현 가능한 실행·설치 안내와 실기기 검증 기록. 세부 버전은 구현 PR에서 고정합니다.
- **후속:** 검수 레시피 30개로 확대, 실제 사용량 확인·되돌리기·기록, 로컬 내보내기/복원, 하루 묶음 알림.
- **제외/유보:** 서버, 로그인, 가족 동기화, 사진 AI, 온라인 레시피 검색, 영양 처방, 광고 최적화. 광고 SDK는 기본 MVP에 넣지 않습니다.

## 목업

![냉장고와 추천의 최종 핵심 2화면: 날짜가 가까운 두부·애호박과 재료 보유 상태를 보여주는 정적 목업](docs/assets/core-screens.png)

**기존 디자인 에이전트가 생성한 정적 디자인 목업이며 실제 앱 캡처가 아닙니다.** 색·정보 계층·문구 방향을 참고합니다. 이미지의 기록 탭 등 일부 기능은 후속 단계입니다. 동작과 현재 구현 범위는 [개발 명세](docs/development.md)를 우선합니다.

[3화면 보조 초안](docs/assets/three-screen-concept.png)은 상세 화면의 정보 구조 참고용입니다. 초안의 필터 모순과 버튼 겹침은 최종 2화면에서 수정되었습니다. [목업 출처와 적용 기준](docs/mockups.md), [보존한 원 설계](docs/design-source.md)를 함께 확인하세요.

## 오프라인·개인정보·광고 원칙

기본 MVP는 앱에 포함한 레시피와 기기 내 재료만 사용합니다. 가입·서버·원격 이미지·분석 SDK 없이 설치 후 첫 실행부터 비행기 모드로 핵심 흐름을 완료해야 합니다. 앱 삭제 시 로컬 데이터가 사라질 수 있으며, 자동 클라우드 백업/기기 이전 제외 규칙도 구현에서 검증합니다.

후속 광고는 추천 목록의 실제 요리 5개 뒤 최대 1개만 검토합니다. 입력·레시피 상세·조리·완료·알림에는 광고를 넣지 않습니다. 오프라인·동의 미완료·광고 미충전이면 광고 자리까지 숨깁니다. 재고나 제외 재료는 전송하지 않습니다. 광고 버전의 SDK 통신은 별도 공개해야 하므로 “전혀 통신하지 않는 앱”이라고 홍보하지 않습니다.

날짜와 추천은 정리 도구이며 식품 안전·알레르기 안전을 보장하지 않습니다. [안전 문구와 근거](docs/development.md#안전과-콘텐츠)를 확인하세요.

## 지금 확인하는 방법

이 브랜치를 내려받아 Markdown과 PNG를 열면 됩니다. 의존성 설치나 앱 실행 명령은 현재 제공할 수 없습니다.

```sh
git clone --branch docs/mvp-design-and-roadmap https://github.com/rsy-dev/fridge-rescue.git
cd fridge-rescue
```

병합 후에는 기본 main을 복제해도 문서를 볼 수 있습니다. 현재 파일 구조:

```text
README.md
docs/
  development.md          # 최신 구현 범위·데이터·추천·검증·설치 계획
  mockups.md              # 목업 적용과 출처
  design-source.md        # 기존 설계 보존, 최신 명세와 차이 표시
  assets/
    core-screens.png
    three-screen-concept.png
    image-prompts.txt
```

**구현 후 제공해야 할 실행 계약(현재 실행 불가):** 고정된 Node/npm·JDK·Android Studio/SDK 버전, lockfile 및 Gradle wrapper를 포함하고, npm ci → npm run dev(미리보기), npm run build → npx cap sync android → npx cap run android(기기)을 검증해 문서화합니다. Android debug APK의 실제 경로·다운로드 위치·설치 방법·테스트 기기를 함께 제공해야 기본 MVP가 완료됩니다. 세부 수용 기준은 [개발/설치 계획](docs/development.md#개발과-설치-계획)에 있습니다.

## 로드맵

| 단계 | 작업 | 선행 |
| --- | --- | --- |
| M1 기본 | [#1 하이브리드 앱 골격과 오프라인 번들 구성](https://github.com/rsy-dev/fridge-rescue/issues/1) | 문서 PR 확정 |
| M1 기본 | [#2 로컬 재료 저장과 날짜 우선 정렬 구현](https://github.com/rsy-dev/fridge-rescue/issues/2) | #1 |
| M1 기본 | [#3 내장 레시피 10개와 결정적 검색·부분 매칭 엔진](https://github.com/rsy-dev/fridge-rescue/issues/3) | #1, #2 |
| M1 기본 | [#4 재료 입력 → 날짜 확인 → 추천·상세 핵심 화면 연결](https://github.com/rsy-dev/fridge-rescue/issues/4) | #2, #3 |
| M1 기본 | [#5 Android 설치본과 오너 직접 테스트 안내 제공](https://github.com/rsy-dev/fridge-rescue/issues/5) | #1, #2, #3, #4 |
| M2 후속 | [#6 실제 사용량 확인·되돌리기·로컬 기록](https://github.com/rsy-dev/fridge-rescue/issues/6) | #5 |
| M2 후속 | [#7 로컬 파일 백업·복원과 전체 삭제](https://github.com/rsy-dev/fridge-rescue/issues/7) | #5, #6 |
| M2 후속 | [#8 선택형 하루 묶음 로컬 알림과 권한 거절 처리](https://github.com/rsy-dev/fridge-rescue/issues/8) | #5 |

M2에서 레시피 30개 확대·제외 재료 설정도 검토하며, 광고는 M3 별도 결정입니다. M2/M3는 기본 MVP 설치 전달의 선행 조건이 아닙니다.

문서 PR은 구현 이슈를 닫지 않습니다. 다음 작업자는 문서 PR의 최종 명세를 기준으로 기본 골격부터 구현하고, 오너가 기기에서 재료 입력 → 날짜 확인 → 추천을 직접 시험할 수 있게 전달합니다.
