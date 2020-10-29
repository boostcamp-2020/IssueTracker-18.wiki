# ESLINT + PRETTIER

코드 품질은 eslint 포맷팅은 prettier

```jsx
npm i -D eslint // eslint
npm i -D prettier // prettier
```

eslint 와  prettier 와 같이 사용하는 것이 최선! 이 둘을 통합하기 위해

eslint-config-prettier 로 충돌하는 규칙을 끈다

그리고 prettier 의 규칙을 eslint 규칙으로 추가하는 플러그인을 사용하자!

```jsx
npm i -D eslint-config-prettier // 충돌방지
npm i -D eslint-plugin-prettier // 규칙추가
```

air-bnb-style

```jsx
npm i -D eslint-config-airbnb-base
npm i -D eslint-plugin-import
```

최종 .eslintrc

```jsx
module.exports = {
  env: {
    browser: true,
		node: true,
    commonjs: true,
    es2021: true,
  },
	plugins: ["prettier"],
  extends: ["airbnb-base", "eslint-config-prettier"],
  parserOptions: {
    ecmaVersion: 12,
  },
  rules: {
   "prettier/prettier": "error",
  },
};
```

ESLINT 설정

- env : 사전 정의된 전역 변수 사용을 정의 (console, require 에러 방지)
- plugins : 서드 파티 플러그인
- extends : 규칙을 적용 하기 위한 설정 (플러그인을 추가 하여도 **규칙 적용 x**, extends 에 추가 해줘야 한다)
- rules : 사용 하는 규칙을 수정 할 때 추가! ( 이 부분은 회의 후 추가 !)

최종 .prettierrc.js

```jsx
module.exports = {
  singleQuote: true,
  // 문자열은 따옴표로 formatting
  semi: true,
  //코드 마지막에 세미콜른이 있게 formatting
  useTabs: false,
  //탭의 사용을 금하고 스페이스바 사용으로 대체하게 formatting
  tabWidth: 2,
  // 들여쓰기 너비는 2칸
  trailingComma: 'all',
  // 자세한 설명은 구글링이 짱이긴하나 객체나 배열 키:값 뒤에 항상 콤마를 붙히도록 	  	//formatting
  printWidth: 80,
  // 코드 한줄이 maximum 80칸
  arrowParens: 'avoid',
  // 화살표 함수가 하나의 매개변수를 받을 때 괄호를 생략하게 formatting
};
```

eslint 셋팅 and 저장 시 자동으로 포맷팅 하는 방법!

```jsx
// .settings.json 에 추가!
"eslint.enable": true
"editor.codeActionsOnSave": {
        "source.fixAll.eslint": true
	  },
```