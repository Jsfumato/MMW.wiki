#D3.js

##D3.js란
D3.js 는 데이터 시각화 프레임워크로 잘 알려져 있고, 자바스크립트로 개발을 한다.   
HTML5의 SVG(Scalable Vector Graphic)를 통하여 다양한 화면 해상도에서도 깨짐없는 Visualizing이 가능하도록 해준다.

##중요한 6가지 개념?
1. Selectors (기초이해, Selection의 동작원리)
2. Data & Joins(Enter, Update Exit) (Thinking with Joins, Update/Enter/Exit에 대한 이해, 코드로 이해하기, 다시 기본부터 이해하기)
3. Scales
4. Axis
5. Shapes
6. Layouts

##끄적끄적
d3는 SVG 기반의 툴이긴 하지만, 다른 DOM 엘리먼트들도 제어할 수 있다.  
`<div id="test_01"></div>`  
`<script>`   
`d3.select("#test_01").append("li").text("Perl")`   
`d3.select("#test_01").append("li").text("Cpp")`    
`d3.select("#test_01").append("li").text("Ruby")`   
`</script>`

##데이터 연동
간단하게 로컬변수로 데이터를 정의한 다음, 이 데이터를 출력하는 예제    
`<div id="test_02"></div>`    
`<script>`    
`var dataset = ["Perl", "Cpp", "Ruby", "Python"] ;`    
`d3.select('#test_02').selectAll('li')`    
`  .data(dataset)`    
`  .enter()`    
`  .append('li')`    
`  .text(function(d) { return d; });`    
`</script>`    

* dataset : 출력을 위한 데이터를 정의했다.
* select : select는 CSS 셀렉터로 매칭되는 첫번째 DOM 엘리먼트를 가져온다. selectAll을 이용해서 하나이상의 앨리먼트를 선택할 수 있다.
* data : Driven할 데이터를 가져온다.
* append : 새로운 DOM 엘리먼트를 추가한다.
* text : 현재 선택된 엘리먼트의 opening 태그와 closing 태그사이에 텍스트를 추가한다.

http://www.joinc.co.kr/modules/moniwiki/wiki.php/Site/D3/AddElement


##svg를 이용한 bar graph 그리기
SVG는 DOM 엘리먼트로 이미지를 표현한다.    
따라서 다수의 SVG 엘리먼트를 한번에 뿌려주게 되면, 클라이언트(웹 브라우저)에 엄청난 부하를 줄 수 있다.    
즉, SVG기반의 툴은 대량의 데이터를 시각화 하기에는 문제가 있다.(그러나 현재 사용할 내용을 소규모로, 큰 문제는 없음)

먼저 SVG 엘리먼트를 만들어야 한다.    
챠트를 위한 사각형, 선, 원 등은 모두 SVG 엘리먼트 위에 표현된다. 예컨데 그림판을 만드는 셈이다.   
    
`<div id="chart"></div>`    
`<script type="text/javascript">`    
`var svg = d3.select("#chart_01").append("svg")`    
`    .attr('width', 400)`    
`    .attr('height', 200)`    
`</script>`    

위의 코드는 chart라는 id를 가진 div에 svg를 추가하는 코드다.    
너비와 높이는 css를 통해서 지정하도록 한다.

## Array 연동
`var w=450;`    
`var h=100;`    
`var svg = d3.select("#chart_04")`    
`    .append("svg")`    
`    .attr('width', 450)`    
`    .attr('height', 100);`    

`svg.selectAll('text')`    
`   .data(dataset)`    
`   .enter()`    
`   .append('text')`    
`   .text(function(d) {`    
`     return d;`    
`   })`    
`   .attr('x', function(d, i) {`    
`     return (i * 21)+2;`    
`   })`    
`   .attr('y', function(d) {`    
`     return h-(d*4)+11;`    
`   })`    
`   .attr('font-size','10px')`    
`   .attr('fill', 'white')`    

http://www.joinc.co.kr/modules/moniwiki/wiki.php/Site/D3/bargraph

##반응형 graph 작성하기
http://overthedatum.co.kr/archives/929


## 출처
1. https://github.com/zziuni/d3/wiki/API-Reference
2. http://mobicon.tistory.com/275