> [블로그](https://ssdragon.tistory.com/144)에 작성함

# 옵저버 패턴이란?
<img width="485" alt="image" src="https://user-images.githubusercontent.com/80039556/233772086-7863c283-ea5e-40eb-bf5c-f9653aca96ca.png">

- 주제(subject)가 변경될 때마다 옵저버(observer)들에게 변화를 알려주는 디자인 패턴
- 한 객체의 상태가 바뀌면 그 객체에 의존하는 다른 객체에게 연락이 가고 자동으로 내용이 갱신되는 방식으로 일대다(one-to-many) 의존성을 정의함
- 주제와 객체를 따로 두는 경우도 있음. 이 때는 주제가 객체를 관찰하다가 변화가 생기면 옵저버들에게 알려줌
- 주제는 옵저버들이 인터페이스를 구현한다는 것을 제외하면 옵저버에 대해 아무것도 모르기 때문에 이들 사이의 결합은 느슨한 결합(Loose Coupling)이다 

# 예시코드
<img width="644" alt="image" src="https://user-images.githubusercontent.com/80039556/233772118-b502a8ee-8d0f-4e73-a20c-00bf6821246b.png">

Producer 의 데이터가 변경될 때마다 Consumer 들에게 변화를 알려주는 예시코드를 위 그림처럼 작성해본다.

코드는 [여기](https://github.com/Sangyong-Jeon/design-patterns/tree/main/src/main/java/com/example/designpatterns/observer)에서 볼 수 있다.



### 테스트해보기
```java
class ObserverTest {
    @Test
    void start() {
        Producer producer = new Producer();
        ConsumerA consumerA = new ConsumerA(producer);
        ConsumerB consumerB = new ConsumerB(producer);

        producer.setData("AAA", "BBB");

        producer.removeObserver(consumerA); // consumerA 옵저버 제거

        producer.setData("CCC", "DDD");
    }
}
/*
ConsumerA가 수정됨 : AAA
ConsumerB가 수정됨 : BBB
ConsumerB가 수정됨 : DDD
*/
```

테스트에서 producer의 데이터가 변경되어서 consumerA와 consumerB가 변경된 데이터를 받고 수정해서 출력했음.

그 후, consumerA가 제거되고 다시 데이터가 변경되었지만 producer는 consumerB에게만 변경된 데이터를 주었기에 B만 출력이 되었음.

# 결론
- 주제와 옵저버 모두 인터페이스를 사용해서 느슨한 결합을 만들었음
- 옵저버 패턴에서는 구성을 활용해서 옵저버들을 관리하므로 확장성 좋음
- 옵저버들은 서로 독립적이기 때문에 하나의 옵저버가 문제 발생하더라도 다른 옵저버들은 영향이 없음
- 옵저버 객체가 많아질수록 모든 옵저버 객체에 대한 처리를 해야하므로 성능 저하될 가능성 있음