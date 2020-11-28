> 작성자: J083 박인서

## 문제

- 지도를 드래그하면 지도 중간에 Marker가 보여야한다.
- 드래그가 끝나는 순간 Marker가 해당위치에 고정되어야한다.
- Marker가 찍힌 위치의 좌표가 아래 Input창에 출력되어야한다.

## 조건

- `@react-google-maps/api` 에서 제공하는 `GoogleMap`, `Marker` 컴포넌트를 이용한다.

## 해결

> `@react-google-maps/api`에서 관련 라이브러리를 제공해주지 않을까 기대했지만 찾지못했고 직접 구현해보기로 했다.

먼저 **GoogleMap**컴포넌트에서 제공하는 props를 하나씩 살펴봤는데 **onDragEnd**와 **onDragStart** props가 쓸만해 보였다. 이것들을 이용하면 드래그 이벤트가 시작될 때와 끝날 때에 callback을 전달해 줄 수 있으니 사용해 보기로 했다.

![React-Google-Maps-Api-Style-Guide](https://user-images.githubusercontent.com/52442237/100491831-1e534480-316a-11eb-8362-f1df1dbdcbf2.png)

Drag event로 인해 지도에 변화가 생길 때마다 관련 정보를 제공해 주는 props가 없을까 찾아보다가 **onLoad**라는 아주 적절한 녀석을 발견했다. 이 녀석을 이용하면 map instance를 생성해 줬는데 그중 center 속성에 현재 보이는 지도 중앙의 위도 경도가 들어있었다(개이득)

![React-Google-Maps-Api-Style-Guide (1)](https://user-images.githubusercontent.com/52442237/100491943-36779380-316b-11eb-882a-5a5020b4aac9.png)

![개이득](https://user-images.githubusercontent.com/52442237/100492101-9de21300-316c-11eb-95d3-054c73a8ab78.jpg)

**onDragEnd**를 이용하여 드래그가 끝나는 순간 map.center를 알려주면서 좌표를 알려주는 문제는 해결되었다.

이제 **Picker**(드래그 시 지도 중앙에 나오는 pin)와 **Marker**(실제 지도에 찍히는 pin)를 flow에 맞춰 보여줘야 했다. Picker는 이미지를 직접 import 하였고, 드래그가 시작되어 끝날 때까지 지도의 중앙에 absolute 하게 보이도록 했다. 또 Marker가 두 개가 찍히면 출발지와 목적지를 모두 지정했다고 판단하여 더 이상 Picker가 나오지 않게 했다.

**Marker**는 컴포넌트로 제공되어서 쓸만한 props를 찾아봤고 **position**(Marker의 좌표), **label**(Marker 이름)를 활용하기로 했다. position에는 Marker가 생성될 당시의 map.center를 넣어 고정시켰고, 처음 찍힌 Marker의 label은 '출발', 두 번째 찍힌 Marker의 label은 '도착'으로 했다.

처음엔 Marker가 찍힐 때마다 Marker 컴포넌트를 생성해서 화면에 그려주고 싶었다. 이를 위해 markers라는 array state를 만든 다음에 Marker 컴포넌트가 추가되고 삭제될 때마다 setMarkers로 markers array에 컴포넌트를 추가하고 삭제했다.

```javascript
const [markers, setMarkers] = useState([]);

const addMark = (label) => {
  if (markers.length < 2) {
    setMarkers([...markers,
    <Marker 
      position={position}
      label={label}
    />
  }
}

addMark('출발')
addMark('도착')
```

잘 동작하나 싶었는데 **현재 위치 버튼**을 클릭했을 때 문제가 발생했다. 현재 위치 버튼을 클릭하면 현재 위치를 Marker 컴포넌트의 position props로 넘겨주면 된다고 생각했다. 그래서 state에 Marker 컴포넌트를 직접 주입하고 state를 찍어보니 다음과 같이 react.element가 나왔다.

  ```javascript
  $$typeof: Symbol(react.element), key: null, ref: null, props: {…}, type: ƒ, …}
  ```

그래서

```javascript
marker.props.positoin=currentPosition
```

이렇게 하면 현재 위치가 들어갈 것이라고 생각했지만 직접 접근하여 값을 변경하는 것을 막아놓아 현재 위치를 넣을 수 없었다. DOM에 직접 접근하는 방법은 포기하고 구조를 다시 생각했다.

최종적으로 생각해낸 아이디어는 `'아예 처음부터 도착 Marker와 출발 Marker를 만들어서 필요할 때만 보여주고 삭제되면 숨기는 식으로 구조를 변경하자'`였다. 다행히도 Marker 컴포넌트에 **visible**(지도에 보이는지) props가 있어서 이를 활용하여 구현할 수 있었다.

## 결과

![Uber-map-marker](https://user-images.githubusercontent.com/52442237/100491545-a552ed80-3167-11eb-9c51-4fc6489a6073.gif)

최종 코드는 [여기](https://github.com/boostcamp-2020/Project09-C-Uber-Clone/blob/develop/client/src/components/containers/Map.tsx)서 확인하세요
