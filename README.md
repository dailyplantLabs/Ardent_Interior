# ARDENT INTERIOR DESIGN

인테리어 **2D CAD 도면 작성 및 SketchUp 3D 모델링 전문 외주 스튜디오** 아르덴트(ARDENT) 공식 웹사이트 소스입니다.  
(※ 본 스튜디오는 현장 시공을 수행하지 않으며, 설계 및 3D 시각화 데이터 납품에 전념합니다.)

## 주요 구성

- **스튜디오 소개 (`index.html#about`)**: CAD · 3D 외주 전문 범위 안내 (`현장 시공 별도`), 공식 원형 엠블럼, 기본 단가 요약
- **3D · 완공 비교 (`index.html#before-after`)**:
  - **Type 1**: 거실·주방 3D 설계안과 완공 예시를 좌우 슬라이더로 비교하는 인터랙티브 뷰 (안내용 가상 샘플)
  - **Type 2**: 주방 3D 설계안 · 완공 예시 · 2D CAD 평면도(가상 치수 SVG) 3단 수직 비교
- **작업 포트폴리오 (`index.html#portfolio` · `project.html?id=...`)**: 실제 ARDENT 3D 작업물 4선 (`에스프레소 바`, `디저트 카페`, `일식 다이닝 홀`, `벙커베드 라운지 룸`) 및 각 프로젝트 전용 상세 페이지 (`3D 렌더링` / `참고 도면 레이아웃` 전환, 주요 CAD 설계 포인트, 견적 시뮬레이터 연동)
- **표준 단가 및 견적 시뮬레이터 (`index.html#pricing`)**: 평수별 기본 단가표 (`VAT 별도 · 난이도별 협의`) 및 실시간 자동 견적 계산기
- **진행 과정 · FAQ · 의뢰서 (`index.html#process`, `#faq`, `#contact`)**: 4단계 작업 절차, 자주 묻는 질문, 서버 저장 없는 클립보드 복사 의뢰서 및 개인정보처리방침·이용약관 모달

## 파일 구조

```text
.
├── index.html
├── project.html
├── README.md
└── images/
    ├── kitchen-3d.jpg
    ├── kitchen-after.jpg
    ├── living-3d.jpg
    ├── living-after.jpg
    ├── logo-circle.png
    ├── portfolio-bunkbed.jpg
    ├── portfolio-espresso.jpg
    ├── portfolio-izakaya.jpg
    └── portfolio-lavender.jpg
```
