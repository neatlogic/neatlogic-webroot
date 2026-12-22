# NeatLogic Webroot

根目录的 `pom.xml` 负责聚合构建，`war/pom.xml` 继承 `neatlogic-parent` 并生成 `target/neatlogic.war`。Web 资源和模块资源仍在根目录的 `src/main/webapp` 和 `src/main/resources` 中。

## 导入和构建

将根 POM 的 `modules` 和所选 Profile 中列出的源码仓库检出到与 `neatlogic-webroot` 同级的目录。IDEA 直接导入本仓库根目录的 `pom.xml`，同一项目只关联一个聚合入口。首次迁移时检查 Tomcat 运行配置是否仍选中 `neatlogic-webroot:war exploded`。

在本仓库根目录执行以下命令。开发版本选 `develop`，封板版本选 `release`，商业版额外启用 `commercial`。

```bash
# 社区开发版
mvn clean install -Pdevelop

# 商业开发版
mvn clean install -Pdevelop,commercial

# 社区封板版
mvn clean install -Prelease
```

流水线以 `neatlogic-webroot` 为起始目录，移除旧的 `-f pom-build.xml` 参数。自动拼接 `mvn` 的构建工具只需填写参数，例如 `-T 16 clean install -Pdevelop,commercial`。

客户分支在根 POM 中维护参与构建的源码清单，在 `war/pom.xml` 中维护 WAR 依赖。若依赖已在 Maven 仓库中就绪，可保留同级的 `neatlogic-parent`，执行 `mvn -f war/pom.xml clean package -Pdevelop` 单独打包。

## 应用配置

如果不使用nacos管理配置，需要在config文件夹中配置config.properties管理配置。
```
#数据库驱动
db.driverClassName = com.mysql.cj.jdbc.Driver
#数据库连接串
db.url = jdbc:mysql://neatlogic-db:3306/neatlogic?characterEncoding=UTF-8&jdbcCompliantTruncation=false&allowMultiQueries=true&useSSL=false&&serverTimeZone=Asia/Shanghai
#数据库登录用户名
db.username = root
#数据库登录密码
db.password = neatlogic@901
#数据库host
db.host = neatlogic-db

#neatlogic前端访问地址
home.url = http://neatlogic-app:8090/
#是否维护模式,用于用户初始化
is.maintenance.mode = true
#activemq url
jms.url = tcp://localhost:8161

#移动端是否在线
mobile.is.online = true

#心跳频率
heartbeat.rate = 3
#心跳失败上线次数
heartbeat.threshold = 5

#登录失败默认跳转url
direct.url =
//sso免登录，url中获取的ticket的参数名
sso.ticket.key = 

# 使用minio作为存储介质，否则默认使用本地文件存储
file.handler = MINIO
minio.url = http://localhost:8989
minio.bucket = neatlogic
minio.accesskey = minioadmin
minio.secretkey = minioadmin
```

