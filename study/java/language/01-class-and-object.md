# 클래스와 객체, 참조, equals

## 클래스와 객체
- **클래스**: 객체를 만들기 위한 설계도
- **객체**: `new`로 만든 실물
- **변수**: 객체 자체가 아니라 객체의 주소를 담는다

```java
Dog a = new Dog("초코");
Dog b = new Dog("보리");
Dog c = a;          // 새 객체가 아니라 주소 복사
c.name = "콩이";

System.out.println(a.name);  // 콩이
```

변수는 3개지만 `new`를 두 번 했으므로 객체는 2개다.
`a`와 `c`는 같은 객체를 가리킨다. C의 포인터 복사와 비슷하다.

## == 와 equals()
- `==`: 객체에 쓰면 주소를 비교한다
- `equals()`: 내용 비교용. 단, 재정의하지 않으면 이것도 주소를 비교한다
- 문자열 내용은 `equals()`로 비교한다

```java
Dog a = new Dog("초코");
Dog b = new Dog("초코");
System.out.println(a == b);  // false (서로 다른 객체)
```

이름이 같으면 같은 강아지로 보도록 재정의:

```java
@Override
public boolean equals(Object o) {
    if (!(o instanceof Dog)) return false;
    Dog other = (Dog) o;
    return name.equals(other.name);
}
```

- `o`는 `Object` 타입이라 `o.name`을 쓸 수 없어서 `Dog`로 형변환한다
- `equals()`는 모든 클래스의 최상위 부모인 `Object`의 메서드다
- 실무에서는 `equals()`를 재정의할 때 `hashCode()`도 함께 재정의한다

## 오버로딩과 오버라이딩
| 구분 | 뜻 |
|---|---|
| 오버로딩 | 이름은 같고 매개변수가 다른 메서드를 여러 개 정의 |
| 오버라이딩 | 부모의 메서드를 자식이 다시 정의 |

## 다형성
```java
Animal a = new Dog();
a.sound();  // 멍멍
```

변수 타입이 `Animal`이어도 실제 객체인 `Dog`의 메서드가 실행된다.

## 헷갈렸던 것
- 변수 개수를 객체 개수로 셌다 → 객체는 `new`를 할 때만 생긴다
- 내용이 같으면 `==`가 true인 줄 알았다 → 객체에서는 주소 비교다
- 오버로딩을 과부하로 생각했다 → 매개변수가 다른 같은 이름의 메서드다
