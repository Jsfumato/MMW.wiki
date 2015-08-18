##Canvas & SVG 비교
SVG는 Scalable Vector Graphics 의 약자로 XML 을 기반으로 한 Drawing 표준    
SVG는 Canvas 와는 다르게 Pixel 단위의 이미지밖에 표현할 수 없는 Web Page 에서 HTML 5 페이지 상에 선, 곡선, Path, 도형 등을 interactive 한 animation 이나 Vector graphic 을 SVG를 이용하여 표현가능

### 비교 표
|	        | Canvas	                      | SVG                                                |
|---------------|-------------------------------------|----------------------------------------------------|
|이미지 처리방식   | Bitmap	                      | Vector                                             |
|DOM	        | 존재하지 않음(DOM Control 불가)	      | 존재함(Script 로 Control 가능)                       |
|외부 이미지 편집  | Bitmap image 편집 용이	              | Vector image 편집 용이                               |
|성능	        | 높은 해상도의 이미지를 사용하면 성능 저하   | 이미지가 복잡해질수록 Markup 이 복잡해져 성능이 저하        |
|Animation      | Animation API 가 없으므로 Script 의 Timer 를 사용	|높은 수준의 Animation 을 지원                 |
|Cross Browsing | 모든 Web Browser 에서 지원하지 않음     | 모든 Browser 에서 지원되는 Drawing 표준                 |
|외부 이미지로 저장| jpg, png 등으로 저장 가능	              | 불가                                                 |
|적합한 서비스	| Graph 구현, Game	              | Graph 구현, 매우 세밀한 해상도를 지원하는 UI 및 Application|
|부적합          | Standalone Application UI           | Game                                                |

### Canvas 와 SVG 의 렌더링 속도 비교
![](http://cfile9.uf.tistory.com/image/222A74425590EF2528B7A5)
SVG의 렌더링 속도는 개체 수에 크게 영향을 받음.
소규모의 데이터를 이용한 개체 그래프 출력.

##SVG 가 표현할 수 있는 효과
* 기본 도형(예: 원, 다각형)
* 기타 image 형식 (예: PNG)
* Bezier Pass, Curve
* Text
* Transparency
* Transformation(회전, 기울이기, 확대/축소)
* Gradient
* Animation

##SVG의 장점
* 접근성 : image 를 접근 가능하게 만들기 위해 설계
* 파일크기 : bitmap image 보다 작은 용량
* 벡터그래픽 : 크기 조절에 깨지지 않음
* Script 조작 가능 : JavaScript 와 DOM 으로 접근 가능
* Animation : SGV 언어 Core 자체에 animate 기능이 내장