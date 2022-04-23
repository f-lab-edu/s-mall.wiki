## DB Model

![합본](https://user-images.githubusercontent.com/89616237/164885473-328fffe1-1fc9-4f7e-8516-02535520cd7c.png)


<hr/>

## 관계

* member 와 orders : 회원은 여러 번 주문할 수 있으므로 1:N 관계이다.

* orders 와 item,item_detail : 한 번 주문할 때 여러 개의 상품을 선택할 수 있고, 하나의 상품은 여러 번의 주문될 수 있으므로 N:M 관계이다. N:M 관계를 해소하기 위해 order_item 테이블을 추가하여 1:N, N:1 관계로 풀어내고, 주문상품은 상품의 세부 정보까지 가지고 있어야 하므로, item_detail과도 관계를 맺도록 한다.

* item 과 category : 하나의 상품은 여러 개의 카테고리에 속할 수 있고, 하나의 카테고리에 여러 개의 상품이 속할 수 있으므로 N:M 관계이다. N:M 관계를 해소하기 위해 ItemCategory 테이블을 추가하여 1:N, N:1 관계로 풀어낸다.

* category : 카테고리는 여러 개의 하위 카테고리를 가질 수 있다. 1:N 자기 참조 관계로 표현한다.