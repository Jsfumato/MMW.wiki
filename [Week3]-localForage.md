# LocalForage
Mozilla에서 개발한 오프라인 스토리지

## 개요
localstorage는 기본적인 데이터 저장공간(storage)을 제공하지만, 느리고 바이너리 블롭(binary blobs)을 다룰 수 없다.    
indexedDB와 WebSQL은 비동기(asynchoronus)에, 빠르고, 거대한 데이터세트를 지원하나, 그 API는 전혀 단순하지 않다.   
게다가 모든 주요 브라우저 제조사들이 indexedDB와 WebSQL을 지원하지는 것도 아니다.    

모질라에서 만든 localForage는 어떤 브라우저에서도 손쉽게 데이터를 오프라인으로 저장할 수 있게 해 주는 라이브러리  

Mozilla는 localForage에 get, set, remove, clear, length 등과 같은 기본적인 localStorage 기능 외에도 다음과 같은 기능을 추가했다.

* 콜백을 사용한 비동기 API
* IndexedDB, WebSQL, localStorage 드라이버 (가장 적절한 드라이버를 자동으로 선택)
* Blob와 임의의 데이터 타입을 지원하여 이미지, 파일 등 저장 가능
* ES6 Promises 지원  

## localStorage의 단점 그리고 localForage의 비교우위
기존 localStorage API는 사실 쓰기 편하고, 복잡한 데이터 구조를 강요하지도 않고, 장식 코드(boilerplate)를 요구하지도 않아 사용하기에 편하다.   
그러나 localStorage와 관련된 몇가지 문제점이 있다.    

1. 동기적이다.    
사용자는 데이터의 규모에 관계없이 디스크에서 읽히고 파싱되기 전까지 기다릴 수 밖에 없다.    
당연히 이는 웹의 응답 속도를 떨어뜨리는데 이는 특히 모바일 기기에서 더 치명적이다.    
주요 데이터가 모두 전송되기 전까지 메인 쓰레드가 멈춰 있기 때문에 서비스가 느리거나 응답하지 않는 것처럼 보인다.    

2. 문자열만 지원한다.    
localStorage는 자바스크립트 문자열만을 지원하기 때문에 반드시 JSON을 사용해야 했다.    
즉, 숫자, 불린(booleans), 블롭(Blobs) 등의 데이터를 저장할 수 없다. 

localForage에서는 localStorage의 API를 사용하면서도 추가로 비동기식 API를 사용해 1번 문제를 극복했다.
Binary data를 저장할 수 있도록 하여 데이터가 JSON에 얽매이는 문제를 해결했다.
그 외에도 callback 함수 대신 promise를 사용할 수 있도록 했으며, 크로스 브라우저 지원까지 된다.
(가장 안 좋은 경우라 해도 localForage는 localStorage를 대비책으로 사용하므로 최소한 기본적인 데이터는 오프라인으로 저장할 수 있다)

### 참고자료
* http://enzine.tistory.com/entry/localForage-더-나아진-오프라인-저장소
* http://hacks.mozilla.or.kr/2014/05/localforage-offline-storage-improved-2/