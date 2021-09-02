Welcome to the frontend wiki!

## 환경 세팅

1. node 설치 (v14.17.0)  
→ [https://nodejs.org/ko/download/](https://nodejs.org/ko/download/)  
→ npm (v6.14.13)  
2. npm init  
→ 노드 프로젝트 초기화  
→ node가 프롬프트에서 프로젝트 이름, 설명 등 설정할 수 있는 입력을 받는다. 모두 enter 혹은 임의 설정  
3. vue 설치 (v2.6.14)  
→ npm i vue  
→ npm 으로 설치시 마다, package.json에서 확인 가능하다.  
4. webpack 설치 (v5.51.1)  
→ npm i webpack webpack-cli -D  
이때, -D 옵션은 개발용으로 배포와는 관련없다.  
→ 실행 방법, 콘솔 창에 npm run webpack 실행!  
→ dist 폴더 아래 app.js 가 생성된다.   
→ webpack --watch : 파일 변경을 감지하고 app.js 를 갱신한다.  
5. webpack.config.js 설정 파일 생성 및 설정  
→ webpack은 css, js, vue 등 여러 파일을 하나의 js 파일로 만든다.   
→ 이후, vue-loader (vue를 js 로 변환해주는 모듈) , css-loader 등 추가 할 수 있다.  
⇒ 결론적으로, 하나의 js 파일로 만들기 위한 설정 파일이다. (코드는 아래에 최종적으로 제공)  
6. template 생성  
→ <템플릿이름>.vue  
→ vue 파일의 기본구조는 다음과 같다.  

    ```jsx
    // html 템플릿 작성
    <template>
      <div>
      </div>
    </template>
    // js, vue 작성
    <script>
    export default {};
    </script>
    // css style 작성
    <style>
    </style>
    ```

7. Vue 를 js로 변환하기 위한 vue-loader 설치!  
→ npm i vue-loader vue-template-compiler -D  
→ 이후 아래 문서를 확인하여 설정 코드를 작성하자.  

    [Getting Started | Vue Loader](https://vue-loader.vuejs.org/guide/#manual-setup)

8. style 을 추가하기 위해  css-loader를 추가 설치!  
→ npm i vue-style-loader  css-loader -D  
9. webpack-dev-server 설치!  
→ 웹서버를 이용하여, webpack을 로드함.  
→ app.js 자동 갱신 및 브라우저 새로고침 기능 지원  

    ```jsx
    //실행 명령어
    npm run webpack serve --env development

    // Webpack 추가 설정
    devServer: {
        static: {
          directory: path.join(__dirname, 'public'),
        },
        compress: true,
        port: 9000,
      },
    ```

최종 본 프로젝트 webpack.config.js 코드  

```jsx
const path = require("path");
const { VueLoaderPlugin } = require("vue-loader");

module.exports = {
  mode: "development",
  devtool: "eval",
  resolve: {
    extensions: [".js", ".vue"],
  },
  entry: {
    app: path.join(__dirname, "main.js"),
  },
  module: {
    rules: [
      {
        test: /\.vue$/,
        use: "vue-loader",
      },
      {
        test: /\.css$/,
        use: ["vue-style-loader", "css-loader"],
      },
    ],
  },
  devServer: {
    static: {
      directory: path.join(__dirname), // Files to be uploaded on server
    },
    compress: true,
    port: 9000,
  },
  plugins: [new VueLoaderPlugin()],
  output: {
    filename: "[name].js",
    path: path.join(__dirname, "dist"),
    publicPath: "/dist/",
  },
};
```

---

## 프로젝트 실행하기

1. github 에서 프로젝트를 내려받는다.  
2. 프로젝트 디렉토리로 이동 (프로젝트 폴더명 : frontend)  
3. package.json 설정된 프로젝트 의존 라이브러리 설치  
4. 프로젝트 실행!  
5. 브라우저에서 [localhost:9000](http://localhost:9000) 으로 이동.  

```bash
// 1. download projects from github
git clone https://github.com/BanManJo/frontend
// 2. move to project path
cd frontend
// 3. install the dependencies for this project in package.json
npm i --also=dev
// 4. run the projects
npm run dev
```

## web3 연동

1. web3 설치
npm install web3

2. package.json 파일 dependencies에 web3 추가 확인.

"dependencies": {

"vue": "^2.6.14",

"web3": "^1.5.2"

},

3. index.html 파일 <head>부분에 <script>부분 추가 .

<head>

<script src="node_modules/web3/dist/web3.min.js"></script>

</head>

## 메타마스크 설치 및 연동

[https://metamask.io/download.html](https://metamask.io/download.html)

1. Install MetaMask for Chrome
2. Add to Chrome
3. 확장프로그램 추가
4. 메타마스크 실행
5. 이더리움 메인넷에서 Ropsten network로 변경
6. 지갑 주소 복사
7. 웹페이지 주소 입력란에 붙여넣기 후 계정 잔액 나오는지 확인.

참고) test.js 파일 메타마스크 연결 코드 부분 

```jsx
   window.addEventListener("load", function() {
  if (typeof web3 !== "undefined") {
    console.log("Web3 Detected! " + web3.currentProvider.constructor.name);
    window.web3 = new Web3(web3.currentProvider);
  } else {
    console.log("No Web3 Detected... using HTTP Provider");
    window.web3 = new Web3(
      new Web3.providers.HttpProvider(
        "https://ropsten.infura.io/v3/136f41840198485f8491ee2e196820d1"
      )
    );
  }
});
    ```

