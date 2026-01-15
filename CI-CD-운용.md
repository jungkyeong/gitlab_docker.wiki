## 개요
- CI/CD에서의 gitlab 운용 방안 정리

### 전체적인 구성 및 흐름
1. GitLab: 개발자가 소스 코드를 푸시합니다.
2. Jenkins (CI): 소스를 빌드하고, 이미지를 생성하여 Harbor에 푸시한 뒤, 배포용 Git 저장소의 태그 정보를 업데이트합니다.
3. Harbor: 빌드된 이미지를 저장하고 취약점을 스캔합니다.
4. ArgoCD (CD): 배포용 Git 저장소의 변경사항을 감지하여 Kubernetes에 반영합니다.

### 구축 단계
1. Jenkins에서 각 솔루션 연동
- GitLab 연결: Jenkins에서 GitLab 소스를 긁어오기 위한 SSH Key 또는 Access Token.
- Harbor 연결: Docker 이미지를 Push하기 위한 Harbor 계정 정보 (ID/PW).
- GitLab(배포용) 연결: 빌드 후 YAML 파일의 이미지 버전을 수정하고 다시 Push하기 위한 권한.

2. Jenkins CI 파이프라인 작성 
- Jnekins가 Gitlab에서 소스코드를 가져온뒤, 빌드 및 테스트
- docker push를 통해 Harbor에 업로드
- yaml 파일의 이미지 태그를 새 버전으로 수정하고 git commit& push

3. ArgoCD Application 설정
- ArgoCD 관리 화면에서 새로운 Application을 생성합니다.
- Source: 배포용 Git 저장소 주소를 입력합니다 (애플리케이션 소스 저장소가 아님에 주의)
- Path: YAML 파일(K8s Manifest)이 위치한 경로.
- Destination: 배포될 Kubernetes 클러스터와 네임스페이스(Namespace).
- Sync Policy: Automatic으로 설정하면 Jenkins가 YAML을 수정하는 즉시 K8s에 반영됩니다.

4, Kubernetes Manifest 준비
- 배포용 Git 저장소에는 Kubernetes가 이해할 수 있는 설정 파일들이 필요합니다.
- deployment.yaml: 앱 실행 설정 (이미지 경로, 리소스 제한 등).
- service.yaml: 네트워크 노출 설정.
- ingress.yaml: 외부 접속 주소 설정.



### git 관리
1. git 태그 운영 관리
- git tag: 특정 커밋을 이름표처럼 고정해서 표시하는 기능
- Lightweight Tag (가벼운 태그)
  - 단순히 커밋에 이름만 붙임
  - git tag v1.0.0
- Annotated Tag (주석 태그)
  - 릴리스용으로 적합, 태그 작성자, 날짜, 메시지 포함
  - git tag -a v1.0.0 -m "첫 번째 릴리스"

- tag 확인
  - 전체 태그 목록: git tag
  - 패턴 검색: git tag -l "v1.*"
  - 상세 정보 보기: git show v1.0.0