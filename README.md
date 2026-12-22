# NeatLogic Webroot

## 构建

使用 JDK 17。将 [pom.xml](pom.xml) 和所选 Profile 列出的仓库检出到与 `neatlogic-webroot` 同级的目录，在本仓库根目录执行构建命令。

```bash
mvn clean install -Pdevelop             # 社区开发版
mvn clean install -Pdevelop,commercial  # 商业开发版
```

封板时将 `develop` 换成 `release`。保留 `clean`，避免打包时带入本地配置。产物为 `target/neatlogic.war`。

## IntelliJ IDEA 配置

1. 导入根目录的 `pom.xml`，在 Maven 面板勾选 `develop`（商业版再勾选 `commercial`），执行 **Reload All Maven Projects**。
2. 在 [config/config.properties](config/config.properties) 中配置数据库、`data.home`、`jwt.secret` 和 `autoexec.token`。在 [config/serverid.conf](config/serverid.conf) 中填写集群内唯一的正整数。
3. 在 **Run → Edit Configurations** 中新建 **Tomcat Server → Local**，选择 Tomcat 9 和 JDK 17。在 **Deployment** 中添加 `neatlogic-webroot-war:war exploded`，设置 **Application context**（如 `/neatlogic`）。
4. 在 **Before launch** 中保留 **Build** 和对应的 **Build Artifacts**。在 **VM options** 中添加以下参数，将日志路径改为本机可写目录。

```text
-Dfile.encoding=UTF-8
-Dlog4j.home=/path/to/neatlogic/logs
-Dlog4j.priority=INFO
```

### 加载 `config` 目录（二选一）

- **VM options（推荐）** 在 Tomcat 的 **Server → VM options** 中追加 `-Xbootclasspath/a:/path/to/neatlogic-webroot/config`，将示例路径替换为本机 `config` 目录的绝对路径。此方式直接读取外部文件。
- **Resources Root** 打开 **Project Structure → Modules → neatlogic-webroot-war → Sources**，点击右侧 **＋ Add Content Root**，选择 `neatlogic-webroot/config`，再选中该目录，点击 **Resources → Apply**。若找不到 `serverid.conf`，检查 `target/neatlogic/WEB-INF/classes/serverid.conf` 是否存在。
