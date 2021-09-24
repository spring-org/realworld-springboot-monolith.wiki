## Code Coverage

Jacoco 라이브러리를 추가하여 개발 시 html report를 통해 미비한 테스트 코드를 보충

### Jacoco 란?

- Java 코드의 커버리지를 체크하는 라이브러리
- 테스트 코드를 통해 커버리지의 결과를 확인 후, 여러 리포트의 형태를 생성할 수 있다.

> 구성하는 방법

- build.gradle에 라이브러리 추가
- test.gradle를 생성하여 구체적인 분석 방법을 설정
- 실행 방법에 대한 커스텀