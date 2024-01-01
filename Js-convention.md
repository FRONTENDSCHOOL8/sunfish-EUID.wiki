
### 변수의 선언

---

1. 변수를 선언할 때는 항상 `const`를 사용한다.
2. 변수를 재할당해야한다면 `var`대신 `let`을 사용한다.
3. `let`과 `const`는 **블록스코프**라는 것에 유의한다.

### 상수의 선언

---

1. 상수를 선언할 때는 항상 `const`를 사용한다.
2. 상수의 이름은 대문자로 표기하며 snake_case 규칙을 사용한다.
    
    ```jsx
    const PI = 3.14;
    const MY_NUMBER = 1234;
    const GREETING_MESSAGE = "Hello world!";
    ```
    

### 오브젝트

---

1. 오브젝트를 작성할 때는, **객체 리터럴 구문**을 사용한다.
    
    ```jsx
    // bad
    const item = new Object();
    // good
    const item = {};
    ```
    
2. 예약어를 키로 사용하지 않고 동의어를 사용한다.
3. 동적 프로퍼티명을 작성할 때 **계산된 프로퍼티(Computed property)**를 사용한다.
    
    ```jsx
    function getKey(k) {
      return a `key named ${k}`;
    }
    // good
    const obj = {
      id: 5,
      name: 'San Francisco',
      ［getKey('enabled')]: true
    };
    ```
    
4. 메서드는 **Concise 메서드 구문**을 사용한다.
    
    ```jsx
    // bad
    const atom = {
    addValue: function (value) {
    return atom.value + value;
    },
    };
    // good
    const atom = {
    addValue(value) {
    return atom.value + value;
    },
    };
    ```
    
5. 변수를 프로퍼티에 할당할 때는 **단축(Shorthand) 구문**을 사용한다.
    
    ```jsx
    const lukeSkywalker = 'Luke Skywalker';
    
    // bad
    const obj = {
      lukeSkywalker: lukeSkywalker,
    };
    // good
    const obj = {
      lukeSkywalker,
    };
    ```
    
6. Shorthand 구문은 오브젝트 선언 시작부분에 작성한다.
    
    ```jsx
    const anakinSkywalker = 'Anakin Skywalker';
    const lukeSkywalker = 'Luke Skywalker';
    // good
    const obj = {
      lukeSkywalker,
      anakinSkywalker,
      episodeOne: 1,
      twoJediWalkIntoACantina: 2,
      episodeThree: 3,
      mayTheFourth: 4,
    };
    ```
    

### 배열

---

1. 배열을 작성할 때는 **배열 리터럴 구문**을 사용한다.
    
    ```jsx
    // bad
    const items = new Array();
    // good
    const items = [];
    
    ```
    
2. 빈배열에 직접적으로 인덱스에 접근하여 요소를 할당하지 않고, **`push()` 메서드**를 사용한다.
    
    ```jsx
    const someStack = [];
    // bad
    someStack[someStack.length] = 'abracadabra';
    // good
    someStack.push('abracadabra');
    ```
    
3. 배열을 (얕은)복사할 때는 **Spread 연산자(`...`)**를 사용한다.
    
    ```jsx
    // bad
    const len = items.length;
    const itemsCopy = [];
    let i;
    for (i = 0; i < len; i++) {
      itemsCopy[i] = items[i];
    }
    // good
    const itemsCopy = [...items];
    ```
    
4. 유사배열을 배열로 변환하는 경우는 **`Array.from()`메서드**를 사용한다.
    
    ```jsx
    const foo = document.querySelectorAll('.foo');
    const nodes = Array.from(foo);
    ```
    

### 구조분해할당

---

1. 하나의 객체에서 여러개의 프로퍼티에 접근해야 할 때는 **구조분해할당**을 사용한다.
    
    ```jsx
    // bad (
    function getFullName(user) {
      const firstName = user.firstName;
      const lastName = user.lastName;
      return `${firstName} ${lastName}`;
    }
    // good (객체를 매개변수로 받고 함수 안에서 구조분해할당 사용)
    function getFullName(obj) {
      const { firstName, lastName } = obj;
      return `${firstName} ${lastName}`;
    }
    // best (매개변수에서 구조분해할당 사용)
    function getFullName({ firstName, lastName }) {
      return `${firstName} ${lastName}`;
    }
    ```
    
2. 배열에서 여러가지 요소에 접근해야 할 때는 **구조분해할당**을 사용한다.
    
    ```jsx
    const arr = [1, 2, 3, 4];
    // bad
    const first = arr[0];
    const second = arr[1];
    // good
    const [first, second] = arr;
    ```
    
