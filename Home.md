#  Beluga / Garuda PaaS

## 클라우드 컴퓨팅 및 Docker 기반 분산 시스템 강의
### 이론: 
1. https://www.slideshare.net/secret/2WQ6Rm1cfvEQGc

### 실습:
1. 버츄얼 박스 세팅 - https://github.com/TheOpenCloudEngine/beluga/blob/dev-ops/docs/training-vb.md
1. 도커 교재 - https://github.com/TheOpenCloudEngine/beluga/blob/dev-ops/docs/training-docker.md
1. 메소스 교재- https://github.com/TheOpenCloudEngine/beluga/blob/dev-ops/docs/training-mesos.md
1. 마라톤 교재- https://github.com/TheOpenCloudEngine/beluga/blob/dev-ops/docs/training-marathon.md
1. Haproxy 교재 - https://github.com/TheOpenCloudEngine/beluga/blob/dev-ops/docs/training-proxy.md
1. 밸루가 교재 - https://github.com/TheOpenCloudEngine/beluga/tree/dev-ops
7. MSA 교재 - https://s3.ap-northeast-2.amazonaws.com/beluga-uengine/tutorial/%E1%84%8B%E1%85%A9%E1%84%91%E1%85%B3%E1%86%AB%E1%84%89%E1%85%A9%E1%84%89%E1%85%B3+%E1%84%8F%E1%85%B3%E1%86%AF%E1%84%85%E1%85%A1%E1%84%8B%E1%85%AE%E1%84%83%E1%85%B3+%E1%84%80%E1%85%AA%E1%84%8C%E1%85%A5%E1%86%BC-IAM.pptx

### 설치관련:
1. JDK 설치
 http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html

1. Apache maven 설치
 https://maven.apache.org/download.cgi 의 Files 에서 binary zip 이나 tar를 다운로드 후 압축해제 후, Path 설정을 <압축해제폴더>/bin 을 추가

1. Cloud Foundry CLI 설치
 https://github.com/cloudfoundry/cli/releases

1. 샘플코드 설치
https://github.com/TheOpenCloudEngine/beluga/raw/master/jinyoungapp.zip

1. 빌드 명령: 
>         cd jinyoungapp <-- 압축을 푼 위치 (이 속에 pom.xml 이 있어야 함)
>         mvn package

1. CF 명령:

> cf push spring-music-jjy -i 1 -m 512M -n spring-music-jjy -p spring-music.war
