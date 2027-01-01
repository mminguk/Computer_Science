# MySQL 엔진의 잠금

- 스토리지 레벨 잠금
- MySQL 엔진 잠금

MySQL 엔진은 MySQL 서버에서 스토리지 엔진을 제외한 나머지 부분이며, MySQL 레벨의 잠금은 모든 스토리지 엔진에 영향을 미친다. 스토리지 엔진 레벨의 잠금은 스토리지 엔진 간 상호 영향을 미치지 않는다. MySQL 엔진에서는 메타데이터 락, 네임드 락이라는 기능도 제공한다.

## 글로벌 락

`FLUSH TABLES WITH READ LOCK` 명령으로 획득할 수 있으며, 영향을 미치는 범위는 MySQL 서버 전체로 MySQL에서 제공하는 잠금 가운데 가장 범위가 크다. 

한 세션에서 글로벌 락을 획득하면 다른 세션에서 SELECT를 제외한 대부분의 DDL 문장이나 DML 문장을 실행하는 경우 글로벌 락이 해제될 때까지 해당 문장이 대기 상태로 남는다.

여러 데이터베이스에 존재하는 MyISAM이나 MEMORY 테이블에 대해 mysqldump로 일관된 백업을 받아야 할때는 글로벌 락을 사용해야 한다.

---

테이블에 읽기 잠금을 걸기 전에 먼저 테이블을 플러시해야 하기 때문에 테이블에 실행 중인 모든 종류의 쿼리가 완료되야 한다. 

최악의 케이스로는 MySQL 서버의 모든 테이블에 대한 INSERT, UPDATE, DELETE 쿼리가 아주 오랜 시간동안 실행되지 못하고 기다릴 수 있다.

---

MySQL 8.0 버전부터는 InnoDB가 기본 스토리지 엔진으로 채택되면서 가벼운 글로벌 락의 필요성이 생겼다.

이때부터 Xtrabackup이나 Enterprise Backup과 같은 백업 툴들의 안정적인 실행을 위해 백업 락이 도입되었다.

특정 세션에서 백업 락을 획득하면 모든 세션에서 테이블의 스키마나 사용자의 인증 관련 정보를 변경할 수 없게 된다.

- 데이터베이스 및 테이블 등 모든 객체 생성 및 변경, 삭제
- REPAIR TABLE과 OPTIMIZE TABLE 명령
- 사용자 관리 및 비밀번호 변경

하지만 백업 락은 일반적인 테이블의 데이터 변경은 허용된다.

일반적인 MySQL 서버의 구성은 소스 서버, 레플리카 서버로 구성된다. 주로 백업은 레플리카 서버에서 실행된다. 하지만 백업이 글로벌 락을 획득하면 복제는 백업 지연 시간만큼 지연될 수밖에 없다. 

레플리카 서버에서 백업을 실행하는 도중에 소스 서버에 문제가 생기면 레플리카 서버의 데이터가 최신 상태가 될 때까지 서비스를 멈춰야 할수도 있다. 물론 Xtrabackup이나 Enterprise Backup 툴들은 모두 복제가 진행 중에도 일관된 백업을 만들 수 있다. 그렇지만 도중에 스키마 변경이 실행되면 백업은 실패하게 된다. 

MySQL의 백업 락은 이런 목적으로 도입되었으며, 백업의 실패를 막기위해 DDL 명령이 실행되면 복제를 일시 중지하는 역할을 한다.

## 테이블 락

개별 테이블 단위로 설정되는 잠금이며, 명시적 또는 묵시적으로 특정 테이블의 락을 획득할 수 있다.

- 명시적: LOCK TABLES table_name [READ | WRITE] 명령으로 특정 테이블의 락 획득
    - MyISAM 뿐만 아니라 InnoDB 스토리지 엔진을 사용하는 테이블도 동일
    - UNLOCK TABLES 명령으로 잠금을 반납한다.
    - 특별한 상황이 아니면 애플리케이션에서 사용할 필요가 없다.
- 묵시적: MyISAM이나 MEMORY 테이블에 데이터를 변경하는 쿼리를 실행하면 발생 한다.
    - 쿼리가 실행되는 동안 자동으로 획득했다가 쿼리가 완료된 후 자동 해제된다.
    - InnoDB 테이블의 경우에는 단순 데이터 변경 쿼리로 인해 묵시적인 테이블 락이 설정되지는 않음
    - 스키마를 변경하는 쿼리의 경우에만 영향을 미친다.

## 네임드 락

GET_LOCK() 함수를 이용해 임의의 문자열에 대해 잠금을 설정할 수 있다. 테이블이나 레코드 또는 AUTO_INCREMENT와 같은 데이터베이스 객체가 아닌 것이 특징이다.

단순히 사용자가 지정한 문자열에 대해 획득하고 반납(해제)하는 잠금이다. 여러 클라이언트가 상호 동기화를 처리해야 할 때 네임드 락을 사용하면 쉽게 해결 할 수 있다.

