## 개발 컨벤션

### 👍 TypeScript 및 JavaScript

#### Types
- 원시형: 원시형에는 접근하면 값을 직접 조작합니다.

  ```typescript
  const foo = 1;
  let bar = foo;
  bar = 9;

  console.log(foo, bar); // => 1, 9

- 참조형: 참조형에 접근하면 참조를 통해 값을 조작합니다.
  ```typescript
  const foo = [1, 2];
  const bar = foo;

  bar[0] = 9;

  console.log(foo[0], bar[0]); // => 9, 9
  ```

  - 단, 참조에는 `var` 대신 `const`를 사용합니다.
  - [prefer-const](https://eslint.org/docs/rules/prefer-const.html), [no-const-assign](https://eslint.org/docs/rules/no-const-assign.html)

#### 상수
- 상수는 영문 대문자 스네이크 표기법을 사용합니다.
  ```typescript
  const API_KEY = 'key';

#### 변수
- 변수는 카멜 케이스 표기법을 사용합니다.
  ```typescript
  const userName = 'JohnDoe';
  let itemCount = 10;

- `let`을 사용하는 경우를 최대한 지양합니다.

#### 객체
- 객체 생성은, 리터럴 구문을 사용합니다.
  ```typescript
  // bad
  const item = new Object():
  // good
  const item = {};

#### 배열
- 배열 생성은, 리터럴 구문을 사용합니다.
  ```typescript
  // bad
  const items = new Array();
  // good
  const items = [];

- 값을 할당하는 방식은, Array.push를 사용합니다.
  ```typescript
  const arrStack = [];
  // bad
  arrStack[arrStack.length] = 'something';
  // good
  arrStack.push('something');

- 배열을 복사할 때에는, 배열 전개 구문 `...`를 사용합니다.
  ```typescript
  // bad
  const len = items.length;
  const itemCopy = [];
  let i;
  for (i = 0; i < len; i += 1) {
    itemsCopy[i] = itmes[i];
  }

  // good
  const itemsCopy = [...items];

- 배열 줄바꿈은 다음과 같은 방식을 따릅니다.
  ```typescript
  // bad
  const arr = [
    [0, 1], [2, 3], [4, 5],
  ];

  const objectInArray = [{
    id: 1,
  }, {
    id: 2,
  }];

  const numberInArray = [
    1, 2,
  ];

  // good
  const arr = [[0, 1], [2, 3], [4, 5]];

  const objectInArray = [
    {
      id: 1,
    },
    {
      id: 2,
    },
  ];

  const numberInArray = [
    1,
    2,
  ];

#### 문자열 (Strings)
- 문자열은 작은 따옴표 `''`를 사용합니다.
  ```typescript
  // good
  const name = 'Choi. Subin';
- 불필요한 이스케이프 문자를 사용하지 않습니다.

#### 함수 (Functions)
- 매개변수는 함수 내에서 조작하지 않습니다.
  ```typescript
  // bad
  function f1(obj) {
    obj.key = 1;
  }

  // good
  function f2(obj) {
    const key = Object.prototype.hasOwnProperty.call(obj, 'key') ? obj.key : 1;
  }

- 함수선언식 대신 기명 함수 표현식을 사용합니다. (가독성과 유지관리성을 위해서, 표현을 명확하게 할 필요가 있습니다.)

  ```typescript
  // bad
  function foo() {
    // ...
  }

  // bad
  const foo = function () {
    // ...
  };

  // good
  // 변수 참조 호출과 구분되는 이름
  const short = function longUniqueMoreDescriptiveLexicalFoo() {
    // ...
  };

#### TypeScript
- 객체는 Interface를 사용하여 정의합니다.
- 나머지의 형태는 Type을 사용하여 정의합니다.
- import를 해야하는 경우에도, Type을 붙여야합니다.
  ```typescript
   import type { SomeThing } from "./some-module.js";
  ```
  [[Documentation - TypeScript 3.8](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-8.html)](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-8.html)

- Props가 존재한다면, Type 지정을 다음과 같이 합니다.
  - `{컴포넌트명}props`

### 👍 리액트
- 커스텀 훅을 사용하는 경우, 객체를 return하도록 합니다.
  ```typescript
  const userInput = () => {
    const [input, setInputState] = useState('');
    
    const setInput = (input: string) => {
      //...
      return setInputState(input);
    }

    return { input, setInput };
  }

  //사용방식
  const { setInput } = useInput();

- 컴포넌트는 `export default`를 사용하는 방식으로 모듈을 내보냅니다.

### 👍 파일 분리 및 정리

- 

### 👍 스타일시트 컨벤션

- 스타일시트에 작성되는 스타일 객체는, mixedCase로 작성한다.
  ```javascript
  titleContainer: {
    height: 60,
  },
  titleText: {
    fontSize: 18,
  },
  ```