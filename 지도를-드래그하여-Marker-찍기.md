## 문제

- 지도를 드래그하면 지도 중간에 Marker가 보여야한다.
- 드래그가 끝나는 순간 Marker가 해당위치에 고정되어야한다.
- Marker가 찍힌 위치의 좌표가 아래 Input창에 출력되어야한다.

## 조건

- `@react-google-maps/api` 에서 제공하는 `GoogleMap`, `Marker` 컴포넌트를 이용한다.

## 해결

> `@react-google-maps/api`에서 관련 라이브러리를 제공해주지 않을까 기대했지만 찾지못했고 직접 구현해보기로 했다.

1. 먼저 `GoogleMap`에서 제공하는 props를 하나씩 살펴봤는데 `onDragEnd`와 `onDragStart` props가 쓸만해보였다. 이것들을 이용하면 드래그이벤트가 시작될때와 끝날때에 callback을 전달해줄 수 있으니 사용해보기로했다.

![React-Google-Maps-Api-Style-Guide](https://user-images.githubusercontent.com/52442237/100491831-1e534480-316a-11eb-8362-f1df1dbdcbf2.png)

2. Drag event로 인해 Map에 변화가 생길 때 마다 Map에 관련된 정보를 제공해주는 props가 없을까 찾아보다가 `onLoad`라는 아주 적절한 녀석을 발견했다. 이 녀석을 이용하면 map instance를 생성해줬는데 그 중 center 속성에 map의 중앙의 위도 경도가 들어있었다(개이득)

![React-Google-Maps-Api-Style-Guide (1)](https://user-images.githubusercontent.com/52442237/100491943-36779380-316b-11eb-882a-5a5020b4aac9.png)

![개이득](https://user-images.githubusercontent.com/52442237/100492101-9de21300-316c-11eb-95d3-054c73a8ab78.jpg)


## 결과

![Uber-map-marker](https://user-images.githubusercontent.com/52442237/100491545-a552ed80-3167-11eb-9c51-4fc6489a6073.gif)
