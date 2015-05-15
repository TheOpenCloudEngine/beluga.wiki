Garuada Master API
==================

가루다 마스터는 클러스터를 생성하고 관리할 수 있으며, 사용자의 APP을 클러스터에 실행시키고 관리하기 위해 Mesos-marathon과 통신한다. 모든 명령은 REST API를 통해 제어가능하다.

REST API 액션처리
-------------------

대부분의 작업요청은 결과가 나올때까지 수초에서 수분동안 대기해야한다. 하지만 REST API는 즉시 응답을 주어야하므로, 
각 요청에 대해 Action ID를 부여하여 먼저 리턴한뒤, 지속적으로 해당 Action ID를 조회하여 상태를 확인하는 방법을 사용한다.

#### 조회 URI
```GET /v1/<리소스ID>/actions/<액션ID>```

##### 결과
```
{
  "action": {
    "id": 36077293,
    "status": "in-progress",
    "type": "delete",
    "started_at": "2014-11-04T17:08:03Z",
    "completed_at": null,
  }
}
```

클러스터
---------

#### 1. 클러스터생성
```POST /v1/clusters```

##### 파라미터

* ```id``` : 클러스터 ID

* ```name``` : 클러스터 이름

* ```iaas_type``` : IaaS타입. 값: OpenStack, AWS, DigitalOcean 등..

* ```region``` : IaaS제공자에서 지원하는 데이터센터 지역. OpenStack과 같이 사내인프라의 경우 local를 사용하고, AWS의 경우는 Tokyo, Oregon등으로 사용. 각 제공자의 API호출을 통해 리스트를 받아온다.

* ```work_instance_type``` : 작업인스턴스 유형. 생성목적에 따라서 인스턴스는 고사양 또는 저사양으로 선택할수 있다. 제공자의 API를 통해 인스턴스 타입 리스트를 받아온다. 예) 1GB/1CPU 30GB SSD

* ```work_instance_size``` : 작업인스턴스 갯수. 마스터인스턴스 갯수는 정해져있으나, 작업용은 관리자의 선택에 따라 갯수조절이 가능하다. 

* ```image``` : vm에 설치될 이미지. 모든 이미지는 미리 Snapshot으로 만들어두고 사용하는 것이 효율적으므로, 이 옵션은 삭제고려대상. 예) Ubuntu14.04 x64

* ```ssh_key``` : 자신의 ~/.ssh/id_rsa.pub의 키이다. 각 vm접근은 아이디, 패스워드가 아닌 ssh 키로 접근하게 하여 이때 기본적으로 사용할 ssh키를 전달하여, 모든 vm의 authorized_key에 입력되게 한다.

##### 결과
```
HTTP/1.1 200 OK
 {
     "cluster" : {
          "id" :  .. ,
          "name" : … ,
          "iaas_type" : … ,
          "region" : … ,
          "work_instance_type" : … ,
          "work_instance_size" : … ,
          "image" : .. ,
          "ssh_key" : … ,
          "created_at" : ...
     }
 } 
```

#### 2. 클러스터 정보
```GET /v1/clusters/<클러스터ID>```

##### 결과
```
HTTP/1.1 200 OK
 {
     "cluster" : {
          "id" :  .. ,
          "name" : … ,
          "iaas_type" : … ,
          "region" : … ,
          "work_instance_type" : … ,
          "work_instance_size" : … ,
          "image" : .. ,
          "ssh_key" : … ,
          "created_at" : ...
     },
     "instances": {
          "load_balancer" : [
               {
                    "id" : "dev-lb-1",
                    "ip_address" : "10.0.1.50",
                    "memory" : 1024,
                    "vcpus" : 1,
                    "disk" : 30,
                    "status" : "active",
                    "image" : "ubuntu 14.04 x64 vmlinuz-3.13.0-37-generic",
                    "created_at" : "2014-11-14T16:36:31Z",
                    "region" : "local"
               }
          ],
          "db" : [

          ],     
          "registry" : [

          ],
          "master" : [

          ],
          "worker" : [

          ],
     }
 } 
```

#### 3. 클러스터 리스트
```GET /v1/clusters```

결과
```
{
     "clusters" : [ 
        {
          "id" :  .. ,
          "name" : … ,
          "iaas_type" : … ,
          "region" : … ,
          "work_instance_type" : … ,
          "work_instance_size" : … ,
          "image" : .. ,
          "ssh_key" : … ,
          "created_at" : ...
        },
        "instances": {
             …..
        },

        //또 다른 클러스터.
    ]
}
```

#### 4. 클러스터 변경
```POST /v1/clusters/<클러스터ID>/actions/<액션타입>```

수정, 삭제등의 작업을 수행한다.

##### 액션타입 :
* ```delete``` : 클러스터 삭제
* ```rename``` : 클러스터 이름변경
* ```resize``` : 작업서버갯수 조정 
* ```retype``` : 서버사양 조정

##### 4.1. 클러스터 삭제
```POST /v1/clusters/<클러스터ID>/actions/delete```

##### 파라미터
```
{
     "type" : "delete"
}
```

##### 결과
```
content-type: application/json; charset=utf-8
status: 201 Created
{
  "action": {
    "id": 36077293,
    "status": "in-progress",
    "type": "delete",
    "started_at": "2014-11-04T17:08:03Z",
    "completed_at": null,
  }
}
```

##### 4.2. 클러스터 이름변경
```POST /v1/clusters/<클러스터ID>/actions/rename```

##### 파라미터 
```
{
     "type" : "rename"
     "name": <이름>
}
```

##### 결과
```
content-type: application/json; charset=utf-8
status: 201 Created
{
  "action": {
    "id": 36077293,
    "status": "in-progress",
    "type": "rename",
    "started_at": "2014-11-04T17:08:03Z",
    "completed_at": null,
  }
}
```

##### 4.3. 작업서버갯수 조정
```POST /v1/clusters/<클러스터ID>/actions/resize```

##### 파라미터
```
{
     "type" : "resize",
     "work_instance_size" : <갯수>
}
```

##### 결과
```
content-type: application/json; charset=utf-8
status: 201 Created
{
  "action": {
    "id": 36077293,
    "status": "in-progress",
    "type": "resize",
    "started_at": "2014-11-04T17:08:03Z",
    "completed_at": null,
  }
}
```

##### 4.4. 서버사양 조정
```POST /v1/clusters/<클러스터ID>/actions/retype```

##### 파라미터
```
{
     "type" : "retype",
     "work_instance_type" : <타입>
}
```

##### 결과
```
content-type: application/json; charset=utf-8
status: 201 Created
{
  "action": {
    "id": 36077293,
    "status": "in-progress",
    "type": "retype",
    "started_at": "2014-11-04T17:08:03Z",
    "completed_at": null,
  }
}
```