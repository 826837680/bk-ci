# BK-CI (蓝鲸持续集成平台) Development Guide

## Cursor Cloud specific instructions

### Architecture
BK-CI is a monorepo with:
- **Frontend**: 6 Vue 2.x SPA modules under `src/frontend/` (devops-nav is the main entry point)
- **Backend**: 10 Kotlin/Java Spring Boot 1.5 microservices under `src/backend/` (Gradle monorepo)
- **Gateway**: OpenResty Nginx + Lua scripts under `src/gateway/` (no compilation needed)
- **Agent**: Go build agent under `src/agent/` (optional for local dev)

### System Dependencies
- **Node.js 12.x** via nvm (required for node-sass 4.x compatibility). Run `source ~/.nvm/nvm.sh && nvm use 12` before any frontend commands.
- **JDK 8** at `/usr/lib/jvm/java-8-openjdk-amd64`. Must be the default (`JAVA_HOME` and `update-alternatives`).
- **Gradle 4.8** at `/opt/gradle/gradle-4.8/bin/gradle`.
- **MySQL 8.0** for JOOQ code generation. Start with `sudo mkdir -p /var/run/mysqld && sudo chown mysql:mysql /var/run/mysqld && sudo mysqld --user=mysql --daemonize`.

### Key Caveats

1. **`repo.spring.io/libs-milestone` requires authentication** (401). The Gradle init script at `~/.gradle/init.d/repos.gradle` removes this broken repo and adds Maven Central + Gradle Plugin Portal instead. It also substitutes `spring-cloud-dependencies:Finchley.M8` with `Finchley.RELEASE`.

2. **`kolor:0.0.2` artifact missing from public repos** (JCenter/Bintray shutdown). The artifact is manually installed into `~/.m2/repository/com/andreapivetta/kolor/kolor/0.0.2/`. Required by ktlint 0.29.0.

3. **JOOQ code generation requires MySQL running** with initialized databases. The SQL init scripts are at `support-files/sql/`. DB user: `devops` / password: `devops`. Pass credentials via system properties: `-DmysqlURL=localhost -DmysqlUser=devops -DmysqlPasswd=devops`.

4. **Frontend DLL must be built before `npm run dev`**. Run `npm run dll` in the frontend module directory first.

### Common Commands

**Backend build** (from `src/backend/`):
```bash
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export PATH=/opt/gradle/gradle-4.8/bin:$JAVA_HOME/bin:$PATH
gradle clean build -x test -DmysqlURL=localhost -DmysqlUser=devops -DmysqlPasswd=devops -DmavenRepoUrl=https://repo1.maven.org/maven2/
```

**Backend tests** (from `src/backend/`):
```bash
gradle test -DmysqlURL=localhost -DmysqlUser=devops -DmysqlPasswd=devops -DmavenRepoUrl=https://repo1.maven.org/maven2/
```

**Backend lint** (from `src/backend/`):
```bash
gradle ktlint -DmysqlURL=localhost -DmysqlUser=devops -DmysqlPasswd=devops -DmavenRepoUrl=https://repo1.maven.org/maven2/
```

**Frontend dev server** (from `src/frontend/devops-nav/`):
```bash
source ~/.nvm/nvm.sh && nvm use 12
npm install
npm run dll
npm run dev
```
Dev server runs at `http://localhost:8080/console/frontend%23console%23index.html`.

**Frontend production build** (from each frontend module):
```bash
npm install && npm rebuild node-sass
npm run public:external
```

### Notes
- The `DB_PREFIX` in `gradle.properties` is `devops_ee_` which matches the database naming convention.
- The frontend shows "服务器内部异常" when no backend microservices are running — this is expected.
- Full end-to-end operation requires MySQL, Redis, RabbitMQ, Consul, ElasticSearch, and all backend microservices. For frontend-only development, just the webpack-dev-server is sufficient.
