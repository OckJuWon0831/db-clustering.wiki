# 시작하기에 앞서... 🚀
상당한 양의 트래픽을 감당하는 시스템을 설계, 혹은 관리한다고 가정해보자.

성공적으로 서비스를 이용자들에게 제공하기 위해서, DB 계층에서 고민하거나 대응해야할 요소들은 대표적으로 다음과 같다.

1. 어떤 종류의 DB 서버를 운용할지

2. DB의 규모 확장을 어느 방향으로 할 것인지?
---

### 1) DB 서버 선택
처리하는 데이터의 종류에 따라, RDBMS나 NoSQL, 둘 중 어떤 저장소를 주로 사용할지 정할 수 있다.

혹은, 무상태(Stateless) 웹 계층으로 구성 및 개발한다 가정한다면, 세션 데이터를 처리할 저장소를 위해 Cache system를 포함한 3가지 데이터베이스 중 하나를 선택해야 할 수 있다.

RDBMS의 대표적인 서비스로는 Oracle이나 MySQL, PostgreSQL이 있으며,
NoSQL은 MongoDB, Casandra가 있다. Cache system으로는 Redis가 있다.

### 2) Scale out VS. Scale up
수직적 규모 확장 방식은, 장애에 대한 페일오버나 DB 다중화 방안을 제시하지 않는다. 

또한, 2023년 기준, 하드웨어적으로 높은 혁신과 발전을 이루었다 한들, 한 서버에 고사양 자원을 추가하는 행위는 본질적으로 한계가 있을 수 밖에 없다.

Sacle out은 더 높은 성능을 제공할 수 있으며, 안정적이고, 높은 가용성을 지니고 있다. 대규모 트래픽을 처리하는 애플리케이션에 적합하다.

## 🔍 프로젝트 설명
![db-clustering drawio](https://github.com/OckJuWon0831/db-clustering/assets/114837587/da3bc951-21f9-4bdc-b660-e6a2071a6c44)

1. Stateless 웹 계층을 위한 아키텍쳐 설계 및 구현

2. DB replication을 위한 Master - slave 아키텍쳐
  > - MySQL을 AWS RDS에 배포 후, replicate하여, Read operation 만을 전담할 slave server와 분리한다.

3. 사용자의 상태 정보를 담당할 shared storage로, Redis를 사용한다.

## 📚 Stack
### - Language
> Java

### - Web Framework
> Spring(Boot)

### - Web MVC library 
> Spring Web MVC

### - DB
> MySQl 8.1.0 (InnoDB)

### - DB Library 
> JDBC, Spring Data JPA, QueryDsl

### - Cache system 
> Redis


