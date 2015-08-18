#how to remove CSS outlines in an accessible manner?

##intro
outline을 없애기 위해 CSS에서 focus {outline:none}을 사용하는 것은 마우스를 사용하는 사람들에게는 관계없으나 키보드로만 사용하는 경우 tab을 사용할 때 접근성 이슈가 발생할 수 있다.    

따라서 구태여 outline을 없애야 한다면 마우스 클릭이 감지되는 경우에만 outline:none을 하는 방식을 사용하기로.    

Example code:

``<!DOCTYPE HTML>`    `
``<html>`    `
``<head>`    `
``<style id="poot"></style>`    `
``</head>`    `
``<body onmousedown="document.getElementById('poot').innerHTML='a{outline:none}'; "onkeydown="document.getElementById('poot').innerHTML=''">`    `
``<a href="#">test link</a>`    `
``</body>`    `
``</html>`  `  