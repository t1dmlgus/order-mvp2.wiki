
## 개요

Order-mvp.v2 는 회원, 상품, 주문, 쿠폰 등 요구사항과 도메인 규칙을 바탕으로 구현한 e-commerce 서비스입니다. <br>


- [요구사항](https://github.com/t1dmlgus/order-mvp2/wiki/Summery)
- [Usecase](https://github.com/t1dmlgus/order-mvp2/wiki/Summery/#Usecase)
- [개발 프로세스](https://github.com/t1dmlgus/order-mvp2/wiki/Summery/#개발-프로세스)
- [브랜치 전략](https://github.com/t1dmlgus/order-mvp2/wiki/Summery/#브랜치-전략)


<br>

## Architecture

**도메인 주도 개발(DDD)** 을 통해 각 **객체 간 협력을 통해 비즈니스 로직**을 작성하였으며 의존성을 고려하며 개발 중입니다.

- [도메인](https://github.com/t1dmlgus/order-mvp2/wiki/Architecture(order-core))
- [프로젝트 구조](https://github.com/t1dmlgus/order-mvp2/wiki/Architecture(order-core)/#프로젝트-구조)
- [ERD](https://github.com/t1dmlgus/order-mvp2/wiki/Architecture(order-core)/#erd)

<br>

## API

API 설계 관점은 data 내 전달하고자 하는 **리소스**와, 요청 실패 시 **예외코드**나 메시지를 **명확하게 전달**하는 것을 중점을 두었습니다. <br>
성공응답과 에러응답을 나누어 일관된 데이터 포맷작성을 고려하였습니다.

- [API 디자인](https://github.com/t1dmlgus/order-mvp2/wiki/API)
- [API 명세](https://github.com/t1dmlgus/order-mvp2/wiki/API/#API-명세)

<br>

## Trouble Shooting

프로젝트를 진행하면서 이슈를 분석하고 해결한 사례입니다.

- 도메인 연관관계 설정
- 다형성을 적용한 쿠폰 기능 구현(전략패턴)
- 상품 재고 동시성 이슈

<br>

## 인사이트



<br>



