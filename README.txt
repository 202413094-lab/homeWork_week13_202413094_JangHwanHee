[v1 → v2 변경 내용]
index.html의 제목 문구를 "Release v1 is online."에서 "Release v2 is online."으로 변경했다.

[실행 방법]
1. Docker Desktop을 실행한다,
2. 저장소를 내려받고 Dockerfile과 index.html이 있는 폴더에서 PowerShell을 연다.
3. docker build -t wsd13ko:v2 .로 v2 이미지 빌드.
4. docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2로 컨테이너 실행.
5. 브라우저에서 http://127.0.0.1:18383/에 접속해 "Release v2 is online." 문구 확인
