> [블로그](https://ssdragon.tistory.com/146)에 작성함

# 데코레이터 패턴이란?
<img width="614" alt="image" src="https://user-images.githubusercontent.com/80039556/233772930-c35169e9-52d0-4874-b518-203d0a2b1c6a.png">

- 객체에 추가 요소를 동적으로 더할 수 있는 디자인 패턴
- 데코레이터를 사용하면 서브클래스를 만들 때보다 훨씬 유연하게 기능을 확장할 수 있음

> 구성 요소의 형식으로 `Component`를 추상클래스로 만들었지만, 데코레이터 패턴에서는 특정한 추상 구성 요소를 지정하지 않았기에 인터페이스로 사용해도 된다

# 예시코드
<img width="607" alt="image" src="https://user-images.githubusercontent.com/80039556/233773244-2efd9336-8826-4c69-aed0-2c19f8b72b5c.png">

커피 주문 서비스를 위해 커피를 데코레이터 패턴으로 예시코드를 작성해본다.

코드는 [여기](https://github.com/Sangyong-Jeon/design-patterns/tree/main/src/main/java/com/example/designpatterns/decorator)에서 볼 수 있다.

### 테스트
```java
Beverage espresso = new Espresso();
System.out.println(espresso.getDescription() + " : " + espresso.cost());
// 에스프레소 : 1000

Beverage decaf = new Decaf();
decaf = new Mocha(decaf);
decaf = new Whip(decaf);
System.out.println(decaf.getDescription() + " : " + decaf.cost());
// 디카페인, 모카, 휘핑 : 2500

Beverage houseBlend = new HouseBlend();
houseBlend = new Milk(houseBlend);
houseBlend = new Milk(houseBlend);
houseBlend = new Whip(houseBlend);
System.out.println(houseBlend.getDescription() + " : " + houseBlend.cost());
// 하우스 블렌드 커피, 우유, 우유, 휘핑 : 3000
```

- espresso는 그대로 cost 출력
- decaf는 모카와 휘핑크림을 추가해서 cost 출력
- houseBlend는 우유 2번과 휘핑크림을 추가해서 cost 출력

커피 종류인 HouseBlend, Decaf, Espresso에 각각의 추가 요소를 나타내는 데코레이터인 Milk, Mocha, Whip을 추가해서(감싸서) 데코레이터 패턴을 만들었음