**Redux란?**

redux가 없을 때의 리액트는 데이터를 각각의 컴포넌트에 전달하기가 어려워서
(뭐가 어떻게 어려웠다는 건지 경험해보지 못해 잘 모르겠지만 depth가 깊어질수록 어려웠다고 합니다) 
redux라는 것을 이용해 모든 데이터를 **전역으로** 보관하여 어디에서나 접근할 수 있게 해 줌



**Redux를 사용하기 위해 필요한 것**

- react-redux, redux 라이브러리를 package.json에 추가
- 우리 App.js가 다음과 같이 되어 있는데용.

``import { registerRootComponent } from 'expo';`
`import App from './app/App';`
`import React from 'react';`
`import { Provider } from 'react-redux';`
`import { createStore } from 'redux';`
`import reducer from './app/store/reducers/index';`

const store = createStore(reducer);
const AppContainer = () => 
    <Provider store={store}>
        <App/>
    </Provider> 
registerRootComponent(AppContainer); `

- 여기서 Provider라는 것을 import하여 전체 App을 감싸줍니다.
- 그리고 store라는 것을 만들어 Provider에 넣어주면 이제 App의 모든 state를 전역으로 가지고 있을 수 있게 됩니다.

**프로젝트 구조**
우리 프로젝트에는 store 디렉토리가 이미 만들어져 있던데 원래 처음 만들 때 자동으로 생기나용?
store 디렉토리 안에 다음과 같이 actions, reducers를 만들어 줍니다. 

store -- actions
  |----- reducers

**state에 내 데이터 등록하는 법**

예시로 트레이너에 대한 데이터가 

> trainers : [
>     {id: 1, name: '홍길동', awards: '수상경력1', intro: '수업소개1'},
>     {id: 2, name: '고길동', awards: '수상경력2', intro: '수업소개2'},
>     {id: 3, name: '이유하', awards: '수상경력3', intro: '수업소개3'}
> ]

이렇게 있다고 합시다.
이걸 state.pt.trainers 라고 해서 꺼내 쓰고 싶다면




-컴포넌트 내에서 사용하는 법