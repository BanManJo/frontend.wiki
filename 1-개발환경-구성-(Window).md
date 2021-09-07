##### 사용하는 패키지 리스트
- vue
- vuex
- vue-router
- vue-loader
- webpack
- webpack-dev-server
- web3
## Node 설치
### nvm (Node Version Manager) 설치
```
https://github.com/coreybutler/nvm-windows/releases
```
→ 위 링크에서 nvm-setup.zip 설치  
### node 14.17.0 설치
```
nvm install v14.17.0
```
### 설치된 node 리스트 확인
```
nvm list
```
#### node 리시트 결과
```
 * 14.17.0 (Currently using 64-bit executable)
```
### git 클론
```
git clone https://github.com/BanManJo/frontend.git
```
### 프로젝트 디렉토리 이동
```
cd frontend
```
### 의존성 패키지 설치 (package.json 에 기록됨)
```
npm i
```
### 프로젝트 실행 (webpack-dev-server 사용)
```
npm run dev
```
### 브라우저에서 확인
[localhost:9000](http://localhost:9000)