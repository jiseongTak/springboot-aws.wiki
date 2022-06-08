# 책을 보고 따라 하면서 이것 저것 작성

### 인텔리제이 단축키
* Ctrl + Alt + O: 안쓰는 import 정리
* Ctrl + Shift + T: 해당 클래스에 대한 Test클래스 생성
* Alt + insert: 파일들이나 getter/setter/constructor 등등 만들 때 사용

### 1일차
* 단위 테스트 코드 작성 맛보기
* 책에선 JUnit4를 사용하지만 JUnit5를 적용해서 @RunWith(SpringRunner.class) 대신 @ExtendWith(SpringExtension.class)를 사용
* Could not autowire. No beans of 'MockMvc' type found. 이런 빨간줄이 생기는데 테스트는 통과한다...
* static import인걸 모르고 조금 헤맸다.
* lombok의 @RequiredArgsConstructor: 선언된 모든 final 필드가 포함된 생성자 생성해준다.
* Junit의 Assertions 대신 assetj의 Assertions를 사용
* JPA 공부하기 -> 인프런에 있는 김영한님의 강의 듣기
* 주요 annotation을 클래스에 가깝게
* @Builder를 생성자 상단에 선언 시 생성자에 포함된 필드만 빌더에 포함
* Entity 클래스에서는 setter 사용x
* 해당 클래스의 인스턴스 값들이 언제 어디서 변해야 하는지 코드상으로 명확하게 구분하기 힘들어서 차후 기능 변경 시 복잡해짐

