# NeatLogic Webroot

使用 JDK 17 和 Tomcat 9。根 [pom.xml](pom.xml) 聚合源码模块，[war/pom.xml](war/pom.xml) 使用 `src/main/webapp` 生成 `target/neatlogic.war`。将根 POM 和所选 Profile 列出的源码仓库检出到与 `neatlogic-webroot` 同级的目录。

## 配置 config 目录

使用本仓库根目录下的 [config](config/)。在现有文件上修改与环境相关的值。该目录下的文件需要能从类路径根目录直接读取，例如 `serverid.conf`，路径中不带 `config/` 前缀。

| 文件 | 配置方法 |
| --- | --- |
| [config.properties](config/config.properties) | 配置数据库、数据目录、认证和自动化参数。使用 Nacos 时见下文。 |
| [serverid.conf](config/serverid.conf) | 只写一行正整数，例如 `101`。同一集群的实例 ID 必须唯一，重启时保持不变。若设置了 JVM 参数 `-DserverId`，优先使用该值。 |
| [logback.xml](config/logback.xml) | 默认引用框架的日志配置。通过 JVM 参数 `-Dlog4j.home` 指定可写的日志目录，通过 `-Dlog4j.priority` 设置日志级别。 |
| `servergroup.conf`（可选） | 需要按组调度时填写组名。JVM 参数 `-DserverGroup` 优先。 |

### 本地配置与 Nacos

本地开发时，按以下步骤修改 `config.properties`。

- 将 `db.url` 中的主机、端口和库名改为实际的 MySQL 连接信息，同步修改 `db.host`、`db.port`、`db.username` 和 `db.password`。保留模板中的 JDBC 参数。
- 将 `data.home` 指向应用可读写的数据目录。按环境填写 `jwt.secret` 和 `autoexec.token`，任一为空都会导致启动退出。不要提交本地凭据。
- 按需调整 `db.transaction.timeout`（事务超时）、`heartbeat.rate`（心跳间隔）和 `heartbeat.threshold`（心跳失败阈值）。

使用 Nacos 时，在 **VM options** 中同时设置 `-Dnacos.home=<地址:端口>` 和 `-Dnacos.namespace=<命名空间 ID>`。将完整的业务配置以 Properties 格式放在 Group `neatlogic.framework`、Data ID `config` 下。返回非空配置时不会逐项合并本地文件。未同时设置这两个参数或返回内容为空时，框架读取本地 `config.properties`。

即使使用 Nacos，也要单独配置实例 ID。启动时框架可能将数据库密码加密后写回实际读取的配置源，调试前请确认使用的是开发环境。

## 在 IntelliJ IDEA 中启动

### 将 config 设为打包子模块的资源目录

1. 在 IDEA 中导入本仓库的 [pom.xml](pom.xml)，在 Maven 面板勾选 `develop`，商业版再勾选 `commercial`，执行 **Reload All Maven Projects**。若已通过 `neatlogic-build-root` 同时导入两个应用，沿用该入口即可。
2. 如果之前把 `config` 标在聚合模块 `neatlogic-webroot` 下，先右键该目录，选择 **Mark Directory as → Unmark as Resources Root**。若已经显示 `config [neatlogic-webroot-war]` 且标为资源目录，可直接配置启动项。
3. 打开 **File → Project Structure → Modules**，选中 **neatlogic-webroot-war**，切到 **Sources**。点击右侧 **Source Folders** 上方的 **＋ Add Content Root**。
4. 选择 `neatlogic-webroot/config` 目录。选中新添加的目录，点击上方 **Mark as → Resources**，再点击 **Apply → OK**。项目树中应显示 `config [neatlogic-webroot-war]`。

聚合模块只负责组织 Maven 构建。把 `config` 标在聚合模块下，启动时使用的 `neatlogic-webroot-war` 就拿不到这些文件。

### 配置 Tomcat

1. 打开 **Run → Edit Configurations**，选择或新建 **Tomcat Server → Local**，在 **Server** 中选择本机的 Tomcat 9 和 JDK 17。
2. 在 **Deployment** 中点击 **＋ → Artifact**，选择 **neatlogic-webroot-war:war exploded**。将 **Application context** 设为前端使用的路径，例如 `/neatlogic`。
3. 在 **Before launch** 中保留 **Build** 和 **Build Artifacts**，确认构建的是同一个 `neatlogic-webroot-war:war exploded`。如果列表里还有旧的 `neatlogic-webroot:war exploded`，移除旧项。
4. 在 **Server → VM options** 中设置日志目录和编码，按需追加 Nacos 参数。将示例路径替换为本机可写目录。

```text
-Dfile.encoding=UTF-8
-Dlog4j.home=/path/to/neatlogic/logs
-Dlog4j.priority=INFO
```

启动 Tomcat 后，检查 `target/classes` 和 `target/neatlogic/WEB-INF/classes`。两个目录下都应直接包含 `config.properties`、`serverid.conf` 和 `logback.xml`。

- 若 `target/classes` 缺文件，检查 `config` 所属模块和 Resources 标记，重新构建 `neatlogic-webroot-war`。
- 若只有 `WEB-INF/classes` 缺文件，检查 **Deployment** 和 **Before launch** 中的制品，重新部署。

若希望直接读取外部目录，可跳过资源目录标记，在 **VM options** 中添加 `-Xbootclasspath/a:/实际路径/neatlogic-webroot/config`。这种方式无需检查复制结果。两种方式选一种即可。

## 构建 WAR

正式打包请使用 `clean` 清理 IDEA 复制到 `target` 的本地配置。POM 不复制 `config`，也没有针对残留文件的打包排除规则。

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

部署正式 WAR 时，将环境对应的 `config` 目录加入 Tomcat 的运行时类路径。例如在 Tomcat 启动参数中添加 `-Xbootclasspath/a:/实际路径/neatlogic-webroot/config`。
