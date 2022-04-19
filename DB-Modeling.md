## DB Model

![DB](https://user-images.githubusercontent.com/89616237/164023195-3e328c12-d450-4ed5-a540-d038d9e2ad5f.png)


<hr/>

## 관계

* Member 와 Orders : 회원은 여러 번 주문할 수 있으므로 1:N 관계이다.

* Orders 와 Item : 한 번 주문할 때 여러 개의 상품을 선택할 수 있고, 하나의 상품은 여러 번의 주문될 수 있으므로 N:M 관계이다. N:M 관계를 해소하기 위해 OrderItem 테이블을 추가하여 1:N, N:1 관계로 풀어낸다.

* Item 과 Category : 하나의 상품은 여러 개의 카테고리에 속할 수 있고, 하나의 카테고리에 여러 개의 상품이 속할 수 있으므로 N:M 관계이다. N:M 관계를 해소하기 위해 ItemCategory 테이블을 추가하여 1:N, N:1 관계로 풀어낸다.

* Category : 카테고리는 여러 개의 하위 카테고리를 가질 수 있다. 1:N 자기 참조 관계로 표현한다.