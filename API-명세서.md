## <a href="https://ovenapp.io/view/s9dImy0EtGhZLtWVpt5nPa9SQoyRIgoz/rvyMq">로그인 페이지</a> 
### login(Member) : 로그인 요청
<table>
  <tr>
    <th colspan=2>로그인 시도 후 성공 여부 반환</th>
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

## 회원가입 페이지의 회원 가입 요청
### register(User)
<table>
  <tr>
    <th colspan=2>신규 사용자 정보를 받아 DB에 저장 후 성공 여부 반환</th>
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

## 마이페이지
### getUserInfo()
<table>
  <tr>
    <th colspan=2>로그인한 회원 정보 요청</th>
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

### changeInfo(pw)
<table>
  <tr>
    <th colspan=2>사용자 정보를 변경 후 성공 여부 반환</th>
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

## 상품 리스트 페이지
### list(pageNo, keyword, orderBy, category)
<table>
  <tr>
    <th colspan=2>조건에 맞는 상품 정보를 읽어온다</th>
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

### getCategory(category)
<table>
  <tr>
    <th colspan=2>등록된 카테고리와 상품 개수를 보여주기 위해 호출</th>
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






## 상세 목록 조회
### getItem(id)
<table>
  <tr>
    <th colspan=2>상품의 상세내역 확인</th>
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

### buyProduct(orders)
<table>
  <tr>
    <th colspan=2>사이즈 선택 후 상품을 구매</th>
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


## 상품 관리 (관리자만 가능)
### registerItem(ItemSpec)
<table>
  <tr>
    <th colspan=2>상품 내용을 입력받아 등록한다.</th>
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
