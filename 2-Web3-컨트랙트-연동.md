### web3 설치
```
npm install web3
```
### package.json 파일 dependencies에 web3 설치 확인
```
"dependencies": {

"vue": "^2.6.14",

"web3": "^1.5.2"

},
```
### index.html 파일 <head>부분에 <script>부분 추가
```
<head>

<script src="node_modules/web3/dist/web3.min.js"></script>

</head>
```

### frontend 폴더 안에 contracts 파일 생성
```
C:\Users\admin\gitFolder\frontend> mkdir contracts
```

### 배포가 완료된 Demo.json 파일 가져오기
1. chainserver/build\contracts 안에 있는 Demo.json 파일 복사
2. frontend/contracts 에 붙여넣기

### test.js 파일 주소 수정
```
function getContract() {
  readTextFile("./Demo.json", function(data) {
    // change to contract address (Demo)
    const address = "0x3eA2073DE1aaAA3A03D189eC5114F15e5f555021"; 
    const ABI = JSON.parse(data).abi;
    Demo = new web3.eth.Contract(ABI, address);
    console.log(Demo);
  });
}
```
```
const address = "0x3eA2073DE1aaAA3A03D189eC5114F15e5f555021";
```
0x3eA2073DE1aaAA3A03D189eC5114F15e5f555021 주소 부분 자신의 ganache 계정 주소로 변경