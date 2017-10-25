# DevOps Container RHEL7.2 구축

 - [DC/OS Overview](#dcos-overview)
 - [DC/OS install](#dcos-install)
   - [Hardware Prerequisites](#hardware-prerequisites)
      - [Bootstrap node](#bootstrap-node)
      - [Master node](#master-node)
      - [Agent nodes](#agent-nodes)
   - [Software Prerequisites](#software-prerequisites)
      - [Docker](#docker)
      - [All Nodes](#all-nodes)
      - [Bootstrap_ node](#bootstrap_-node)
      - [Cluster-nodes](#cluster-nodes)
   - [Installation Guide](#installation-guide)
      - [Configure your cluster](#configure-your-cluster)
      - [Install DCOS](#install-dcos)
      - [Backup installer files](#backup-installer-files)
   - [CLI install](#cli-install)
      - [Installing](#installing)
      - [Configuring](#configuring)
      - [Updating](#updating)
 - [Networking](#networking)
   - [Marathon-LB](#marathon-lb)
      - [Installing and Customizing](#installing-and-customizing)
      - [Marathon-LB for Externally Load Balanced App](#marathon-lb-for-externally-load-balanced-app)
      - [Marathon-LB for Internal and External Load Balancing](#marathon-lb-for-internal-and-external-load-balancing)
      - [Marathon-LB Reference](#marathon-lb-reference)
   - [Mesos-DNS](#mesos-dns)
      - [Service Naming](#service-naming)
      - [Mesos DNS API](#mesos-dns-api)
 - [Administering Clusters](#administering-clusters)
   - [Scale Master Nodes](#scale-master-nodes)
   - [Adding Agent Node](#adding-agent-node)
   - [Remove Agent Node](#remove-agent-node)
   - [IP Change](#ip-change)

# DC/OS Overview

DC/OS (데이터 센터 운영 체제)는 Apache Mesos 분산 시스템 커널을 기반으로하는 오픈 소스 분산 운영 체제입니다. 

DC/OS 는 단일 인터페이스에서 클라우드 또는 사내 구축 환경의 여러 시스템을 관리합니다. 

DC/OS 는 컨테이너, 분산 서비스 및 레거시 응용 프로그램(하둡 포함) 을 해당 컴퓨터에 배포합니다.

또한 네트워킹, 서비스 디버커러비, 자원관리를 제공하며, DNS 를 통해 서비스간의 통신을 지원합니다. 

![](images/dcos/dcos-architecture-layers.png)![](images/dcos/dcos-architecture-layers.png)


# DC/OS install

본 문서는 DC/OS 를 RHEL7.2 이상, CentOS 7 이상 에서 구축하고 노드를 관리하는 법에 대해 기술합니다.


## Hardware Prerequisites

하나의 부트 스트랩 노드, 홀수 개의 메소스 마스터 노드 및 임의의 수의 메소스 에이전트 노드가 있어야합니다.

### Bootstrap node

DC / OS 설치가 실행되는 노드: 

 - 2 코어, 4GB RAM, 50GB HDD 가 있는 노드 1 개.
 - 암호화되지 않은 SSH 키. (암호화 된 SSH 는 지원되지 않음)
 
SSH 키는 모든 노드에 접근할 수 있는 키여야 합니다.

* 중요 : 부트 스트랩 노드는 클러스터 노드와 분리되어 있어야합니다.











