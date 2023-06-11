<h3>회원</h3>
<ul>
<li>회원 가입 및 로그인</li>
<li>회원은 일반(직원) &lt; 운영(업주) &lt; 운영팀장(정산팀 담당 직원) &lt; 관리자(Admin)로 구분</li>
<li>일반은 조회만, 관리자는 모든 데이터에 대한 CRUD 가능</li>
</ul>


| 기능 | 권한 | API 경로 | Query String | Request Body | Response |
|--|--|--|--|--|--|
| 회원가입 | ~Manager | POST /members/sign-up | {<br> “name” : “”, <br>“email” : “”, <br>“password” : “” , <br>“type” : “” , <br>“storeId” : “” <br>} |  | Success : 201 CREATE |
| 로그인 | ALL | POST /members/sign-in |  | {<br> “email” : “” , <br>“password” : “” <br>} | Success : 200 OK |
| 본인 정보 수정 (name, password) | ALL | PATCH /members |  | {<br>  “name” : “” , <br>“currentPassword” : “”, <br>“newPassword” : “” <br> } | Success : 200 OK |
| 마이페이지 | ALL | GET /members/my-page |  |  | Success : 200 OK <br>{<br> “email”: “”, <br>“name”: “”, <br>“type”: “”, <br>"storeName" : "" <br>} |
| 회원 정보 상세 조회 | Manager~ | GET /members/{id} |  |  | Success : 200 OK <br>{<br> “email” : “” , <br>“name” : “” , <br>“type” : ””, "storeName" : "" <br>} |
| 회원 생성 | Admin | POST /members |  | {<br> “name” : “”, <br>“email” : “”, <br>“password” : “” , <br>“type” : “” , <br>“storeId” : “”  <br>} | Success : 201 CREATE |
| 회원 정보 검색 | Admin | GET /members | MemberDto<br> - id <br>- name |  | Success : 200 OK <br>{<br> members: [<br> &nbsp; {<br> &nbsp; “email”: “”, <br>&nbsp; “name”: “”, <br>&nbsp; “type”: “”, <br>&nbsp; "storeName" : "" <br>&nbsp; }, <br>&nbsp; … <br>] <br>} |
| 회원 정보 수정 (Type) | Admin | PATCH /members/{id} |  | {<br> “type” : “” <br>} | Success : 200 OK |
| 회원 정보 삭제 | Admin | DELETE /members/{id} |  |  | Success : 200 OK |
