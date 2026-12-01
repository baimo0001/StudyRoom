# StudyRoom

[简体中文](README.md) · **English**

StudyRoom is a Spring Boot backend demo for looking up campus buildings, classrooms, and occupancy records. Look up a building by name to get its ID, use the building ID to list its classrooms, and check occupancy by classroom ID, date, and time slot. All endpoints use GET and can be called with `curl`.

## Project structure

Controllers receive requests. Services build the queries and handle missing data. MyBatis-Plus mappers query MySQL.

| File or directory | Purpose |
| --- | --- |
| [pom.xml](pom.xml) | Build configuration for Java 17, Spring Boot 3.1.3, MyBatis-Plus 3.5.3.2, and Lombok. |
| [DemoApplication.java](src/main/java/com/example/demo/DemoApplication.java) | Starts Spring Boot and configures mapper scanning. |
| [controller](src/main/java/com/example/demo/controller) | Defines the building, classroom, and occupancy routes. |
| [service](src/main/java/com/example/demo/service) · [mapper](src/main/java/com/example/demo/mapper) | Implements query logic and database access. |
| [pojo](src/main/java/com/example/demo/pojo) | Defines entities for the `building`, `classroom`, and `occupy` tables. |
| [exception](src/main/java/com/example/demo/exception) | Defines the result object, application codes, and shared exception handling. |
| [application.properties](src/main/resources/application.properties) | Spring Boot configuration file. It is currently empty. The steps below configure the data source with environment variables. |

## Run locally

You need JDK 17 and MySQL 8. Use an existing local MySQL instance or start a temporary one in Docker. The repository includes the Maven Wrapper, which downloads Maven 3.9.4 and the project dependencies on first use. If Maven is already installed, you can use `mvn`.

### 1. Clone and configure a local copy

```sh
git clone https://github.com/baimo0001/StudyRoom.git
cd StudyRoom
java -version
```

Confirm that `java -version` reports 17, and set `JAVA_HOME` to your JDK 17 installation so the Maven Wrapper uses that version.

In the checked-in source, the occupancy lookup casts `List<Occupy>` to `Collection<? extends Serializable>`. That cast fails to compile on JDK 17. Make the following three changes in your local copy to configure the app and fix the compilation error.

1. In the `<dependencies>` section of [pom.xml](pom.xml), replace the existing `com.baomidou:mybatis-plus` dependency with the Spring Boot 3 starter and add the MySQL driver.

   ```xml
   <dependency>
       <groupId>com.baomidou</groupId>
       <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
       <version>3.5.5</version>
   </dependency>
   <dependency>
       <groupId>com.mysql</groupId>
       <artifactId>mysql-connector-j</artifactId>
       <scope>runtime</scope>
   </dependency>
   ```

2. In [DemoApplication.java](src/main/java/com/example/demo/DemoApplication.java), point `@MapperScan` at the project's mapper package.

   ```java
   @MapperScan("com.example.demo.mapper")
   ```

3. In `getAllOccupiedClassroomByTime` in [ClassroomServiceImpl.java](src/main/java/com/example/demo/service/impl/ClassroomServiceImpl.java), keep the occupancy query and the `occupies.isEmpty()` check. Replace the assignment calling `listByIds` and the following `return` with the line below. Remove the `java.io.Serializable` and `java.util.Collection` imports. The occupancy query already filters by `classroomId`, so the follow-up query can use that classroom ID directly.

   ```java
   return listByIds(List.of(classroomId));
   ```

### 2. Create the demo database

Choose either setup option, then run the shared table and seed script. The passwords shown are for the local demo.

#### Use an existing MySQL instance

Connect to your local instance with an account that can create databases and users and grant privileges. Run the following SQL in the MySQL client. Choose an unused database and user name. If you use other names, update the login command and data source settings to match.

```sql
CREATE DATABASE studyroom_demo CHARACTER SET utf8mb4;
CREATE USER 'studyroom'@'127.0.0.1' IDENTIFIED BY 'studyroom-local-pass';
GRANT CREATE, INSERT, SELECT ON studyroom_demo.* TO 'studyroom'@'127.0.0.1';
```

Exit that MySQL session, then connect to the new database as the demo user. If your instance uses a different port, update `-P` and the JDBC URL below.

```sh
mysql --protocol=TCP -h 127.0.0.1 -P 3306 -u studyroom -p studyroom_demo
```

#### Use Docker

These commands map the container's MySQL port to `127.0.0.1:3307`. The container creates the database and user on its first startup. Once MySQL finishes initializing, run the second command and enter the demo user password `studyroom-local-pass`.

```sh
docker run --name studyroom-mysql -d -p 127.0.0.1:3307:3306 -e MYSQL_ROOT_PASSWORD=studyroom-local-root -e MYSQL_DATABASE=studyroom_demo -e MYSQL_USER=studyroom -e MYSQL_PASSWORD=studyroom-local-pass mysql:8.0
docker exec -it studyroom-mysql mysql --protocol=TCP -h 127.0.0.1 -u studyroom -p studyroom_demo
```

#### Create tables and load sample data

