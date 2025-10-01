### 사전 세팅 절차

1. Ubuntu에 git으로 된 이름의 계정 생성
2. 폴더 생성
* /home/git/data/gitlab 경로에 backups, config, data, logs, ssl 폴더 생성
* ssl 에 self sign 용으로 등록할 인증서 및 개인키 생성

* SSL 디렉토리 생성
* sudo mkdir -p /home/git/data/gitlab/ssl

* 자체 서명 인증서 생성 (10년 유효)
* sudo openssl req -x509 -nodes -days 3650 -newkey rsa:2048 \
*   -keyout /home/git/data/gitlab/ssl/gitlab.key \
*   -out /home/git/data/gitlab/ssl/gitlab.crt \
*   -subj "/C=KR/ST=Seoul/L=Seoul/O=MyOrg/CN=192.168.0.12"

* 권한 설정
* sudo chmod 600 /home/git/data/gitlab/ssl/gitlab.key
* sudo chmod 644 /home/git/data/gitlab/ssl/gitlab.crt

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

### 참고 사항
* 인증서와 키는 192.168.0.1.CRT, 192.168.0.1.KEY 이런 이런 식으로 생성되어 볼륨 저장소에 등록되어 있어야 함
*  git 저장소 크기: client_max_body_size 에서 설정
 





