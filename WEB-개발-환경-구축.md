## 개요
- 프론트 서버, api 서버, DB 서버 => 3개 서버 운용
- [JS 컨벤션 설정](https://github.com/boostcamp-2020/IssueTracker-18/wiki/WEB-%EC%BB%A8%EB%B2%A4%EC%85%98)

## 프론트
- 백엔드 서버와 분리
- ngix, apache
- heroku 같은 서비스 활용 (ncloud 안쓰는 경우)

## 백엔드
- DB 서버, Api 서버 분리
- DB 서버 : 석현님이 쓰시는 [cloud mysql](https://www.ncloud.com/product/database/cloudDbMysql) 사용
- Api 서버 : 
1. ncloud에서 서버 생성해서 운용. vs 기존꺼 쓸지. => 선택 보류.
2. mysql cli vs sequelize ORM => sequelize ORM 사용

---
1. Api 서버에서 sequelize ORM 써서 DB 테이블 구축 -> 2020/10/28 바로 진행.
다 끝내고, 7시 이후에는 개인 학습
2. 더미 데이터 넣고, 이슈목록 전체 response 하는 api 만들어보기.
---

### Api 서버 환경 구축
- node 설치
- npm 설치
- pm2 같은 운용 라이브러리 설치
- express, sequelize ORM, passport, 
- 1주차 api들 완성되면 ncloud에서 서버 환경 구축 하자. 그 이전에는 local에서 구축 및 테스트.
