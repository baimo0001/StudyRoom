# StudyRoom

**简体中文** · [English](README.en.md)

StudyRoom 是一个用于查询教学楼、教室和占用记录的 Spring Boot 后端示例。可以先按教学楼名称查到楼栋 ID，再用它查询该楼的教室，随后按教室 ID、日期和时段查看占用情况。接口均为 GET，可用 `curl` 调用。

## 项目结构

请求由 Controller 接收，Service 处理查询条件和查无数据的情况，MyBatis-Plus Mapper 负责查询 MySQL。

| 位置 | 用途 |
| --- | --- |
| [pom.xml](pom.xml) | 构建配置。项目使用 Java 17、Spring Boot 3.1.3、MyBatis-Plus 3.5.3.2 和 Lombok。 |
| [DemoApplication.java](src/main/java/com/example/demo/DemoApplication.java) | 启动 Spring Boot，配置 Mapper 扫描。 |
| [controller](src/main/java/com/example/demo/controller) | 定义教学楼、教室和占用查询路由。 |
| [service](src/main/java/com/example/demo/service) · [mapper](src/main/java/com/example/demo/mapper) | 实现查询逻辑及数据库访问。 |
| [pojo](src/main/java/com/example/demo/pojo) | 定义 `building`、`classroom` 和 `occupy` 三张表对应的实体。 |
| [exception](src/main/java/com/example/demo/exception) | 定义结果对象、业务码和统一异常处理。 |
| [application.properties](src/main/resources/application.properties) | Spring Boot 配置文件。当前文件为空，下面通过环境变量配置数据源。 |

## 本地运行

准备 JDK 17 和 MySQL 8。可以使用已有的本地 MySQL，也可以用 Docker 启动临时实例。仓库包含 Maven Wrapper，首次运行会下载 Maven 3.9.4 和项目依赖。本机装有 Maven 时也可直接使用 `mvn`。

### 1. 克隆并配置本地副本

```sh
git clone https://github.com/baimo0001/StudyRoom.git
cd StudyRoom
java -version
```

确认 `java -version` 显示 17，并将 `JAVA_HOME` 指向 JDK 17 的安装目录，让 Maven Wrapper 使用同一版本。

当前源码将 `List<Occupy>` 转成 `Collection<? extends Serializable>`，这处类型转换在 JDK 17 下无法通过编译。请在本地副本中完成以下三处修改，补齐启动配置并修正编译错误。

1. 在 [pom.xml](pom.xml) 的 `<dependencies>` 中，将原有的 `com.baomidou:mybatis-plus` 依赖替换为 Spring Boot 3 starter，再添加 MySQL 驱动。替换后的两项依赖如下。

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

2. 在 [DemoApplication.java](src/main/java/com/example/demo/DemoApplication.java) 中，将 `@MapperScan` 指向项目的 Mapper 包。

   ```java
   @MapperScan("com.example.demo.mapper")
   ```

3. 在 [ClassroomServiceImpl.java](src/main/java/com/example/demo/service/impl/ClassroomServiceImpl.java) 的 `getAllOccupiedClassroomByTime` 方法中，保留查询占用记录和 `occupies.isEmpty()` 检查。将检查后调用 `listByIds` 的赋值语句和下一行 `return` 替换为下面这一行，并移除 `java.io.Serializable` 和 `java.util.Collection` 两个导入。占用查询已按传入的 `classroomId` 筛选记录，后续查询可直接使用该教室 ID。

   ```java
   return listByIds(List.of(classroomId));
   ```

### 2. 创建演示数据库

任选一种方式准备数据库，再执行下方的建表和插入脚本。文中的密码仅供本地演示使用。

#### 使用已有的 MySQL

用有建库、创建账号和授权权限的账号登录本地实例，在 MySQL 客户端执行以下 SQL。请使用尚未占用的数据库名和用户名。如果改了名称，也要更新后续的登录命令和数据源配置。

```sql
CREATE DATABASE studyroom_demo CHARACTER SET utf8mb4;
CREATE USER 'studyroom'@'127.0.0.1' IDENTIFIED BY 'studyroom-local-pass';
GRANT CREATE, INSERT, SELECT ON studyroom_demo.* TO 'studyroom'@'127.0.0.1';
```

退出当前 MySQL 会话，再用演示账号连接新数据库。如果实例使用其他端口，请调整 `-P` 和后续的 JDBC URL。

