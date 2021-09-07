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

