# Portfolio Archive

2022 ~ 2023년에 진행한 프로젝트를 모아 둔 **초기 포트폴리오 아카이브**입니다. 학습·발표 당시의 코드를 그대로 보관하고 있으며, 이후 버전은 별도 저장소에서 관리합니다.

## 구성

### 1. `ProjOne/Proj_Spring_Community`

XML 설정 기반 **Spring 5.2.19 MVC** 프로젝트입니다.

- Java 15, Maven, MyBatis(`SqlSessionFactory` + mapper XML), MySQL, JSP
- 로그인·회원, 공지사항, 게시판(댓글) 기능을 가진 커뮤니티 사이트

### 2. `The Moon Hotel_Project`

호텔 예약 사이트 최종 프로젝트(팀) 관련 자료입니다.

| 폴더 | 내용 |
| --- | --- |
| `1. 소스코드` | JSP / Servlet + Oracle 기반 호텔 예약 사이트 소스 |
| `2. DB` | Oracle 스키마와 예시 데이터 (`theMoonHotel_final.sql`) |
| `3. SpringBoot로 만든 소스 코드` | 같은 사이트를 **Spring Boot 2.7.6 + JSP(Jasper)** 로 다시 만든 버전 |

- `The Moon Hotel (호텔예약사이트)_이정민.pptx` — 프로젝트 발표 자료

## 참고

- 아카이브 목적의 저장소라 빌드 산출물(`target/`, `build/`, `WEB-INF/lib`의 jar)과 예시 설정이 함께 들어 있습니다.
- DB 접속 정보는 각 프로젝트의 **로컬 개발용 예시 값**입니다. 실행할 때는 본인 환경에 맞게 바꿔 주세요.
- 백엔드 API의 최신 버전은 [`portfolioWebAPI`](https://github.com/tj2039/portfolioWebAPI) 저장소에 있습니다.
