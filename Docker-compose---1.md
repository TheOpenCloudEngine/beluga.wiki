RHEL 버젼은 Docker EE 설치만 가능(비쌈). 설치시 Subscription 을 통해 발급받은 EE-URL 로 가능함.

```
$ export DOCKERURL='<DOCKER-EE-URL>'
```

Ubuntu Docker CE 버젼 설치.

```
--remove old version

sudo apt-get remove docker docker-engine docker.io

Recommended extra packages for Trusty 14.04
Unless you have a strong reason not to, install the linux-image-extra-* packages, which allow Docker to use the aufs storage drivers.

$ sudo apt-get update

$ sudo apt-get install \
    linux-image-extra-$(uname -r) \
    linux-image-extra-virtual
For Ubuntu 16.04 and higher, the Linux kernel includes support for OverlayFS, and Docker CE will use the overlay2 storage driver by default.

sudo apt-get update

sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

$ sudo apt-key fingerprint 0EBFCD88

pub   4096R/0EBFCD88 2017-02-22
      Key fingerprint = 9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88
uid                  Docker Release (CE deb) <docker@docker.com>
sub   4096R/F273FCD8 2017-02-22


amd64:

$ sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
armhf:

$ sudo add-apt-repository \
   "deb [arch=armhf] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
s390x:

$ sudo add-apt-repository \
   "deb [arch=s390x] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

sudo apt-get update

sudo apt-get install docker-ce

sudo docker run hello-world


```

## Docker swarm

### 오버레이 네트워크 트래픽을 사용할 경우 디폴트 포트

Open protocols and ports between the hosts
The following ports must be available. On some systems, these ports are open by default.

TCP port 2377 for cluster management communications
TCP and UDP port 7946 for communication among nodes
UDP port 4789 for overlay network traffic
If you are planning on creating an overlay network with encryption (--opt encrypted), you will also need to ensure ip protocol 50 (ESP) traffic is allowed.



### 스프링 클라우드 커미터의 블루 그린 디플로이 방법 제시.

```
This issue is more of a discussion that I want to open up to the community so we can figure this out. The goal is to use Eureka to facilitate blue-green deployments with 0 downtime.

Example 1: From application code

Say you have 2 instances of an app deployed using two distinct uris:

spring.application.name: api

---
spring.profiles: blue
eureka.instance.hostname: api-blue.example.com

---
spring.profiles: green
eureka.instance.hostname: api-green.example.com

Let's say both are up and healthy. You have a client app my-app that needs to make requests to api:

@RestController
@SpringBootApplication
@EnableDiscoveryClient
public class MyApp {

    @Bean
    @LoadBalanced
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }

    @RequestMapping("/hit-api")
    public Object hitApi() {
        return restTemplate().getForObject("https://api/something", Object.class);
    }

When green-api.example.com goes down for upgrade, it gracefully shuts down and deletes its registration from Eureka. my-app won't know this happened until it fetches the registry again, which happens every 30 seconds by default. So for up to 30 seconds, the @LoadBalanced RestTemplate will send requests to api-green.example.com even though its down.

There are a few things we can do:

Use Ribbon's support for retry

This doesn't work out of the box because the @LoadBalanced RestTemplate doesn't use Netflix's RestClient and related classes, which provide the retry functionality. One of the reasons for not using it is because it's deprecated, and doesn't support PATCH.

Use Spring Retry

By adding the following to my project:

    compile("org.springframework.boot:spring-boot-starter-aop")
    compile("org.springframework.retry:spring-retry")
// ...
@EnableRetry
public class MyApp {
// ...
    @Retryable
    @RequestMapping("/hit-api")
    public Object hitApi() {
// ...
A request made to api-green.example.com will error out, the RestTemplate with throw an exception, that exception breaks out of the @Retryable method and the method is executed again. Because the @LoadBalanced RestTemplate round robins, the next method execution tries a different server, api-blue.example.com which is still up. This works great.

The default is to retry on any exception, but you may need to narrow down which exceptions should be retried. In CloudFoundry, you get a 404 when the app is down, so to zero-in on such a HttpClientErrorException, it looks like you'll need to write a RetryPolicy which I haven't attempted.

Example 2: From Zuul

Let's say we've configured Zuul to proxy to apps registered with Eureka, and are using its retry support provided by Netflix classes:

@SpringBootApplication
@EnableDiscoveryClient
@EnableZuulProxy
public class ApiGatewayApplication {

    public static void main(String[] args) {
        SpringApplication.run(ApiGatewayApplication.class, args);
    }
}
zuul:
  routes:
    api:
      path: /api/**
      serviceId: api
      retryable: true
Here's where I got stuck, at least in CloudFoundry, because the 404 doesn't get handled by the retry logic in RequestSpecificRetryHandler and I don't see a way of customizing this as well.

Does anyone else have experiences to share in doing blue/green with Spring Cloud Netflix projects?

------------------------------------------------------------------------------------------------

ryanjbaxter commented on 24 Aug 2016
Thanks for starting this discussion @william-tran. It would be great if we could gather feedback here that we can either use to incorporate into a best practices article and/or use to make enhancements to Spring Cloud to make blue/green deployments easier.

You mention we don't use Netflix's RestCient in our LoadBalanced RestTemplate so you can't take advantage of the the retry logic, but yet when proxying through Zuul we can use the retry logic. Zuul is using ribbon under the covers so have you found that we are using Netflix's RestClient with Zuul then? I would imagine we would want to be consistent.

I also think in real world blue/green deployments there are probably a couple of other "phases" you go through as you do the deployment. In my mind you have 3 distinct steps in rolling out a new instance of a service.

1. Deploy the new version of the service. At this point the service is running in a production environment but is not reachable by any clients. As the service owner you will want to verify the service is working as you expect before allowing any clients access to the service so you might be running various tests against the new service version to make sure things work as expected. If the new version is not working as expected than you can kill it.
2. Assuming step 1 goes OK, than you may want to allow clients access to the service. In all likelihood you are going to want to do this slowly only allowing a portion of the requests to hit the new service version. You will want to monitor the performance of the new service version to make sure it is behaving as expected. If everything seems to be working as expected you will most likely increase traffic. If not than you will want to take the service instance offline and address any issues (this will reflect the scenario you describe above).
3. At some point once you are satisfied the new service version is working fine you will want to take the old version offline and direct all traffic to the new version (and perhaps scale up the number of instances). Again this is the scenario you describe above.
If there are other important steps in the process I am missing please let me know.
```