3. 함수에서 복수의 값을 반환하는 경우 배열의 구조분해할당이 아닌, **객체의 구조분해할당을 사용**한다.
    
    ```jsx
    // bad
    function processInput(input) {
      // 배열의 구조분해할당으로 반환
      return [left, right, top, bottom];
    }
    // 배열이기 때문에 순서를 신경써야 한다.
    const [left, __, top] = processInput(input);
    
    // good
    function processInput(input) {
      // 객체의 구조분해할당으로 반환
      return { left, right, top, bottom };
    }
    // 객체는 순서가 상관없으므로 필요한 값만 골라 쓴다.
    const { left, right } = processInput(input);
    ```
    

### 문자열

---

1. 문자열에는 Single quotes(`' '`)를 사용한다.
2. 문자열을 동적으로 생성하는 경우는 **템플릿 리터럴과 보간구문**을 사용한다.
    
    ```jsx
    // bad
    function sayHi(name) {
      return 'How are you, ' + name + '?';
    }
    // good
    function sayHi(name) {
      return `How are you, ${name}?`;
    }
    ```
    
3. **절대로 `eval()`을 사용하지 않는다.** 이것은 많은 취약점을 만들어낸다.

### 함수

---

1. 함수표현식보다 **함수선언문을 사용**한다.
*이유 : 함수선언문은 함수의 본체가 hoisting되지만 함수식은 참조만이 hoisting된다.*
2. 함수 이외의 블록(`if`나 `while`같은) 안에서 함수를 선언하지 않는다.
3. 함수의 매개변수에 **절대 `arguments`를 사용하지 않는다.** 대신 **rest(`...`) 구문을 사용**한다.
    
    ```jsx
    // bad
    function concatenateAll() {
      const args = Array.prototype.slice.call(arguments);
      return args.join('');
    }
    // good
    function concatenateAll(...args) {
      return args.join('');
    }
    
    ```
    
4. 함수의 매개변수의 기본값을 지정할 때는 **default 매개변수를 사용**한다.
    
    ```jsx
    // bad
    function handleThings(opts) {
      if (!opts) {
        opts = {};
      }
      // ...
    }
    // good
    function handleThings(opts = {}) {
      // ...
    }
    ```
    
5. 새 함수를 생성할 때에는 **절대로 Function 생성자함수를 사용하지 않는다.**

### 화살표 함수

---

1. 익명함수를 표현하는 경우 함수선언문보다 화살표함수식를 사용한다.
    
    ```jsx
    // bad
    [1, 2, 3].map(function (x) {
      const y = x + 1;
      return x * y;
    });
    // good
    [1, 2, 3].map((x) => {
      const y = x + 1;
      return x * y;
    });;
    ```
    
2. 함수가 하나의 식으로만 구성된 경우 중괄호(`{ }`)와 `return`을 생략한다. 그 외에는 중괄호(`{ }`)와 `return`을 사용한다.
3. 함수가 하나의 식으로만 구성되어 있을 때 복수행에 걸쳐 있을 경우는 가독성을 위해 소괄호`()`로 감싸준다.
    
    ```jsx
    // bad
    [1, 2, 3].map(number => 'As time went by, the string containing the ' +
      `${number} became much longer. So we needed to break it over multiple ` +
      'lines.'
    );
    // good
    [1, 2, 3].map(number => (
      `As time went by, the string containing the ${number} became much ` +
      'longer. So we needed to break it over multiple lines.'
    ));
    ```
    
4. 함수의 매개변수가 하나인 경우 소괄호를 생략 가능하다.

### 클래스

---

### 모듈

---

### 이터레이터와 제네레이터

---

### 프로퍼티

---

1. 프로퍼티에 접근하는 경우 점 표기법(`.`)을 사용한다.
2. 변수를 사용해 프로퍼티에 접근하는 경우 대괄호 표기법(`[ ]`)을 사용한다.

### 조건식

---

1. `==` 이나 `!=` 보다 `===` 와 `!==` 를 사용한다.

### 코멘트

---

### 공백

---

1. 탭에는 공백 2칸을 설정한다. 
    
    > *vscode 설정 ⇒  tabWidth : 2로 설정*
    > 
2. 주요 중괄호(`{ }`) 앞에는 공백 1칸을 넣어준다.
3. `if`문이나 `while`문 등의 소괄호앞에는 공백을 1칸 넣어준다.
4. 블록 안에 의미없는 빈줄을 끼워넣지 않는다.
5. 소괄호 안쪽에 공백을 추가하지 않는다.
    
    ```jsx
    // bad
    function bar( foo ) {
      return foo;
    }
    // good
    function bar(foo) {
      return foo;
    }
    ```
    