```sh
mysql --protocol=TCP -h 127.0.0.1 -P 3306 -u studyroom -p studyroom_demo
```

#### 使用 Docker

以下命令将容器内的 MySQL 端口映射到本机 `127.0.0.1:3307`。容器首次启动时会创建数据库和账号。等 MySQL 完成初始化后运行第二条命令，输入演示用户密码 `studyroom-local-pass`。

```sh
docker run --name studyroom-mysql -d -p 127.0.0.1:3307:3306 -e MYSQL_ROOT_PASSWORD=studyroom-local-root -e MYSQL_DATABASE=studyroom_demo -e MYSQL_USER=studyroom -e MYSQL_PASSWORD=studyroom-local-pass mysql:8.0
docker exec -it studyroom-mysql mysql --protocol=TCP -h 127.0.0.1 -u studyroom -p studyroom_demo
```

#### 建表并导入样例数据

仓库未提供建表脚本。下列 SQL 按实体字段和查询条件整理，请在新建的演示数据库中执行。三张表的 `deleted = 0` 表示记录有效，MyBatis-Plus 查询会过滤逻辑删除的数据。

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

### 3. 启动后端

服务默认监听 `http://localhost:8080`。请在仓库根目录执行与终端对应的命令。示例使用 Docker 映射端口 `3307`。若使用已有 MySQL，请按实际连接信息调整变量，例如将端口改为 `3306`。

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

打包时执行 `.\mvnw.cmd package` 或 `sh ./mvnw package`。随后在带有上述环境变量的终端运行 `java -jar target/demo-0.0.1-SNAPSHOT.jar`。[现有测试](src/test/java/com/example/demo/DemoApplicationTests.java) 只检查 Spring 应用上下文能否加载。

## 接口

所有参数均放在 URL 路径中，请求无需请求体。ID 参数为整数。教学楼名称包含空格或中文等非 ASCII 字符时，传入 URL 编码后的值。日期和时段按字符串等值查询，应与数据库内容一致。

| 方法 | 路径 | 查询条件与返回数据 |
| --- | --- | --- |
| GET | `/building/{buildingName}` | 按名称查询教学楼。成功返回 `Building` 列表，可从记录中读取 `id`、`buildingName` 和 `campus`。实现先执行单条查询，因此存在多条同名的有效记录时会报错。 |
| GET | `/classroom/{buildingId}` | 按教学楼 ID 查询教室。成功返回 `Classroom` 列表，含 `id`、`classroomName`、`buildingId` 和 `occupyId`。 |
| GET | `/classroom/{classroomId}/{date}/{time}` | 按教室 ID、日期和时段查询占用记录。匹配到记录时按教室 ID 返回 `Classroom` 列表，查无占用记录时返回业务码 `10000`。 |

成功时，控制器返回 `Result(code=200, msg=Successful, data=...)` 形式的文本。异常处理器返回包含 `code`、`msg` 和 `data` 的 JSON。查无记录的业务码为 `10000`，未分类错误为 `400`。客户端需读取响应体中的业务码，异常处理器未为这些业务码设置对应的 HTTP 状态。

### 调用示例

另开终端执行以下命令。Windows PowerShell 中可使用 `curl.exe`。

```sh
curl -i 'http://localhost:8080/building/Main-Hall'
curl -i 'http://localhost:8080/classroom/1'
curl -i 'http://localhost:8080/classroom/101/2026-12-01/09:00'
curl -i 'http://localhost:8080/classroom/101/2026-12-01/08:00'
```

第一条的响应体包含 `id=1` 的楼栋记录，第二条会返回 `A101` 和 `A102` 的教室记录。以下是第一条的响应体。

```text
Result(code=200, msg=Successful, data=[Building(id=1, deleted=false, buildingName=Main-Hall, campus=North)])
```

示例数据只有 `08:00` 的占用记录。查询 `09:00` 时，响应体会给出没有找到记录的业务码和原因。

```json
{
  "code": 10000,
  "msg": "Data not found",
  "data": "No occupied classrooms in classroom 101 found."
}
```

完成本地修改后，查询 `08:00` 会命中占用记录，返回教室 `A101`。

```text
Result(code=200, msg=Successful, data=[Classroom(id=101, deleted=false, classroomName=A101, buildingId=1, occupyId=1001)])
```

演示结束后，可用 `Ctrl+C` 停止后端。如果使用了 Docker，可运行 `docker stop studyroom-mysql` 停止示例容器。
