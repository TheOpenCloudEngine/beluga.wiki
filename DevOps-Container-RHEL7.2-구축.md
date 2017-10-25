# DevOps Container RHEL7.2 구축
 - [DCOS install](#dcos-install)
   - [System Requirements](#system-requirements)
      - [Bootstrap node](#Bootstrap node)
      - [Master node](#Bootstrap node)
      - [Agent nodes](#Bootstrap node)
   - [Software Prerequisites]
      - [Docker](#Bootstrap node)
      - [All Nodes](#Bootstrap node)
      - [Bootstrap node](#Bootstrap node)
      - [Cluster nodes](#Bootstrap node)
   - [CLI Installation Guide]
      - [Configure your cluster](#Bootstrap node)
      - [Install DCOS](#Bootstrap node)
      - [Backup installer files](#Bootstrap node)
   - [CLI tool install]
      - [Installing](#Bootstrap node)
      - [Configuring](#Bootstrap node)
      - [Updating](#Bootstrap node)
 - [Networking](#dcos-install)
   - [Marathon-LB](#system-requirements)
      - [Installing and Customizing](#Bootstrap node)
      - [Marathon-LB for Externally Load Balanced App](#Bootstrap node)
      - [Marathon-LB for Internal and External Load Balancing](#Bootstrap node)
      - [Marathon-LB Reference](#Bootstrap node)
   - [Mesos-DNS](#system-requirements)
      - [Service Naming](#Bootstrap node)
      - [Mesos DNS API](#Bootstrap node)

- 클러스터 관리
  - 마스터 추가
  - 에이전트 추가
  - 마스터, 에이전트 삭제
  - 아이피 변경


- 서비스 무정지 배포 시나리오
- 서비스 무정지 롤백 시나리오
- 클러스터 Rest api authentication
- 통합 인증 요소
- DC OS Oauth0 => 로그인 워크어라운드 JWT Token

- eureka , zuul 로컬 과정
- gitlab 설치, ci 러너 등록, Dockerfile, yml 작성.

















