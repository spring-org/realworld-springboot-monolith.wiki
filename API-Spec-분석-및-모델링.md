## API 분석하기

- [Postman Collection](https://github.com/gothinkster/realworld/tree/main/api)
- [FrontEnd API](https://realworld-temp-api.herokuapp.com/api-docs/)

> **기능 요구사항**

- 인증 토큰 불필요
  - 사용자 등록(Registration)
  - 사용자 로그인(Authentication)

- 인증 토큰 필요
  - 현재 사용자 조회
  - 사용자 수정
  - 사용자 프로필 조회
  - 사용자 팔로우
  - 사용자 언팔로우

## 모델링

- 확인된 API Spec을 기준으로 TDD를 통해 Entity 설계
- 설계된 Entity를 기준으로 POJO 테스트 코드 작성
- @DataJpaTest를 통해 Jpa 테스트

### User 와 Profile 간의 관계

- User와 Profile은 일대일 관계
- Follow는 엔티티로 가져가느냐 관계로 정의하고 가느냐 엔티티 구성이 달라진다.
  - [팔로우/팔로우 기능 테이블 관계 맵핑](https://www.inflearn.com/questions/5093)
