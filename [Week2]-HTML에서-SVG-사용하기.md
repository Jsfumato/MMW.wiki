## SVG

### 기본 도형들
* Rectangle <rect>
* Circle <circle>
* Ellipse <ellipse>
* Line <line>
* Polyline <polyline>
* Polygon <polygon>
* Path <path>

### 예제 :
https://jsfiddle.net/jsfumato/hqztt6s7/

* SVG image는 <svg> element로 시작해서 </svg>로 닫는다.
* <svg> element내의 width와 height 속성은 SVG image의 너비와 높이를 정의한다.
* stroke와 stroke-width 속성은 도형의 외곽선을 조절한다.
* fill 속성은 도형의 내부 색을 정의한다.

### circle element
* cx와 cy 속성은 원의 중심의 x, y 좌표를 정의한다. 기본값은 (0, 0)이다.
* r 속성은 원의 반지름을 정의한다.

### rect element
* rect의 x와 y 속성은 cx, cy와 달리 좌상단 꼭지점의 좌표를 말한다.
* rect의 rx, ry 속성은 모서리 끝의 둥근 정도를 정의한다.

### ellipse element
* rx 속성은 x축의 반지름을 정의한다.
* ry 속성은 y축의 반지름을 정의한다.

### line element
* x1, y1 속성은 시작점의 좌표값을 정의한다.
* x2, y2 속성은 끝점의 좌표값을 정의한다.

### polygon element, polyline element
* points 속성은 각 꼭지점의 좌표를 정의한다.( ~~ points="200,10 250,190 160,210" ~~ )

### SVG Path <path>
The <path> element is used to define a path.
The following commands are available for path data:

* M = moveto
* L = lineto
* H = horizontal lineto
* V = vertical lineto
* C = curveto
* S = smooth curveto
* Q = quadratic Bézier curve
* T = smooth quadratic Bézier curveto
* A = elliptical Arc
* Z = closepath

여기까지 도형에 관한 내용
============================================

##SVG Filters
http://www.w3schools.com/svg/svg_filters_intro.asp

##SVG Blur Effects
http://www.w3schools.com/svg/svg_fegaussianblur.asp

##SVG Drop Shadows
http://www.w3schools.com/svg/svg_feoffset.asp

##SVG Gradients - Linear
http://www.w3schools.com/svg/svg_grad_linear.asp

##SVG Gradients - Radial
http://www.w3schools.com/svg/svg_grad_radial.asp

##SVG Elements 정리
http://www.w3schools.com/svg/svg_reference.asp


http://www.w3schools.com/svg/default.asp
https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial
https://developer.mozilla.org/ko/docs/SVG_In_HTML_Introduction
http://www.i-programmer.info/programming/graphics-and-imaging/2063-getting-started-with-svg-html5.html