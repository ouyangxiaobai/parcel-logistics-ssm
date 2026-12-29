# 物流快递管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/50502) · [GitHub](https://github.com/ouyangxiaobai/parcel-logistics-ssm) · [Gitee](https://gitee.com/asdfasdasdfe/parcel-logistics-ssm)

前台提供下单、物流查询、新闻和留言入口，后台集中管理运单和系统用户。阅读代码时可以从 HomeOrderController 的前台流程进入，再对照 AdminOrderController 查看后台处理。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 门户与运单查询

![门户与运单查询](docs/1.jpg)

### 寄件资料填写

![寄件资料填写](docs/2.jpg)

### 后台登录

![后台登录](docs/3.jpg)

### 后台管理列表

![后台管理列表](docs/4.jpg)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 11 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE db_logistics CHARACTER SET utf8mb4;
USE db_logistics;
SOURCE schema.sql;
~~~

## 部署应用

将 src 设为源码及资源目录，WebContent 为 Web 根目录。配置 [数据库连接](src/config/db.properties) 中的 datasource.connection.username、datasource.connection.password 和连接地址，检查 Spring 配置是否复制到 WEB-INF/classes/config。部署到 Tomcat 后从 index.jsp 进入。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

若 Tomcat 使用 8080 端口，部署上下文设为 `/Logistics`，访问 `http://localhost:8080/Logistics/`。
请勿将本机数据库口令提交到仓库。

## 功能检查

用虚构地址和测试收件人新建运单，记录单号并查询。后台更新状态后重新查询，确认同一单号的状态变化。避免填入真实地址与电话。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
aspectjweaver-1.8.9.jar
c3p0-0.9.1.jar
commons-beanutils-1.7.0.jar
commons-collections-3.2.jar
commons-fileupload-1.3.3.jar
commons-io-2.2.jar
commons-lang-2.3.jar
commons-logging-1.1.jar
ezmorph-1.0.4.jar
gson-1.6.jar
hamcrest-core-1.3.jar
jackson-annotations-2.8.0.jar
jackson-core-2.8.9.jar
jackson-databind-2.8.9.jar
javax.servlet-api-3.1.0.jar
json-lib-2.2.1-jdk15.jar
json-simple-1.1.1.jar
json.jar
jsp-api-2.2.jar
jsqlparser-1.0.jar
jstl-1.2.jar
junit-4.12.jar
log4j.jar
mybatis-3.4.4.jar
mybatis-generator-core-1.3.5.jar
mybatis-spring-1.3.1.jar
mysql-connector-java-8.0.11.jar
pagehelper-5.0.3.jar
spring-aop-4.3.9.RELEASE.jar
spring-aspects-4.3.9.RELEASE.jar
spring-beans-4.3.9.RELEASE.jar
spring-context-4.3.9.RELEASE.jar
spring-core-4.3.9.RELEASE.jar
spring-expression-4.3.9.RELEASE.jar
spring-jdbc-4.3.9.RELEASE.jar
spring-test-4.3.9.RELEASE.jar
spring-tx-4.3.9.RELEASE.jar
spring-web-4.3.9.RELEASE.jar
spring-webmvc-4.3.9.RELEASE.jar
ueditor-1.1.2.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
