\* [블로그](https://ssdragon.tistory.com/140)에 작성함

<br>

# 전략 패턴이란?
- 정책 패턴(Policy Pattern)이라고도 불림
- 알고리즘군을 정의하고 캡슐화해서 각각의 알고리즘군을 수정해서 사용할 수 있게 해줌
- 객체의 행위를 변경하고 싶은 경우 '직접' 수정하지 않고, 전략이라 불리는 캡슐화한 알고리즘을 변경해줌으로써 유연하게 확장하는 방법

# 예시코드

> 코드는 [여기](https://github.com/Sangyong-Jeon/design-patterns/tree/main/src/main/java/com/example/designpatterns/strategy)서 볼 수 있음

<img width="706" alt="image" src="https://user-images.githubusercontent.com/80039556/228782027-f5eeb223-7f32-4d59-8aa3-d1138a6a8406.png">



강아지를 만들어야 한다고 가정합니다.

강아지는 종류가 많고, 각각 행동(소리와 움직임)이 다릅니다.

따라서 Dog(강아지) 추상클래스를 만들고, 그 안에 MoveBehavior(움직임)과 SoundBehavior(소리)를 멤버 변수로 가집니다.

이렇게 Dog 추상클래스가 두 행동을 상속하는게 아니라 멤버 변수로 가지는 것을 구성(composition)이라고 합니다.

구성을 통해서 행동을 부여받는 전략 패턴입니다.

- 기존의 행동(움직임,소리)을 수정 및 추가해도 Dog 클래스를 건드리지 않아도 됨
- Dog 뿐만 아니라 다른 형식의 객체에서도 움직임과 소리를 재사용할 수 있음
- Dog는 해당 행동을 '직접'구현하지 않고 행동 클래스들에게 위임(delegate)한 것

```java
public abstract class Dog {
    private MoveBehavior moveBehavior;
    private SoundBehavior soundBehavior;

    public Dog() {
    }

    public abstract void display();

    // 행동 클래스에 위임
    public void move() {
        moveBehavior.move();
    }

    // 행동 클래스에 위임
    public void sound() {
        soundBehavior.sound();
    }

    public void stand() {
        System.out.println("모든 강아지는 서있습니다.");
    }

    public void setMoveBehavior(MoveBehavior moveBehavior) {
        this.moveBehavior = moveBehavior;
    }

    public void setSoundBehavior(SoundBehavior soundBehavior) {
        this.soundBehavior = soundBehavior;
    }
}
```
```java
public class Bulldog extends Dog {

    public Bulldog() {
        setMoveBehavior(new MoveWithWalk());
        setSoundBehavior(new SoundDog());
    }

    @Override
    public void display() {
        System.out.println("저는 불독입니다.");
    }
}
```
<img width="595" alt="image" src="https://user-images.githubusercontent.com/80039556/228785405-a3f2e536-420a-4abb-bc03-26ad28940ff4.png">

- 테스트를 해보면 Dog의 서브클래스인 Bulldog을 생성하고 손쉽게 소리를 변경할 수 있음
- 보다 구체적인 코드는 윗쪽의 링크 또는 블로그를 통해 볼 수 있음

# 장점
- 알고리즘을 쉽게 변경할 수 있으므로 유연함
- 알고리즘 추가 및 수정 할 때, 코드 수정이 최소화되므로 확장성 높음
- 알고리즘을 캡슐화했기에 코드 재사용성이 좋음
- 각각 알고리즘을 독립적으로 테스트할 수 있으므로 용이함

# 단점
- 추가적인 클래스 및 인터페이스가 필요하기에 코드 복잡성 증가
- 런타임 시에 알고리즘을 선택하는 데 추가적인 오버헤드 발생 가능
- 전략패턴을 구현하는 것이 어려울 수 있으므로, 적절한 분석과 설계가 필요함