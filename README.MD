# Jenkins Maven Build Test

Jenkins·Cloud Build 파이프라인 실습에 사용한 간단한 Maven Webapp입니다. WAR를 빌드해 Tomcat 컨테이너 이미지로 만들고 Kubernetes에 배포하는 흐름을 테스트합니다.

## 구성

| 파일 | 내용 |
|---|---|
| `pom.xml`, `src/main/webapp/` | JSP Webapp (`ROOT.war`로 패키징) |
| `Dockerfile` | Tomcat 8.5 이미지에 `target/ROOT.war`를 배포 |
| `cloudbuild.yaml` | Cloud Build의 `mvn clean package` 단계 |
| `mvn_test.yml` | Kubernetes Deployment와 NodePort Service |
| `packages/` | MariaDB JDBC 드라이버 |
| `auto_push.sh` | 변경 사항 일괄 커밋·푸시 스크립트 |

## 빌드

```bash
mvn clean package            # target/ROOT.war 생성
docker build -t mvn_project .
```

Tomcat 배포본은 저장소에 두지 않고 `docker build` 중 Apache 공식 archive에서 받습니다. 빌드 결과물(`target/`)은 커밋하지 않습니다.
