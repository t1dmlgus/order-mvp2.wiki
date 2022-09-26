
## 도메인

![image](https://user-images.githubusercontent.com/59961350/192254422-74c18172-34f8-4096-a23a-dfc6c8877d31.png)

> 연관된 객체 애그리거트 분리 <br>
애그리거트 간 **대체키(token)** 사용으로 연관관계 형성

- member(회원)
- login(로그인)
- order(주문)
- order-line(주문상품)
- product(상품)
- payment(결제)
- coupon(쿠폰)


<br>


## 프로젝트 구조

order-core 모듈 구조(도메인의 엔티티 및 비즈니스 로직, 공통 패키지)

``` java
src
├── main
│   ├── generated
│   ├── java
│   │   └── dev
│   │       └── t1dmlgus
│   │           ├──common
│   │           │   ├── config
│   │           │   │   └── JpaConfig.java
│   │           │   ├── error
│   │           │   │   ├── ErrorType.java
│   │           │   │   └── exception
│   │           │   │       ├── BusinessException.java
│   │           │   │       ├── DuplicateException.java
│   │           │   │       ├── InvalidException.java
│   │           │   │       ├── NotFoundException.java
│   │           │   │       └── OutOfException.java
│   │           │   └── util
│   │           │       ├── AbstractEntity.java
│   │           │       ├── Money.java
│   │           │       ├── MoneyConverter.java
│   │           │       └── TokenUtil.java
│   │           ├── member
│   │           │   ├── application
│   │           │   │   ├── MemberCommand.java
│   │           │   │   ├── MemberInfo.java
│   │           │   │   ├── MemberService.java
│   │           │   ├── domain
│   │           │   │   ├── Member.java
│   │           │   │   └── MemberRepository.java
│   │           │   └── infrastructure
│   │           ├── order
│   │           │   ├── application
│   │           │   │   ├── OrderCommand.java
│   │           │   │   └── OrderService.java
│   │           │   ├── domain
│   │           │   │   ├── DeliveryInfo.java
│   │           │   │   ├── Order.java
│   │           │   │   ├── OrderLine.java
│   │           │   │   ├── OrderRepository.java
│   │           │   │   └── coupon
│   │           │   │       ├── Coupon.java
│   │           │   │       ├── CouponType.java
│   │           │   │       ├── FirstOrderCoupon.java
│   │           │   │       ├── FriendCoupon.java
│   │           │   │       ├── ItCategoryCoupon.java
│   │           │   │       └── JobCategoryCoupon.java
│   │           │   └── infrastructure
│   │           │       └── OrderLineFactory.java
│   │           └── product
│   │               ├── application
│   │               │   ├── ProductCommand.java
│   │               │   ├── ProductInfo.java
│   │               │   └── ProductService.java
│   │               ├── domain
│   │               │   ├── Product.java
│   │               │   └── ProductRepository.java
│   │               └── infrastructure
```


- **common** : 공통으로 사용되는 패키지
    - config: 설정파일
    - error : BusinessException을 상속 받는 예외/ 예외 타입(Enum)
    - util : Util 파일(예: Token, Money)

- **Aggregate:** 애그리거트
    - applicatio: DTO(Command, Info), 애플리케이션 로직 구현
    - domain: 엔티티, 벨튜 타입 및 비즈니스 로직
    - infrastructure: 구현체****
    - 기타: 도메인 별 분리(member, order, product)

<br>

## ERD

![image](https://user-images.githubusercontent.com/59961350/192219446-139b12e6-d932-4914-abd3-fa70c78b9af0.png)