```sql
SELECT GET_LOCK('mylock', 2); // mylock이라는 문자열에 대해 잠금을 획득한다
//이미 잠금을 사용 중이면 2초 동안만 대기한다.

SELECT IS_FREE_LOCK('mylock'); // mylock이라는 문자열에 대해 잠금이 설정되어 있는지 확인

SELECT RELEASE_LOCK('mylock'); // mylock이라는 문자열에 대해 획득했던 잠금을 해제한다.
// 3개 함수 모두 정상적으로 락을 획득하거나 해제한 경우는 1, 아니면 0이나 NULL이다. 
```

많은 레코드에 대해서 복잡한 요건으로 레코드를 변경하는 트랜잭션에 유용하게 사용할 수 있다. 

배치 프로그램처럼 한꺼번에 많은 레코드를 변경하는 쿼리는 자주 데드락의 원인이 되곤 한다. 이러한 경우에 동일 데이터를 변경하거나 참조하는 프로그램끼리 분류해서 네임드 락을 걸고 쿼리를 실행하면 아주 간단히 해결할 수 있다. 

MySQL 8.0 버전부터는 네임드 락을 중첩해서 사용할 수 있게 됐으며, 현재 세션에서  획득한 네임드 락을 한 번에 해제하는 기능도 추가됐다.

```sql
SELECT GET_LOCK('mylock_1', 10);

SELECT GET_LOCK('mylock_2', 10);

SELECT RELEASE_ALL_LOCKS(); // mylock_1과 mylock_2를 동시에 모두 해제
```

## 메타데이터 락

데이터베이스 객체의 이름이나 구조를 변경하는 경우에 획득하는 잠금이다. “RENAME TABLE tab_a TO tab_b” 같이 테이블의 이름을 변경하는 경우 자동으로 획득하는 잠금이다. RENAME TABLE 명령의 경우 원본 이름과 변경될 이름 두 개 모두 한꺼번에 잠금을 설정한다.

실시간으로 테이블을 바꿔야 하는 요건이 배치 프로그램에서 자주 발생한다.

```sql
RENAME TABLE rank TO rank_backup, rank_new TO rank;
```

다음과 같이 하나의 RENAME TABLE 명령문에 두 개의 RENAME 작업으로 한꺼번에 실행하면 실제 애플리케이션에서는 “Table not found rank”와 같은 상황을 발생시키지 않고 적용하는 것이 가능하다. 
만약 이러한 작업을 2개로 나눠서 실행하면 아주 짧은 시간동안 rank 테이블이 존재하지 않는 순간이 생기며 "Table not found rank" 오류를 발생시킨다.

때로는 메타데이터 잠금과 InnoDB의 트랜잭션을 동시에 사용해야 하는 경우도 있다. 예를 들어 다음과 같이 INSERT만 실행되는 로그 테이블을 가정하자.
```sql
CREATE TABLE access_log (
    id BIGINT NOT NULL AUTO_INCREMENT,
    client_ip INT UNSIGNED,
    access_dttm TIMESTAMP,
    ...,
    PRIMARY KEY(id)
);
```

그런데 어느 날 이 테이블의 구조를 변경해야 할 요건이 발생했다. 이럴때는 새로운 구조의 테이블을 생성하고 먼저 최근의 데이터까지는 프라이머리 키인 id값을 범위별로 나눠서 여러 개의 스레드로 빠르게 복사한다.
```sql
CREATE TABLE access_log_new (
    id BIGINT NOT NULL AUTO_INCREMENT,
    client_ip INT UNSIGNED,
    access_dttm TIMESTAMP,
    ...
    PRIMARY KEY (id)
) KEY_BLOCK_SIZE=4;

INSERT INTO access_log_new SELECT * FROM access_log WHEHE id>=0 AND id<10000;
INSERT INTO access_log_new SELECT * FROM access_log WHEHE id>=10000 AND id<20000;
INSERT INTO access_log_new SELECT * FROM access_log WHEHE id>=20000 AND id<30000;
INSERT INTO access_log_new SELECT * FROM access_log WHEHE id>=30000 AND id<40000;
```

나머지 데이터는 트랜잭션과 테이블 잠금, RENAME TABLE 명령으로 응용 프로그램 중단 없이 실행할 수 있다.
이때 남은 데이터를 복사하는 시간 동안은 테이블의 잠금으로 인해 INSERT를 할 수 없게 된다. 아주 최근 데이터까지 복사하는 것이 좋다.
```sql
    SET autocommit=0;

    LOCK TABLES access_log WRITE, access_log_new WRITE;

    SELECT MAX(id) as @MAX_ID FROM access_log_new;
    INSERT INTO access_log_new SELECT * FROM access_log WHERE px>@MAX_ID;
    COMMIT;

    RENAME TABLE aceesee_log TO access_log_old, access_log_new TO access_log;
    UNLOCK TABLES;

    DROP TABLE access_log_old;
```
