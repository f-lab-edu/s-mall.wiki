## API 목록
<ul>
<li><a href="#login">로그인 요청</a></li>
<li><a href="#registration">회원가입 요청</a></li>
<li><a href="#member-info">사용자 정보 읽기</a></li>
<li><a href="#member-info-change">회원 정보 변경</a></li>
<li><a href="#item-list">상품 리스트 읽기</a></li>
<li><a href="#category-item-counter">카테고리에 등록된 상품 개수 읽기</a></li>
<li><a href="#item-detail">선택 상품의 상세 정보 읽기</a></li>
<li><a href="#buy">구매</a></li>
<li><a href="#item-registration">상품 등록</a></li>
</ul>

<hr/>

## 로그인 페이지
![login](https://user-images.githubusercontent.com/17060341/163912456-24ad1f07-7562-4741-b117-b567e6994c2b.png)
### <div id="login">로그인 요청 </div>

<table>
   <tr>
    <th colspan=2>login(Member)</th>
  </tr>
  <tr>    
    <td colspan=2>로그인 시도 후 성공 여부 반환</td>
  </tr>
  <tr>
    <td>URL</td><td>/members/login</td>
  </tr>
  <tr>
    <td>메서드</td><td>POST</td>
  </tr>
  <td>request</td>
  <td>
    <table>
      <tr>
        <td>id : 입력된 아이디</td> <td></td>
      </tr>
      <tr>
        <td>pw : 암호화된 패스워드</td><td></td>
      </tr>
    </table>
  </td>

  <tr>
    <td>response</td> <td></td>
  </tr>
   <tr>
    <td>상태 코드</td>
  <td>
    <table>
      <tr>
        <td>성공</td> <td>200 OK</td>
      </tr>
      <tr>
        <td>실패</td><td>400 Bad Request</td>
      </tr>
    </table>
  </td>
</table>

<hr/>

## 회원가입 페이지
![join](https://user-images.githubusercontent.com/17060341/163913153-0c212da3-36fc-4cf6-a35f-3bcd3b671f2b.png)
### <div id="registration">회원 가입 요청</div>
<table>
 <tr>
    <th colspan=2>register(Member)</th>
  </tr>
  <tr>
    <td colspan=2>신규 사용자 정보를 받아 DB에 저장 후 성공 여부 반환</td>
  </tr>
  <tr>
    <td>URL</td><td>/members</td>
  </tr>
  <tr>
    <td>메서드</td><td>POST</td>
  </tr>
  <td>request</td>
  <td>
    <table>
      <tr>
        <td>id : 입력된 아이디</td> <td></td>
      </tr>
      <tr>
        <td>pw : 암호화된 패스워드</td><td>최소 8자리 이상, 영문, 숫자, 특수 기호 조합</td>
      </tr>
    </table>
  </td>

  <tr>
    <td>response</td> <td>회원 ID (기타 부가정보는 구현사항에서 제외)</td>
  </tr>
   <tr>
    <td>상태 코드</td>
  <td>
    <table>
      <tr>
        <td>성공</td> <td>201 Created</td>
      </tr>
      <tr>
        <td>실패</td><td>400 Bad Request <br/>409 Conflict (아이디 중복) 
  </td>
      </tr>
    </table>
  </td>
</table>

<hr/>

## 마이페이지
![myPage](https://user-images.githubusercontent.com/17060341/163913181-6c5f683d-b895-4dae-b3ea-ca07aac28a7a.png)
### <div id="member-info">사용자 정보 읽기</div>
<table>
   <tr>
    <th colspan=2>getMemberInfo()</th>
  </tr>
  <tr>
    <td colspan=2>로그인한 회원정보를 얻기위해 정보 요청</td>
  </tr>
  <tr>
    <td>URL</td><td>/members/my-info</td>
  </tr>
  <tr>
    <td>메서드</td><td>GET</td>
  </tr>
  <td>request</td>
  <td>

  <tr>
    <td>response</td> <td>회원 ID (기타 부가정보는 구현사항에서 제외)</td>
  </tr>
   <tr>
    <td>상태 코드</td>
  <td>
    <table>
      <tr>
        <td>성공</td> <td>200 OK</td>
      </tr>
      <tr>
        <td>실패</td><td></td>
      </tr>
    </table>
  </td>
</table>

### <div id="member-info-change">회원 정보 변경</div>
<table>
  <tr>
    <th colspan=2>changeInfo(pw)</th>
  </tr>
  <tr>
    <td colspan=2>사용자 정보를 변경 후 성공 여부 반환</td>
  </tr>
  <tr>
    <td>URL</td><td>/members/my-info</td>
  </tr>
  <tr>
    <td>메서드</td><td>PATCH</td>
  </tr>
  <td>request</td>
   <td> <table> <td>pw(암호화)</td> <td>최소 8자리 이상, 영문, 숫자, 특수 기호 조합</td> </table> </td>

  <tr>
    <td>response</td> <td></td>
  </tr>
   <tr>
    <td>상태 코드</td>
  <td>
    <table>
      <tr>
        <td>성공</td> <td>200 OK</td>
      </tr>
      <tr>
        <td>실패</td><td>400 Bad Request</td>
      </tr>
    </table>
  </td>
</table>

<hr/>

## 상품 리스트 페이지
![home](https://user-images.githubusercontent.com/17060341/163913220-c238b9da-f0d4-478d-aa47-4e165c59d982.png)

### <div id="item-list">상품 리스트 읽기</div>
<table>
  <tr>
    <th colspan=2>list(pageNo, keyword, orderBy, category)</th>
  </tr>
  <tr>
    <td colspan=2>처음 홈에 보여주고, 검색(키워드/카테고리)을 위한 상품 정보 읽기</td>
  </tr>
  <tr>
    <td>URL</td><td>/items</td>
  </tr>
  <tr>
    <td>메서드</td><td>GET</td>
  </tr>
  <td>request</td>
  <td>
    <table>
      <tr>
        <td>pageNo : 읽어올 페이지 정보 (Integer)</td> <td>양의 정수</td>
      </tr>
      <tr>
        <td>keyword : 검색할 키워드 (required = false) <br/>
 -  파라미터가 없을 경우 모든 아이템 검색</td><td>최소 2자리 이상</td>
      </tr>
       <tr>
        <td>category : 검색할 카테고리</td> <td>카테고리 ID</td>
      </tr>
    </table>
  </td>

  <tr>
    <td>response</td> 
<td>
items : 아이템 배열 정보
<ul>
<li>itemId : 상품 식별 아이디</li>
<li>name : 상품명</li>
<li>price : 상품 가격</li>
<li>thumbNail : 썸네일 이미지</li>
</ul>
</td>
  </tr>
   <tr>
    <td>상태 코드</td>
  <td>
    <table>
      <tr>
        <td>성공</td> <td>201 Created</td>
      </tr>
      <tr>
        <td>실패</td><td> </td>
      </tr>
    </table>
  </td>
</table>

### <div id="category-item-counter">카테고리에 등록된 상품 개수 읽기</div>
<table>
  <tr>
    <th colspan=2>getCategory(category)</th>
  </tr>
  <tr>
    <td colspan=2>등록된 카테고리와 상품 개수를 보여주기 위해 호출</td>
  </tr>
  <tr>
    <td>URL</td><td>/category</td>
  </tr>
  <tr>
    <td>메서드</td><td>GET</td>
  </tr>
  <td>request</td>
  <td>
    <table>
      <tr>
        <td>category : 카테고리<br/>- 생략시 모든 카테고리 조회</td> <td>카테고리 ID 혹은 생략</td>
      </tr>     
    </table>
  </td>

  <tr>
    <td>response</td> 
<td>
items : 카테고리이름과 개수를 응답
<ul>
<li>categoryID: 카테고리 ID</li>
<li>parentCategoryID: 상위 카테고리 ID</li>
<li>categoryName : 카테고리 이름</li>
<li>categoryCount : 카테고리 상품 개수</li>
</ul>
</td>
  </tr>
   <tr>
    <td>상태 코드</td>
  <td>
    <table>
      <tr>
        <td>성공</td> <td>200 OK</td>
      </tr>
      <tr>
        <td>실패</td><td> </td>
      </tr>
    </table>
  </td>
</table>





<hr/>

## 상세 목록 조회
![detail](https://user-images.githubusercontent.com/17060341/163913253-9e5c64d1-5fa1-42d5-a110-21fa016a577a.png)

### <div id="item-detail">선택 상품의 상세 정보 읽기</div>
<table>
  <tr>
    <th colspan=2>getItem(id)</th>
  </tr>
  <tr>
    <td colspan=2>상품의 상세내역 확인</td>
  </tr>
  <tr>
    <td>URL</td><td>/items/product</td>
  </tr>
  <tr>
    <td>메서드</td><td>GET</td>
  </tr>
  <td>request</td>
  <td>
    <table>
      <tr>
        <td>id</td> <td>상품 식별 아이디</td>
      </tr>
    </table>
  </td>

  <tr>
    <td>response</td> 
<td>
items : 아이템 배열 정보
<ul>
<li>itemNameKr : 상품 이름</li>
<li>itemNameEn : 상품 영어 이름</li>
<li>gender : 성별</li>
<li>price : 가격</li>
<li>sizeStock : 사이즈별 재고 수량 배열
  <ul>
    <li>size : 사이즈</li>
    <li>stockCount : 재고수량</li>
  </ul>
</li>
<li>category : 해당 상품의 카테고리</li>
<li>images : 등록된 상품 이미지들 배열</li>
</ul>
</td>
  </tr>
   <tr>
    <td>상태 코드</td>
  <td>
    <table>
      <tr>
        <td>성공</td> <td>200 OK</td>
      </tr>
      <tr>
        <td>실패</td><td> </td>
      </tr>
    </table>
  </td>
</table>

### <div id="buy">구매</div>
<table>
  <tr>
    <th colspan=2>buyProduct(orders)</th>
  </tr>
  <tr>
    <td colspan=2>사이즈 선택 후 상품을 구매</td>
  </tr>
  <tr>
    <td>URL</td><td>/items/product</td>
  </tr>
  <tr>
    <td>메서드</td><td>POST</td>
  </tr>
  <td>request</td>
  <td>
orders : 주문한 상품 배열
    <table>
      <tr>
        <td>id</td> <td>상품 식별 아이디</td>
      </tr>
      <tr>
        <td>size : 상품 사이즈</td> <td>상품에 기 등록된 사이즈</td>
      </tr>
      <tr>
        <td>count : 상품 개수</td> <td>양의 정수</td>
      </tr>
    </table>
  </td>

  <tr>
    <td>response</td> <td></td>
  </tr>
   <tr>
    <td>상태 코드</td>
  <td>
    <table>
      <tr>
        <td>성공</td> <td>200 OK</td>
      </tr>
      <tr>
        <td>실패</td><td>400 Bad Request</td>
      </tr>
    </table>
  </td>
</table>

<hr/>

## 상품 관리 페이지(관리자 전용)
![reg](https://user-images.githubusercontent.com/17060341/163913281-24a64a67-a9c3-4f30-9f9c-66a1983a7186.png)

### <div id="item-registration">상품 등록</div>
<table>
  <tr>
    <th colspan=2>registerItem(ItemSpec)</th>
  </tr>
  <tr>
    <td colspan=2>상품 내용을 입력받아 등록한다.</td>
  </tr>
  <tr>
    <td>URL</td><td>/items</td>
  </tr>
  <tr>
    <td>메서드</td><td>POST</td>
  </tr>
  <td>request</td>
  <td>
    <table>
      <tr>
        <td>itemNameKr : 상품 이름</td> <td></td>
      </tr>
      <tr>
        <td>itemNameEn : 상품 영어 이름</td> <td></td>
      </tr>
      <tr>
        <td>gender : 성별</td> <td>C, M, F 둘중 하나의 값</td>
      </tr>
      <tr>
        <td>price : 가격</td> <td>양의 정수</td>
      </tr>
      <tr>
        <td>category : 카테고리 배열</td> <td>기 등록된 메인 카테고리</td>
      </tr>
      <tr>
        <td>subCategory : 소카테고리 배열</td> <td>기 등록된 소 카테고리</td>
      </tr>
      <tr>
        <td> <ul>
sizeStock : 사이즈별 재고 수량 배열</td>  
<ul>
<li>size : 사이즈</li>
<li>stockCount : 재고수량</li>
</ul>
<td>stockCount : 양의 정수</td>
      </tr>
      <tr>
        <td>images : 등록된 상품 이미지들 배열</td> <td></td>
      </tr>
      <tr>
        <td>options : 사이즈 별 재고 수량
           <table>
             <tr><td>size : 사이즈</td><td></td></tr>
             <tr><td>stock : 재고</td><td>양의 정수</td></tr>
           </table>
        </td> <td></td>
      </tr>
    </table>
  </td>

  <tr>
    <td>response</td> 
    <td></td>
  </tr>
   <tr>
    <td>상태 코드</td>
  <td>
    <table>
      <tr>
        <td>성공</td> <td>200 OK</td>
      </tr>
      <tr>
        <td>실패</td><td> 400 Bad Request </td>
      </tr>
    </table>
  </td>
</table>

### registerCategory(parentCategory, categoryName)
*** 제거
<table>

  <tr>
    <th colspan=2>새로운 카테고리를 등록한다.</th>
  </tr>
  <tr>
    <td>URL</td><td>/category</td>
  </tr>
  <tr>
    <td>메서드</td><td>POST</td>
  </tr>
  <td>request</td>
  <td>
    <table>
      <tr>
        <td>parentCategory : 상위 카테고리 이름</td> <td>기 등록된 카테고리</td>
      </tr>
      <tr>
        <td>categoryName : 등록할 카테고리 이름</td> <td></td>
      </tr>
  </td>

  <tr>
    <td>response</td> 
    <td></td>
  </tr>
   <tr>
    <td>상태 코드</td>
  <td>
    <table>
      <tr>
        <td>성공</td> <td>200 OK</td>
      </tr>
      <tr>
        <td>실패</td><td> 400 Bad Request </td>
      </tr>
    </table>
  </td>
</table>
