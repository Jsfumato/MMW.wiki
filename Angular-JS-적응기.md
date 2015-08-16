#Angular JS

##MVC를 적용할 수 있는 javascript?
Angular JS의 강점은, 양방향 데이터 바인딩 구현, 자바스크립트 상에서 MVC 패턴을 구현할 수 있다는 점이다.
http://programmingsummaries.tistory.com/111

##AngularJS Module
http://programmingsummaries.tistory.com/125

##An AngularJS module defines an application.
The module is a container for the different parts of an application.
The module is a container for the application controllers.
Controllers always belong to a module.



How to push objects in AngularJS between ngRepeat arrays
http://stackoverflow.com/questions/17098159/how-to-push-objects-in-angularjs-between-ngrepeat-arrays

##Scheduler의 구현?
Angularjs calendar는 외부 오픈소스 라이브러리를 쓰려고 했다.
http://doc.daypilot.org/calendar/angularjs/
http://www.codeproject.com/Articles/886982/AngularJS-Event-Calendar-Scheduler

daypilot이라 불리우는 오픈소스 라이브러리. 스케줄러의 구현과 기능은 라이브러리를 이용하니 바로 가능했으나
그 구조와 저장되는 데이터를 내 입맛대로 할 수 없다는게 매우 큰 단점이었다.
아무리봐도 daypilot은 아닌거같다... 뒤엎자...

그래서 pure angularjs scheduler open source를 찾아보았으나 원하는 결과물을 찾을 수가 없었다.
https://stackoverflow.com/questions/12430820/accessing-clicked-element-in-angularjs

결국은 직접 table을 이용하여 구현하기로 하였다.
*현재 drag를 통한 cell 선택은 불가능하고, 시간의 시작점과 끝점을 클릭하여 해당 내용을 context에 저장하는 것만 가능*


##나중에 읽어 보기
1. 입력된 주소에 따라 다른 page를 보여주기(http://programmingsummaries.tistory.com/116)