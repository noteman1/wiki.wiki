# consumer lag monitor

[burrow](https://github.com/linkedin/Burrow)

# Message broker vs Event broker

## Message broker
* rabbitmq
* redis queue

## event broker
* kafka
* AWS 키네시스

메세지 브로커는 이벤트 브로커로 역할을 할 수 없지만
이벤트 브로커는 메세지 브로커로 역할을 할 수 있다.

메세지 브로커는
메세지를 보내고 처리하고 삭제한다

이벤트 브로커는
삭제하지 않는다

# install

최소 3개
AWS t2 micro * 3
최소 1G memory 이상 필요

## zookeeper
```sh
$ wget https://archive.apache.org/dist/zookeeper/zookeeper-3.4.12/zookeeper-3.4.12.tar.gz
$ tar xvf zookeeper-3.4.12.tar.gz
```
### config zookeeper
zookeeper/conf/zoo.cfg
```cfg
tickTime=2000
dataDir=/var/lib/zookeeper
clientPort=2181
initLimit=20
syncLimit=5
server.1=test-broker01:2888:3888
server.2=test-broker02:2888:3888
server.3=test-broker03:2888:3888
```
### zookeeper Ensembles
각 zookeeper마다 myid에 해당하는 숮자 기입
```sh
$ cat /var/lib/zookeeper/myid
1
```
참고:
test-broker01
test-broker02
test-broker03
## Run zookeeper
```sh
$ ./bin/zkServer.sh start
ZooKeeper JMX enabled by default
Using config: /home/ec2-user/zookeeper-3.4.12/bin/../conf/zoo.cfg
Strating zookeeper ... STARTED
```

[설치 참고 블로그 글](https://blog.voidmainvoid.net/325)
