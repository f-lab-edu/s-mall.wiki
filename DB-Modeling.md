## DB Model
![합본](https://user-images.githubusercontent.com/89616237/175033182-83310584-6ce0-4533-b2b3-48b87b250e95.png)


<hr/>

## 명명 규칙
* db 필드명은 대소문자 구분을 하지 않기 때문에 camel case보다 필드명만 보고도 어떤 정보를 가지는 필드인지 명확하게 표현하기 유리한 snake case를 선택하였다.
* 테이블명은 대소문자를 구분하기 때문에 소문자만을 사용하고, 필드 명명 규칙과 통일성을 주기 위해 역시 snake case를 적용한다.
* 연결 테이블은 "A 테이블명, B 테이블명을 언더바(_)로 연결한다"는 기준을 가지고 명명한다.

## 관계 설정
* category : 소카테고리에 대한 정보를 표현하는 subcategory 테이블을 가지는 것보다 category 테이블을 1:n 자기 참조 관계로 표현하는 것이 적합하다고 판단.
* item과 category : 현실에서의 카테고리와 상품의 관계를 생각해보면, 하나의 카테고리엔 여러 개의 상품이 속할 수 있고 하나의 상품이 여러 개의 카테고리에 속할 수도 있다. n:m 관계를 연결 테이블 item_category로 표현한다.
* orders_item과 item, item_detail : orders_item이 item과의 관계만 가지면 무슨 사이즈를 주문했는지 알 수 없고, orders_item이 item_detail과의 관계만 가지면 메인이 되는 item과의 관계 표현이 적절하지 않다고 생각되어 orders_item에 item과 item_detail 모두 관계를 맺어주었다.

## PK 설정
* 개발자가 데이터의 unique함을 검증할 필요없이, DB가 알아서 unique를 보장해줄 수 있는 auto_increment 속성을 가지는 PK를 사용하도록 한다.

## 자료형 및 속성
* bigint vs int : int형은 약 42억9천만개의 숫자를 표현할 수 있는데, DB 특성 상 여유 있는 사이즈를 가지는 것이 좋다고 판단하여 bigint를 선택하였고, 통일성을 주기 위해 숫자형 데이터는 전부 bigint로 설정.
* datetime : timestamp가 지원가능한 범위는 '1970-01-01 00:00:01' - '2038-01-19 03:14:07' 이다. 2038년 문제를 고려하여 datetime을 선택한다.

## 기타
* orders - orders_date : 등록일자 추적을 위한 필드가 orders를 제외한 테이블은 regist_date인데, 주문은 주문일자가 등록일자이기도 하고 추적을 위함이라기보다 그 자체로 의미 있는 데이터라 생각하여 orders_date로 명명한다.
* orders - total_price : 어떤 주문의 총 결제금액을 조회하는 일은 충분히 자주 있을 상황인데 그 때마다 orders_item을 그룹하여 계산하는 것은 비효율적이라 생각하기 때문에 orders 테이블에 주문에 대한 총 결제금액을 저장하는 total_price 필드를 가지도록 하였다.
