> ms : **prototype**을 적극 사용해볼 것

<**prototype>**

- Object.prototype과 instance의 __proto__ 간의 참조, 연결성을 알아봤음

**<코드 및 환경 재 설정>**

- [x]  3주차 코드복원 & 익스프레스 환경 재 확인

---

**<검색창 탑10 작업>**

- [x]  검색창 클릭 시 인기검색어 창과 색변경
- [x]  검색어 FETCH 받아오기
- [x]  top10 검색어 보여주기
- [x]  검색어 롤링 (transform)

:지난번 캘린더랑 비슷한 방식으로 하면되는데

안해본 방법으로 시도해보고 싶어 setInterval/Timeout을 쓰는 방법으로 해봤다.

도움을 받긴 했는데 움직이는 흐름이 80퍼센트정도 이해간다.

+setInterval 을 setTimeout 재귀적인 호출방법으로 사용해보기

- [x]  검색창 부분에만 보이게 하려면?

:input내부에는 node를 넣어줄 수 없었다.

node보다 위에 위치 시킨 후, 입력창에 overflow:hidden을 먹여주었다.

- [x]  마우스 포커스/리브 이벤트에 따른 ui display(none/block) 컨트롤

---

**<연관검색어>**

- [x]  아마존 링크 분석
- [x]  아마존에서 데이터 fetching / parsing
- [x]  10개까지만 보여주기 (기존 탑10검색창 숨기기 처리)
- [x]  마우스 호버/리브 등 이벤트에 따른 검색창 ctrl 정리
- [ ]  검색어와 일치하는 문자를 빨간색으로 입혀주기

---

<코드리뷰 반영>

- [x]  fetch _ async await으로 변경
- [x]  리팩토링_ 중복제거, 템플릿리터럴 방식 돔생성

---

**<공부>**

- [x]  prototype & —proto—공부
- [x]  prototype으로 수정_리팩토링**
- [x]  prototype 실질적인 사용법 공부
- [ ]  +setInterval 을 setTimeout 재귀적인 호출방법으로 사용해보기

---