6. 대괄호(`[ ]`) 안쪽에 공백을 추가하지 않는다.
    
    ```jsx
    // bad
    const foo = [ 1, 2, 3 ];
    console.log(foo[ 0 ]);
    // good
    const foo = [1, 2, 3];
    console.log(foo[0]);
    ```
    
7. 중괄호 안쪽에 공백을 추가한다.
    
    ```jsx
    // bad
    const foo = {clark: 'kent'};
    // good
    const foo = { clark: 'kent' };
    
    ```
    

### 세미콜론

---

1. 코드의 끝에는 항상 세미콜론(;)을 붙인다.

### 형변환과 강제

---

1. 문자열형으로 형변환 할 경우 `String()`을 사용한다.
    
    ```jsx
    // bad
    const totalScore = this.reviewScore + '';
    // good
    const totalScore = String(this.reviewScore);
    ```
    
2. 숫자형으로 형변환 할 경우 `Number()` 또는 `parseInt()`를 사용한다. 
(`parseInt`의 두번째 인수를 넣어주면 더욱 좋다.)
    
    ```jsx
    const inputValue = '4';
    // bad
    const val = new Number(inputValue);
    const val = +inputValue;
    // good
    const val = Number(inputValue);
    const val = parseInt(inputValue);
    const val = parseInt(inputValue, 10);
    ```
    
3. 불리언형으로 형변환 할 경우 `Boolean()` 또는 `!!`를 사용한다.
    
    ```jsx
    // bad
    const hasAge = new Boolean(age);
    // good
    const hasAge = Boolean(age);
    const hasAge = !!age;
    ```
    

### 명명 규칙

---

1. 문자 1개의 이름은 피한다. 이름으로부터 의도가 읽혀지도록 명명한다.
    
    ```jsx
    // bad
    function q() {
      // ...stuff...
    }
    
    // good
    function query() {
      // ..stuff..
    }
    ```
    
2. 줄임말은 사용하지 않는다. 변수의 의도가 분명히 드러나도록 풀네임으로 명명한다.
    
    ```jsx
    //bad
    let del_note = 1;
    
    // good
    let delivery_note = 1;
    ```
    
3. 일반 변수, 함수 그리고 인스턴스에는 camelCase 규칙을 사용한다.
    
    ```jsx
    // bad
    const OBJEcttsssss = {};
    const this_is_my_object = {};
    function c() {}
    
    // good
    const thisIsMyObject = {};
    function thisIsMyFunction() {}
    ```
    
4. 클래스나 생성자함수에는 PascalCase 규칙을 사용한다.
    
    ```jsx
    // bad
    function user(options) {
      this.name = options.name;
    }
    
    const bad = new user({
      name: 'nope',
    });
    
    // good
    class User {
      constructor(options) {
        this.name = options.name;
      }
    }
    
    const good = new User({
      name: 'yup',
    });
    ```
    
5. private한 프로퍼티명은 맨 앞에 언더스코어(`_`)를 붙인다.
    
    ```jsx
    // bad
    this.__firstName__ = 'Panda';
    this.firstName_ = 'Panda';
    
    // good
    this._firstName = 'Panda';
    ```
    
6. `this`를 변수에 할당하여 참조를 보존하는 것을 피한다. 
부득이하게 해야할 경우 화살표함수나 `bind()`메서드를 사용한다.
    
    ```jsx
    // bad
    function foo() {
      const self = this;
      return function() {
        console.log(self);
      };
    }
    
    // bad
    function foo() {
      const that = this;
      return function() {
        console.log(that);
      };
    }
    
    // good
    function foo() {
      return () => {
        console.log(this);
      };
    }
    ```
    
7. 클래스를 `export`할 경우 그 파일명은 클래스명과 동일해야한다.
    
    ```jsx
    // file contents
    class CheckBox {
      // ...
    }
    export default CheckBox;
    
    // in some other file
    // bad
    import CheckBox from './checkBox';
    
    // bad
    import CheckBox from './check_box';
    
    // good
    import CheckBox from './CheckBox';
    ```
    
8. default export의 대상이 함수일 경우 함수명에 camelCase 규칙을 사용한다.
파일명도 함수명과 동일해야한다.
    
    ```jsx
    function makeStyleGuide() {
    }
    export default makeStyleGuide;
    ```