The repository has no schema script. The following SQL follows the entity fields and query conditions in the code. Run it in your new demo database. In all three tables, `deleted = 0` marks an active record. MyBatis-Plus filters out records marked as deleted.

```sql
CREATE TABLE building (
    id BIGINT PRIMARY KEY,
    deleted BOOLEAN NOT NULL DEFAULT FALSE,
    building_name VARCHAR(100) NOT NULL,
    campus VARCHAR(100)
);

CREATE TABLE classroom (
    id BIGINT PRIMARY KEY,
    deleted BOOLEAN NOT NULL DEFAULT FALSE,
    classroom_name VARCHAR(100) NOT NULL,
    building_id BIGINT NOT NULL,
    occupy_id BIGINT
);

CREATE TABLE occupy (
    id BIGINT PRIMARY KEY,
    deleted BOOLEAN NOT NULL DEFAULT FALSE,
    classroom_id BIGINT NOT NULL,
    classroom_name VARCHAR(100),
    `date` VARCHAR(20) NOT NULL,
    occupy_time VARCHAR(20) NOT NULL
);

INSERT INTO building (id, building_name, campus)
VALUES (1, 'Main-Hall', 'North');

INSERT INTO classroom (id, classroom_name, building_id, occupy_id)
VALUES (101, 'A101', 1, 1001), (102, 'A102', 1, NULL);

INSERT INTO occupy (id, classroom_id, classroom_name, `date`, occupy_time)
VALUES (1001, 101, 'A101', '2026-12-01', '08:00');
```

### 3. Start the backend

The service listens at `http://localhost:8080` by default. Run the commands for your shell from the repository root. The examples use Docker's mapped port `3307`. If you use an existing MySQL instance, adjust the variables to match your connection, for example by changing the port to `3306`.

**Windows PowerShell**

```powershell
$env:SPRING_DATASOURCE_URL = 'jdbc:mysql://127.0.0.1:3307/studyroom_demo'
$env:SPRING_DATASOURCE_USERNAME = 'studyroom'
$env:SPRING_DATASOURCE_PASSWORD = 'studyroom-local-pass'
.\mvnw.cmd spring-boot:run
```

**macOS / Linux**

```sh
export SPRING_DATASOURCE_URL='jdbc:mysql://127.0.0.1:3307/studyroom_demo'
export SPRING_DATASOURCE_USERNAME='studyroom'
export SPRING_DATASOURCE_PASSWORD='studyroom-local-pass'
sh ./mvnw spring-boot:run
```

To package the app, run `.\mvnw.cmd package` or `sh ./mvnw package`. Then run `java -jar target/demo-0.0.1-SNAPSHOT.jar` from a shell with the environment variables above. The [existing test](src/test/java/com/example/demo/DemoApplicationTests.java) checks that the Spring application context loads.

## API

Pass all parameters in the URL path. Requests require no body. ID parameters are integers. URL-encode building names containing spaces or non-ASCII characters. The date and time slot use string equality and must match the values stored in the database.

| Method | Path | Query and result |
| --- | --- | --- |
| GET | `/building/{buildingName}` | Looks up a building by name. On success, returns a list of `Building` records with fields such as `id`, `buildingName`, and `campus`. The service starts with a single-row query, so multiple active records with the same name cause an error. |
| GET | `/classroom/{buildingId}` | Lists classrooms by building ID. On success, returns a list of `Classroom` records containing `id`, `classroomName`, `buildingId`, and `occupyId`. |
| GET | `/classroom/{classroomId}/{date}/{time}` | Looks up occupancy by classroom ID, date, and time slot. If it finds a matching occupancy record, it returns a list of `Classroom` records for that ID. If it finds no occupancy record, it returns application code `10000`. |

On success, the controllers return text in the form `Result(code=200, msg=Successful, data=...)`. The exception handler returns JSON containing `code`, `msg`, and `data`. Missing records produce application code `10000`, and unclassified errors produce `400`. Read the application code from the response body. The exception handler uses the default HTTP status for these responses.

### Example requests

Open another terminal and run the following commands. In Windows PowerShell, use `curl.exe`.

```sh
curl -i 'http://localhost:8080/building/Main-Hall'
curl -i 'http://localhost:8080/classroom/1'
curl -i 'http://localhost:8080/classroom/101/2026-12-01/09:00'
curl -i 'http://localhost:8080/classroom/101/2026-12-01/08:00'
```

The first response includes the building with `id=1`, and the second returns the records for `A101` and `A102`. The first response body looks like this.

```text
Result(code=200, msg=Successful, data=[Building(id=1, deleted=false, buildingName=Main-Hall, campus=North)])
```

The sample data contains a single occupancy record at `08:00`. The `09:00` request returns the missing-record code and a description.

```json
{
  "code": 10000,
  "msg": "Data not found",
  "data": "No occupied classrooms in classroom 101 found."
}
```

After you apply the local changes, the `08:00` request matches the occupancy record and returns classroom `A101`.

```text
Result(code=200, msg=Successful, data=[Classroom(id=101, deleted=false, classroomName=A101, buildingId=1, occupyId=1001)])
```

When you finish, press `Ctrl+C` to stop the backend. If you used Docker, run `docker stop studyroom-mysql` to stop the demo container.
