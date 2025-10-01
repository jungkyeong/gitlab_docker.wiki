### 사전 세팅 절차

1. Ubuntu에 git으로 된 이름의 계정 생성
2. 폴더 생성
* /home/git/data/gitlab 경로에 backups, config, data, logs, ssl 폴더 생성
* ssl 에 self sign 용으로 등록할 인증서 및 개인키 생성

### 실행 절차

1. 실행 (저장소가 세팅되는 동안 몇 분 정도 걸림)
* docker-compose up -d
* docker start gitlab

2.1 디버깅(로그 조회)
* docker logs -f gitlab

2.2 터미널 접근
* sudo docker exec -it gitlab /bin/bash 

3. 컨테이너 삭제
* docker stop gitlab
* docker-compose down -v

