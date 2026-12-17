<p><img src="docs/banner.svg" alt="normALearn - AL합금 열처리 조건을 예측하는 정보 서비스" width="100%"></p>

원하는 기계적 특성 4가지를 입력하면 AL합금의 조성과 열처리 방법을 예측해 보여주는 서비스입니다. AutoML 기반 앙상블 모델을 사용하며, 현업에서 얻은 실제 데이터를 입력받아 모델을 다시 학습할 수 있습니다.

| 항목 | 내용 |
|:--|:--|
| 기간 | 2024.05.28 - 2024.06.20 |
| 인원 | 5인 (박준범, 강우석, 주우건, 강아람, 박종현) |
| 담당 | Front-end 아키텍처, Back-end 연동 (강우석) |

![서비스 소개](https://github.com/user-attachments/assets/b7bf133b-cff3-44da-9923-49c0e0b1ad51)

## 주요 기능

- 인장강도, 항복강도, 연신율, 경도를 입력해 합금 조성과 열처리 조건 예측
- 예측 결과를 차트로 시각화
- 검색 기록 조회와 북마크
- 실제 측정 데이터를 입력받아 모델 재학습

## 사용 기술

| 구분 | 기술 |
|:--|:--|
| Front-end | React 18, MUI, Chart.js, styled-components |
| Back-end | Java 17, Spring Boot 3.2, MyBatis |
| ML 서버 | Flask, scikit-learn, XGBoost |
| Database | MySQL |

<details>
<summary>기술 구성 이미지 보기</summary>

![사용 기술](https://github.com/clavis13/normALearn/assets/155136484/1832c3ec-dce1-4e9f-9127-a282c56ca8f8)

</details>

## 개발 내용

![개발 내용](https://github.com/clavis13/normALearn/assets/155136484/5810f120-d696-4925-a179-cced1e48b8fb)

## ERD

![ERD](https://github.com/clavis13/normALearn/assets/155136484/49f20c78-0cf8-4ddd-95cd-be1407459d8f)

## 폴더 구조

```text
normALearn
├─ react/my-page        화면 (React)
├─ SpringBoot/projectA  API 서버 (포트 8080)
└─ flask
   ├─ flask_model.py    예측 서버 (포트 5001)
   ├─ upflask.py        재학습 서버 (포트 5002)
   └─ models            학습된 모델 파일
```

## 트러블슈팅

<details>
<summary><b>jQuery 방식 외부 API를 React에서 연동</b></summary>

- 문제 : jQuery 방식으로 동작하는 API가 React에서 제대로 구동되지 않음
- 원인 : 프로그래밍 방식의 차이
- 해결 : 커스텀 Hook으로 컴포넌트 상태를 관리해 구동

![커스텀 Hook 적용](https://github.com/clavis13/normALearn/assets/155136484/1ef0dd88-da5b-49e0-a9fa-3c480c7e6f57)

</details>

<details>
<summary><b>데이터 무한 호출</b></summary>

- 문제 : API.jsx 접속 시 데이터를 끝없이 다시 렌더링
- 원인 : useEffect 의존성 배열 오류
- 해결 : 의존성 배열을 다시 선언

![의존성 배열 수정](https://github.com/clavis13/normALearn/assets/155136484/3c5d4477-9b5c-4d9e-8741-15be849e49f1)

</details>

<details>
<summary><b>머신러닝 과적합 의심</b></summary>

- 문제 : 정확도가 99%로 나와 과적합이 의심됨
- 원인 : 데이터셋이 적고, 전체를 학습에 사용해 교차검증이 되지 않음
- 해결 : 데이터의 60%로 학습하고 나머지 40%로 검증해 과적합을 최소화

![검증 결과](https://github.com/clavis13/normALearn/assets/155136484/c0cacd67-5c93-48a4-a304-21e867d07dca)

</details>

<details>
<summary><b>DB 컬럼 네이밍</b></summary>

- 문제 : 카멜 케이스 컬럼이 JPA 실행 시 스네이크 케이스로 추가 생성됨
- 원인 : 컬럼명 규칙 불일치
- 해결 : properties 설정으로 네이밍 규칙을 맞춤

![properties 설정](https://github.com/clavis13/normALearn/assets/155136484/21fd3528-c800-4440-8e62-29492851db56)

</details>

## 팀원

- 박준범 (Product Manager, AI) : XGBoost, Pipeline 기반 ML 모델 구축, ML 배포용 Flask 구축, 통합개발환경 구축
- **강우석** (Front-end) : Front-end 아키텍처, Back-end 연동 및 데이터 처리, Git 형상관리, 통합개발환경 구축
- 주우건 (Back-end) : DB 설계 및 관리, Back-end 로직 구현, Front-end 연동 및 데이터 통신
- 강아람 (Front-end) : UI/UX 작업, OpenAPI 구현
- 박종현 (Front-end) : Chart API 작업
