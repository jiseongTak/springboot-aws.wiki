# 책을 보고 따라 하면서 정리하는 곳

### 인텔리제이 단축키
* Ctrl + Alt + O : 안쓰는 import 정리
* Ctrl + Shift + T: 해당 클래스에 대한 Test클래스 생성


### 1일차
* 단위 테스트 코드 작성 맛보기
* 책에선 JUnit4를 사용하지만 JUnit5를 적용해서 @RunWith(SpringRunner.class) 대신 @ExtendWith(SpringExtension.class)를 사용
* Could not autowire. No beans of 'MockMvc' type found. 이런 빨간줄이 생기는데 테스트는 통과한다...
* static import인걸 모르고 조금 헤맸다.
* lombok의 @RequiredArgsConstructor: 선언된 모든 final 필드가 포함된 생성자 생성해준다.
* Junit의 Assertions 대신 assetj의 Assertions를 사용
* JPA 공부하기 -> 인프런에 있는 김영한님의 강의 듣기
