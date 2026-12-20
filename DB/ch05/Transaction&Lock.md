# 트랜잭션
트랜잭션을 지원하지 않는 MyISAM과 트랜잭션을 지원하는 InnoDB의 처리 방식 차이에 대해 볼 것이다.

## MySQL에서의 트랜잭션
트랜잭션은 하나의 논리적인 작업 셋에 하나의 쿼리가 있든 두 개 이상의 쿼리가 있든 관계없이
논리적인 작업셋 자체가 100% 적용되거나 아무것도 적용되지 않아야함을 보장해 주는 것이다.

트랜잭션의 관점에서 MyISAM과 InnoDB의 차이를 살펴볼 것이다.

다음과 같이 테스트용 테이블에 각각 레코드를 1건씩 저장한 후 
AUTO-COMMIT 모드에서 다음 문장을 MyISAM과 InnoDB에서 각각 실행할 것이다
```sql
CREATE TABLE tab_myisam(fdpk INT NOT NULL, PRIMARY KEY(fdpk)) ENGINE = MyISAM;
INSERT INTO tab_myisam (fdsk) VALUES(3);

CREATE TABLE tab_innodb(fdpk INT NOT NULL, PRIMARY KEY(fdpk)) ENGINE = INNODB;
INSERT INTO tab_innodb (fdsk) VALUES(3);

//AUTO-COMMIT 활성화
SET autocommit = ON;

INSERT INTO tab_myisam (fdsk) VALUES (1), (2), (3);
INSERT INTO tab_innodb (fdsk) VALUES (1), (2), (3);

SELECT * FROM tab_myisam;

SELECT * FROM tab_innodb;

```
실행해보면 두 INSERT 문장에서 프라이머리 키 중복 오류로 쿼리가 실패한다. 
그런데 두 테이블을 조회해 보면 차이가 난다. 

tab_myisam 테이블을 조회했을 때
```terminal
+------+
| fdpk |
+------+
|      |
|   1  |
|   2  |
|   3  |
+------+
```
tab_innodb 테이블을 조회했을 때
```terminal
+------+
| fdpk |
+------+
|      |
|   3  |
+------+
```

MyISAM 테이블에서는 오류가 발생했음에도 1, 2는 INSERT된 상태로 테이블에 그대로 남아있는 것을 볼 수 있다.
3을 저장하려 할 때 중복 키 오류가 발생하고 MyISAM 테이블은 INSERT된 1, 2를 그대로 두고 쿼리 실행을 종료시킨다.

반면 InnoDB 테이블에서는 쿼리 중 일부라도 오류가 발생하면 전체를 원 상태로 만든다는 트랜잭션의 원칙(원자성)대로
INSERT 문장 실행 전 상태로 복구했다. 

트랜잭션을 지원하지 않는 MyISAM 테이블애서 INSERT할 때의 트랜잭션을 구현하려면 꽤 긴 코드를 작성해서 구현해야 한다.
트랜잭션을 지원하는 InnoDB 테이블에서 처리하면 간단한 코드로 구현할 수 있다.

## 주의사항

## MySQL 엔진의 잠금
### 글로벌 락
### 테이블 락
### 네임드 락
### 메타데이터 락

## InnoDB 스토리지 엔진 잠금

## MySQL의 격리 수준





