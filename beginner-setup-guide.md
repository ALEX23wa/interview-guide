# 从零开始手把手搭建 InterviewGuide（Java 小白自包含实战教程）

> **这份教程是为谁写的？**  
> 写给**会写 Java 基础语法**（类、对象、方法、`interface`、`List`/`Map`、`try/catch`、泛型），但**从没学过 Spring Boot、数据库框架、Redis、前端，甚至不想一边看教程一边上网搜名词**的研究生同学。  
> **使用软件**：Windows + **IntelliJ IDEA 2026.3.2**  
> **学习方式**：不让你干看理论！我会**一行一行带你新建包、新建类、写代码、跑起来、看结果**，每遇到一个新词，就在当场用大白话和「你已经会的 Java 代码」给你翻译清楚。

---

## 开始前先做 1 件事：保护原项目代码

这个仓库本身是一个已经做完的成品。为了让你放心写练习代码、写错了也不怕弄坏原项目，请在 IDEA 底部的 **Terminal（终端）** 里先运行下面这行命令，创建一个你自己的学习分支：

```powershell
git switch -c learn/step-by-step
```

> **这行命令是什么意思？**  
> 就像打游戏前先「新建存档」。你之后所有的练习代码都存在 `learn/step-by-step` 这个分支里，原来的主分支代码一点不会受影响。

---

## 第 0 关：5 分钟零基础词典（不用上网查，先看懂这几个词）

第一次做后端项目，最让人晕的是“陌生名词叠在一起”。下面这张表你**不需要背**，先扫一眼混个脸熟，后面写代码时我会反复提醒你：

| 名词 | 用你熟悉的东西来理解 | 在本项目里干什么 |
| :--- | :--- | :--- |
| **进程 / 端口** | **进程** = 正在运行的一个程序；**端口** = 这个程序的“门牌号” | 后端 Java 程序住在 `8080` 号门，PostgreSQL 数据库住在 `5432` 号门，Redis 住在 `6379` 号门 |
| **HTTP 请求** | 你在浏览器输网址回车，就是给服务器发了一张“点单小票” | 分 4 种常见动作：`GET`（查）、`POST`（增/提交）、`PUT`（改）、`DELETE`（删） |
| **JSON** | 一种用大括号 `{}` 写出来的纯文本数据格式 | 浏览器不认识 Java 对象，所以前后端都用 JSON 文字互相传数据 |
| **Spring 容器 / Bean** | 一个超级大管家仓库；**Bean** = 仓库里归管家管理的 Java 对象 | 你不用自己写 `new XxxService()`，Spring 启动时自动帮你 `new` 好 |
| **依赖注入 (DI)** | 你只需要说“我要一个工具”，管家自动把工具塞到你手里 | 通过 `private final` 字段 + 构造器，Spring 自动把对象传进来 |
| **注解 (`@Xxx`)** | 贴在类或方法上的“功能标签纸” | 比如 `@RestController` 就是贴上“我是网页接口入口”的标签 |
| **Gradle** | 项目的“自动采购员 + 编译打包工” | 自动下载 Spring Boot 等第三方 jar 包，并帮你编译运行 |
| **Flyway** | 数据库的“自动装修队” | 项目启动时自动按 `db/migration/*.sql` 建表，不用你手动建表 |
| **JPA / Hibernate** | 数据库的“翻译官” | 把 Java 对象和数据库表格的行互相转换，简单查询不用手写 SQL |
| **Redis Stream** | 银行的“排队叫号机” | 上传简历后先领号返回，后台慢慢叫号让 AI 分析，页面不会卡死 |
| **RustFS (S3)** | 专门存文件的“私有网盘” | 存放上传的 PDF/Word 简历和知识库原件 |
| **Embedding / 向量** | 把一句话翻译成一串数字（如 `[0.12, -0.45, ...]`） | 语义越像的句子，数字越接近，用来做知识库搜索 |
| **RAG** | “开卷考试” | 用户提问 → 先去知识库翻资料 → 把资料+问题一起交给 AI 回答 |
| **SSE / WebSocket** | 两种特殊的网络连接 | **SSE** = 服务器单向不断吐字（聊天打字机）；**WebSocket** = 双向实时通话（语音面试） |

---

## 第 1 关：把 IDEA 2026.3.2 和地基搭起来

### 1.1 检查电脑上的 5 个工具

打开 IDEA 底部 **Terminal**，一行一行复制执行（如果提示“不是内部或外部命令”，说明还没装对应软件或装完没重启 IDEA）：

```powershell
java --version     # 需要 25（可在 IDEA 里一键下载，见 1.2）
git --version      # 有版本号即可
docker --version   # 需要安装 Docker Desktop 并保持打开状态
node --version     # 需要 18 或更高（推荐 20/22 LTS）
pnpm --version     # 需要 10.x（装完 Node 后执行 corepack enable 即可获得）
```

> **说明**：**Gradle 不需要自己安装！** 项目根目录自带 `gradlew.bat`，运行它就会自动按 `gradle/wrapper/gradle-wrapper.properties` 下载并使用 Gradle 9.6.1。

### 1.2 配置 IDEA 2026.3.2（4 个必改设置，少一个都可能报错）

用 IDEA 打开最外层根目录 `d:\Java Project\interview-guide`（能同时看到 `app/`、`frontend/`、`settings.gradle`），点击 **Trust Project**，等右下角进度条同步完，然后依次检查：

1. **设置 JDK 为 25**  
   菜单 `File` → `Project Structure...`（`Ctrl + Alt + Shift + S`）→ `Project`：
   - `SDK` 选 **25**（没有就点 `Download JDK...` → Vendor 选 `Eclipse Temurin` → Version 选 `25` → Download）
   - `Language level` 选 **25** → 点 `OK`。

2. **设置 Gradle JVM 为 25**  
   菜单 `File` → `Settings...`（`Ctrl + Alt + Shift + S`）→ `Build, Execution, Deployment` → `Build Tools` → `Gradle`：
   - `Gradle JVM` 选 **Project SDK (25)**。

3. **开启注解处理器（极重要！否则后面代码满屏飘红）**  
   `Settings...` → `Build, Execution, Deployment` → `Compiler` → `Annotation Processors`：
   - 勾选 **Enable annotation processing**。
   - **为什么？** 本项目用 **Lombok** 自动生成 `get/set/构造方法`，用 **MapStruct** 自动生成对象转换代码。它们都在“编译时”工作，不勾选 IDEA 就会报找不到方法。

4. **统一文件编码为 UTF-8（防中文乱码）**  
   `Settings...` → `Editor` → `File Encodings`：
   - `Global Encoding`、`Project Encoding`、`Default encoding for properties files` 全部选 **UTF-8**。

### 1.3 配置 `.env` 环境变量文件

**什么是 `.env`？** 它是一张“私密便利贴”，专门放数据库密码、AI 密钥，防止你把密码写死在 Java 代码里不小心上传到 GitHub。

如果根目录还没有 `.env` 文件，在 Terminal 执行：
```powershell
Copy-Item .env.example .env
```

打开根目录的 `.env` 文件，检查这 **3 个必填项**：

```dotenv
# 1. Provider 密钥加密密钥（必填！留空后端直接启动失败，填好后不要随便改）
APP_AI_CONFIG_ENCRYPTION_KEY=在这里填下面命令生成的64位随机字符串

# 2. RustFS 对象存储内部通信密钥（必填！留空 Docker 启动直接报错）
RUSTFS_RPC_SECRET=在这里再运行一次下面命令生成的64位随机字符串

# 3. 阿里云百炼 API Key（第 1~5 关用不到，可暂时留空；第 6 关调 AI 前再去百炼控制台申请填入）
AI_BAILIAN_API_KEY=
```

在 PowerShell 里运行下面这行（不需要装任何工具），每运行一次都会给你一串随机 64 位字符串，运行两次分别粘给上面 1 和 2：
```powershell
-join ((1..64) | ForEach-Object { '{0:x}' -f (Get-Random -Maximum 16) })
```

> **重要避坑**：检查 `.env` 里的 `POSTGRES_PASSWORD`。只要 `.env` 存在，Docker 数据库和后端 `bootRun` **都会同时读取它**，两边密码就一定一致。

### 1.4 用 Docker 启动 3 个“后勤服务”

确保 Docker Desktop 软件已打开（左下角绿色 **Engine running**），然后在 IDEA 的 Terminal 执行：

```powershell
docker compose -f docker-compose.dev.yml up -d
```

等它下载并启动完成，检查状态：

```powershell
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

**看到什么算成功？**  
3 个容器状态都包含 `healthy`，且端口栏有 `0.0.0.0:5432->5432/tcp`、`0.0.0.0:6379->6379/tcp`、`0.0.0.0:9000->9000/tcp, 0.0.0.0:9001->9001/tcp`。

| 容器名 | 地址 | 默认账号 / 密码 |
| :--- | :--- | :--- |
| `interview-postgres` | `localhost:5432` | `postgres` / 以 `.env` 中 `POSTGRES_PASSWORD` 为准 |
| `interview-redis` | `localhost:6379` | 无账号密码 |
| `interview-rustfs` | `localhost:9000` (API) / `http://localhost:9001` (管理网页) | `rustfsadmin` / `rustfsadmin` |

### 1.5 启动 Spring Boot 后端并验收

> **IDEA 新手必看**：**不要**一上来就点 `App.java` 旁边的绿色三角！因为本项目在 [`app/build.gradle`](file:///d:/Java%20Project/interview-guide/app/build.gradle#L179-L209) 里写了自动读取根目录 `.env` 的代码，只有通过 **Gradle 的 `bootRun`** 启动才会自动加载 `.env`。

**推荐启动方式（二选一）：**
- **IDEA 图形化方式**：点开 IDEA 右侧边栏 **Gradle**（大象图标）→ `interview-guide` → `app` → `Tasks` → `application` → 双击 **`bootRun`**（以后想打断点调试，就右键 `bootRun` → **Debug**！）。
- **命令行方式**（在 Terminal 执行，前两行解决 Windows 中文乱码）：
  ```powershell
  chcp 65001 | Out-Null
  [Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)
  .\gradlew.bat :app:bootRun
  ```

**看到什么算成功？**  
控制台最后打印出 `Started App in X.XXX seconds`。  
打开浏览器访问：`http://localhost:8080/actuator/health`  
看到：
```json
{"status":"UP"}
```
同时还可以打开 `http://localhost:8080/swagger-ui.html` —— 这是项目自带的“接口测试面板”，后面你写好接口就能直接在这里点按钮测试！

---

## 第 2 关：亲手写出你的第 1 个 Spring Boot 接口

先不碰项目里复杂的业务代码，我们在 `interview.guide.learning.hello` 这个安全的“练习沙盒”里，亲手写出两个文件。

### 2.1 先看懂项目启动类 `App.java`

打开 [App.java](file:///d:/Java%20Project/interview-guide/app/src/main/java/interview/guide/App.java)，核心就是：

```java
@EnableScheduling
@SpringBootApplication(exclude = { /* 这里排除默认单一模型配置，因为项目要支持多模型切换 */ })
public class App {
    public static void main(String[] args) {
        SpringApplication.run(App.class, args);
    }
}
```

**当你点击运行 `main()` 后，底层发生了 4 件事：**
1. `SpringApplication.run` 创建了 **Spring 容器（大管家）**；
2. 大管家读取 `application.yml` 配置，连上 PostgreSQL 和 Redis；
3. 大管家扫描 `interview.guide` 包以及**它下面的所有子包**，把贴了 `@RestController`、`@Service`、`@Repository` 等标签的类全部自动 `new` 一份存起来（这些对象就叫 **Bean**）；
4. 启动内置 Web 服务器，开始在 `8080` 端口等浏览器发请求。

> **记住一条铁律**：你新建的所有练习类，都必须放在 `interview.guide` 下面（例如 `interview.guide.learning.hello`），否则大管家扫描不到！

### 2.2 动手写第 1 个文件：`HelloController.java`

**在 IDEA 里操作**：
1. 在左侧项目树展开：`app/src/main/java/interview/guide`
2. 右键 `guide` → `New` → `Package` → 输入 `learning.hello` → 回车
3. 右键刚才新建的 `hello` 包 → `New` → `Java Class` → 输入 `HelloController` → 回车
4. 复制粘贴以下完整代码：

```java
package interview.guide.learning.hello;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

  @GetMapping("/api/learning/hello")
  public String hello() {
    return "你好，这是我的第一个 Spring Boot 接口！";
  }
}
```

**逐行翻译成大白话：**
- `@RestController`：给这个类贴标签——“我是对外接 HTTP 请求的前台窗口，方法返回什么，就直接发给浏览器”。
- `@GetMapping("/api/learning/hello")`：告诉 Spring——“只要浏览器用 `GET` 方式访问 `http://localhost:8080/api/learning/hello`，就自动调用我下面的 `hello()` 方法”。
- **你不需要在任何地方写 `new HelloController().hello()`！**

### 2.3 重启并亲眼看看效果

> **重要习惯**：每次改完 Java 代码后，必须先点 IDEA 的红色方块（或按 `Ctrl + C`）**停止旧后端**，再重新运行 **`bootRun`**。

启动成功后，在浏览器打开：
```text
http://localhost:8080/api/learning/hello
```
你会亲眼看到网页上写着：**`你好，这是我的第一个 Spring Boot 接口！`** 🎉

### 2.4 进阶一步：拆出 `HelloService`，彻底搞懂“依赖注入”

在真实项目里，**Controller 只负责接发请求（前台服务员），真正的逻辑要放到 Service（后厨厨师）里**。

**对比一下「纯 Java 写法」和「Spring Boot 写法」：**

```java
// 【以前你学的纯 Java 写法】：自己 new
HelloService helloService = new HelloService();
String msg = helloService.greeting("小明");

// 【Spring Boot 写法】：声明需要它，让 Spring 自动塞进来（构造器依赖注入）
@RequiredArgsConstructor
public class HelloController {
    private final HelloService helloService; // 只要写 private final，不用写 new！
}
```

现在动手做！
1. 右键 `learning.hello` 包 → `New` → `Java Class` → 新建 **`HelloService`**：

```java
package interview.guide.learning.hello;

import org.springframework.stereotype.Service;

@Service
public class HelloService {

  public String greeting(String name) {
    if (name == null || name.isBlank()) {
      name = "同学";
    }
    return "你好，" + name + "。你已经成功用上了 Spring 依赖注入！";
  }
}
```
- `@Service`：贴上“我是业务逻辑组件”的标签，让 Spring 大管家启动时自动 `new HelloService()` 备好。

2. 把 `HelloController.java` 改成下面这样：

```java
package interview.guide.learning.hello;

import lombok.RequiredArgsConstructor;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequiredArgsConstructor
public class HelloController {

  private final HelloService helloService;

  @GetMapping("/api/learning/hello")
  public String hello(@RequestParam(required = false) String name) {
    return helloService.greeting(name);
  }
}
```

**新增的 2 个关键注解：**
- `@RequiredArgsConstructor`（来自 Lombok）：编译时自动帮你生成下面这段构造方法——你不用手写：
  ```java
  public HelloController(HelloService helloService) {
      this.helloService = helloService;
  }
  ```
  Spring 看到这个构造方法需要一个 `HelloService`，就会自动从仓库里把刚 `new` 好的 `HelloService` 传进来！
- `@RequestParam(required = false) String name`：自动从网址 `?name=小明` 里把 `小明` 取出来赋值给 `name`。`required = false` 表示不传 `name` 也不报错。

3. **停止并重新运行 `bootRun`**，分别访问：
   - `http://localhost:8080/api/learning/hello` → 输出：`你好，同学。你已经成功用上了 Spring 依赖注入！`
   - `http://localhost:8080/api/learning/hello?name=小明` → 输出：`你好，小明。你已经成功用上了 Spring 依赖注入！`

---

## 第 3 关：理解 `Result<T>`、`record` 和 JSON 通信

在写数据库功能之前，先花 2 分钟看懂本项目所有接口共用的 3 个“规矩”。

### 3.1 规矩一：所有普通接口都装进 `Result<T>` 快递盒

打开 [Result.java](file:///d:/Java%20Project/interview-guide/app/src/main/java/interview/guide/common/result/Result.java)，它只有 3 个字段：
- `code`：业务状态码（`200` 表示成功，其他数字表示出错）
- `message`：提示语（成功是 `"success"`，失败是错误原因）
- `data`：真正的数据，类型是泛型 `T`（可以是对象、列表或 `null`）

**为什么这么干？** 这样前端只需要统一按 `code / message / data` 去拆包裹，不用每个接口猜结构。

### 3.2 规矩二：请求体/响应体优先用 Java `record`

你可能没用过 Java 的 `record` 关键字。对比一下就秒懂：

```java
// 【传统 Java class】：为了装两个字段，要写 20 多行构造方法/getter/equals/toString
// 【Java record】：一行搞定！不可变、自带 title() / content() 访问方法
public record CreateLearningNoteRequest(String title, String content) {}
```

### 3.3 规矩三：报错不要随便 `throw new RuntimeException`

项目里规定业务出错必须抛出 `BusinessException(ErrorCode.XXX, "中文提示")`。  
一旦抛出，[GlobalExceptionHandler.java](file:///d:/Java%20Project/interview-guide/app/src/main/java/interview/guide/common/exception/GlobalExceptionHandler.java) 会自动接住它，并转换成：
```json
{
  "code": 404,
  "message": "学习笔记不存在: 999",
  "data": null
}
```
> **注意**：本项目约定业务错误返回的 **HTTP 状态码依然是 200**，前端通过 JSON 里的 `code` 是不是 `200` 来判断成功还是失败。

---

## 第 4 关（核心实战）：从 0 亲手写一个数据库功能「学习笔记 CRUD」

**CRUD** 就是数据库的 4 个基本动作：**C**reate（新增）、**R**ead（查询）、**U**pdate（修改）、**D**elete（删除）。  
学完这一关，你就掌握了本项目 **90% 业务模块** 的写法！

我们会分 **3 轮** 完成，每一轮都能跑起来看到真实结果：
- **第 1 轮**：建表 SQL + 新增 + 查列表（7 个小文件，照着建就行）
- **第 2 轮**：加上查详情、修改、删除 + 校验失败测试
- **第 3 轮**：把手工转换对象升级成 **MapStruct** 自动生成代码

### 4.1 建好练习包目录

在 IDEA 左侧展开 `app/src/main/java/interview/guide/modules`，右键 `modules` 依次新建以下子包（或者在 Terminal 一条命令全建好）：

```powershell
$dirs = @(
  'app/src/main/java/interview/guide/modules/learningnote/model',
  'app/src/main/java/interview/guide/modules/learningnote/repository',
  'app/src/main/java/interview/guide/modules/learningnote/service'
)
New-Item -ItemType Directory -Force $dirs | Out-Null
```

---

### 4.2 第 1 轮：新增 + 查列表（7 个文件逐个写）

#### 文件 1：Flyway 建表 SQL
在 `app/src/main/resources/db/migration/` 右键 → `New` → `File` → 文件名填：  
**`V20261229__create_learning_notes.sql`**

> ⚠️ **注意版本号！** 当前仓库最新的迁移脚本是 `V20261225__index_resume_analyses.sql`。Flyway 要求新脚本版本号必须比已有脚本更大，中间用**两个下划线 `__`** 分隔。

写入内容：
```sql
CREATE TABLE learning_notes (
  id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  title VARCHAR(200) NOT NULL,
  content TEXT NOT NULL,
  created_at TIMESTAMP(6) NOT NULL
);
```
- `id`：主键，数据库每插入一行自动 +1。
- `title VARCHAR(200) NOT NULL`：最长 200 个字符，不允许为空。
- `content TEXT NOT NULL`：长文本内容，不允许为空。
- `created_at TIMESTAMP(6) NOT NULL`：创建时间。

> **记住**：SQL 文件一旦被 Flyway 执行过，以后就**不能再修改它**（改了启动会报校验错误）。要改表结构时，必须再新建一个版本号更大的 SQL 文件。

---

#### 文件 2：请求 DTO（接收浏览器传来的 JSON）
在 `modules/learningnote/model/` 下新建 **`CreateLearningNoteRequest.java`**：

```java
package interview.guide.modules.learningnote.model;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public record CreateLearningNoteRequest(
  @NotBlank(message = "标题不能为空")
  @Size(max = 200, message = "标题不能超过 200 个字符")
  String title,

  @NotBlank(message = "内容不能为空")
  String content
) {}
```
- 注意包名是 **`jakarta.validation`**（Spring Boot 3/4 统一用 `jakarta`，不要从老教程里抄 `javax`）。
- `@NotBlank`：不能为 `null`、`""` 或全空格。
- `@Size(max = 200)`：和数据库表 `VARCHAR(200)` 保持一致，提前拦截超长输入。

---

#### 文件 3：数据库实体 Entity（和 `learning_notes` 表一一对应）
在 `modules/learningnote/model/` 下新建 **`LearningNoteEntity.java`**：

```java
package interview.guide.modules.learningnote.model;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.PrePersist;
import jakarta.persistence.Table;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

import java.time.LocalDateTime;

@Entity
@Table(name = "learning_notes")
@Getter
@Setter
@NoArgsConstructor
public class LearningNoteEntity {

  @Id
  @GeneratedValue(strategy = GenerationType.IDENTITY)
  private Long id;

  @Column(nullable = false, length = 200)
  private String title;

  @Column(nullable = false, columnDefinition = "TEXT")
  private String content;

  @Column(name = "created_at", nullable = false)
  private LocalDateTime createdAt;

  @PrePersist
  protected void onCreate() {
    createdAt = LocalDateTime.now();
  }
}
```
- `@Entity` + `@Table`：把 Java 类和数据库表绑在一起。
- `@NoArgsConstructor`：让 Lombok 自动生成无参构造方法（JPA 查表还原对象时必须用到）。
- `@PrePersist`：在“首次插入数据库前”自动填上当前时间，不用你手动 `setCreatedAt`。

---

#### 文件 4：响应 DTO（返回给浏览器的 JSON）
在 `modules/learningnote/model/` 下新建 **`LearningNoteResponse.java`**：

```java
package interview.guide.modules.learningnote.model;

import java.time.LocalDateTime;

public record LearningNoteResponse(
  Long id,
  String title,
  String content,
  LocalDateTime createdAt
) {}
```
> **为什么要分开 `Entity` 和 `Response`？**  
> 以后表里可能会多出密码、内部状态、审计字段等不想给前端看的数据，分开后永远不会不小心把敏感字段泄露出去。

---

#### 文件 5：数据库仓库 Repository（不用手写 SQL 实现增删改查）
在 `modules/learningnote/repository/` 下新建 **Interface（注意是接口，不是 Class！）** **`LearningNoteRepository.java`**：

```java
package interview.guide.modules.learningnote.repository;

import interview.guide.modules.learningnote.model.LearningNoteEntity;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface LearningNoteRepository extends JpaRepository<LearningNoteEntity, Long> {
}
```
**魔法在这里**：虽然接口里是空的，但只要继承了 `JpaRepository<实体类型, 主键类型>`，Spring 启动时就会自动帮你生成实现类，白送你 `save()`、`findById()`、`findAll()`、`delete()` 等常用方法！

---

#### 文件 6：业务层 Service
在 `modules/learningnote/service/` 下新建 **`LearningNoteService.java`**：

```java
package interview.guide.modules.learningnote.service;

import interview.guide.common.exception.BusinessException;
import interview.guide.common.exception.ErrorCode;
import interview.guide.modules.learningnote.model.CreateLearningNoteRequest;
import interview.guide.modules.learningnote.model.LearningNoteEntity;
import interview.guide.modules.learningnote.model.LearningNoteResponse;
import interview.guide.modules.learningnote.repository.LearningNoteRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
@RequiredArgsConstructor
public class LearningNoteService {

  private final LearningNoteRepository repository;

  @Transactional
  public LearningNoteResponse create(CreateLearningNoteRequest request) {
    LearningNoteEntity entity = new LearningNoteEntity();
    entity.setTitle(request.title());
    entity.setContent(request.content());
    LearningNoteEntity saved = repository.save(entity);
    return toResponse(saved);
  }

  @Transactional(readOnly = true)
  public List<LearningNoteResponse> list() {
    return repository.findAll().stream()
      .map(this::toResponse)
      .toList();
  }

  private LearningNoteResponse toResponse(LearningNoteEntity entity) {
    return new LearningNoteResponse(
      entity.getId(),
      entity.getTitle(),
      entity.getContent(),
      entity.getCreatedAt()
    );
  }
}
```
- **`@Transactional`（事务）**：你可以理解为“要么全部成功，要么全部撤回”。比如转账时扣钱和加钱，如果中途报错，数据库会自动回滚。`readOnly = true` 表示这个方法只查不改，性能更好。
- **两条重要避坑规则**：
  1. 不要在 `@Transactional` 方法里调用大模型 AI 或上传文件（会长时间占住数据库连接）；
  2. 不要在同一个类里用 `this.xxx()` 调另一个 `@Transactional` 方法（会绕过 Spring 的事务代理）。

---

#### 文件 7：接口层 Controller
在 `modules/learningnote/` 下新建 **`LearningNoteController.java`**：

```java
package interview.guide.modules.learningnote;

import interview.guide.common.result.Result;
import interview.guide.modules.learningnote.model.CreateLearningNoteRequest;
import interview.guide.modules.learningnote.model.LearningNoteResponse;
import interview.guide.modules.learningnote.service.LearningNoteService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
@RequestMapping("/api/learning-notes")
@RequiredArgsConstructor
public class LearningNoteController {

  private final LearningNoteService service;

  @PostMapping
  public Result<LearningNoteResponse> create(
      @Valid @RequestBody CreateLearningNoteRequest request) {
    return Result.success(service.create(request));
  }

  @GetMapping
  public Result<List<LearningNoteResponse>> list() {
    return Result.success(service.list());
  }
}
```
- 类上的 `@RequestMapping("/api/learning-notes")` 是所有方法共同的“前缀路径”。
- `@RequestBody`：把请求体里的 JSON 文本自动转成 Java 对象 `CreateLearningNoteRequest`。
- `@Valid`：在进入方法前自动检查 `@NotBlank`、`@Size` 这些规则，不合格就直接被拦截。

---

#### ✅ 第 1 轮验收！

1. 先停止旧的 `bootRun`，再在 Terminal 检查编译：
   ```powershell
   .\gradlew.bat :app:compileJava
   ```
   看到 `BUILD SUCCESSFUL` 后，重新运行 `bootRun`（启动时 Flyway 会自动创建 `learning_notes` 表！）。

2. 在另一个 Terminal 标签页执行，创建一条笔记并查出列表：
   ```powershell
   $body = @{ title = '第一次理解 Spring Bean'; content = 'Spring 容器帮我创建和注入对象。' } | ConvertTo-Json
   $created = Invoke-RestMethod -Uri 'http://localhost:8080/api/learning-notes' -Method Post -ContentType 'application/json; charset=utf-8' -Body $body
   $created

   Invoke-RestMethod 'http://localhost:8080/api/learning-notes'
   ```
   如果你看到返回了带有 `id: 1` 和 `createdAt` 的 JSON，恭喜你，你已经亲手打通了 **浏览器 → Controller → Service → Repository → PostgreSQL** 全链路！

---

### 4.3 第 2 轮：加上查详情、修改、删除 + 拦截测试

1. 打开 `LearningNoteService.java`，在 `list()` 方法后面加入这 3 个方法：

```java
  @Transactional(readOnly = true)
  public LearningNoteResponse get(Long id) {
    LearningNoteEntity entity = repository.findById(id)
      .orElseThrow(() -> new BusinessException(
        ErrorCode.NOT_FOUND, "学习笔记不存在: " + id));
    return toResponse(entity);
  }

  @Transactional
  public LearningNoteResponse update(Long id, CreateLearningNoteRequest request) {
    LearningNoteEntity entity = repository.findById(id)
      .orElseThrow(() -> new BusinessException(
        ErrorCode.NOT_FOUND, "学习笔记不存在: " + id));
    entity.setTitle(request.title());
    entity.setContent(request.content());
    return toResponse(repository.save(entity));
  }

  @Transactional
  public void delete(Long id) {
    LearningNoteEntity entity = repository.findById(id)
      .orElseThrow(() -> new BusinessException(
        ErrorCode.NOT_FOUND, "学习笔记不存在: " + id));
    repository.delete(entity);
  }
```
> **`Optional` 是什么？** `repository.findById(id)` 不保证一定能查到数据（比如 ID 不存在），它返回一个“可能为空的盒子” `Optional`。调用 `.orElseThrow(...)` 的意思是：“如果盒子里有东西就取出来；如果空着，就直接抛出业务异常”。

2. 打开 `LearningNoteController.java`，在顶部补上 3 个 import：
```java
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PutMapping;
```
并在 `list()` 后面加入这 3 个接口：
```java
  @GetMapping("/{id}")
  public Result<LearningNoteResponse> get(@PathVariable Long id) {
    return Result.success(service.get(id));
  }

  @PutMapping("/{id}")
  public Result<LearningNoteResponse> update(
      @PathVariable Long id,
      @Valid @RequestBody CreateLearningNoteRequest request) {
    return Result.success(service.update(id, request));
  }

  @DeleteMapping("/{id}")
  public Result<Void> delete(@PathVariable Long id) {
    service.delete(id);
    return Result.success(null);
  }
```
- `{id}` + `@PathVariable Long id`：把网址 `/api/learning-notes/1` 末尾的 `1` 自动取出来传给变量 `id`。

3. **重启 `bootRun`**，在 Terminal 测试详情、修改、删除以及**故意传空标题**：
```powershell
$id = $created.data.id

# 查详情
Invoke-RestMethod "http://localhost:8080/api/learning-notes/$id"

# 修改
$updateBody = @{ title = '彻底理解 Spring Bean'; content = '容器创建并注入对象。' } | ConvertTo-Json
Invoke-RestMethod -Uri "http://localhost:8080/api/learning-notes/$id" -Method Put -ContentType 'application/json; charset=utf-8' -Body $updateBody

# 故意传空标题，看 @NotBlank + GlobalExceptionHandler 如何拦截
$badBody = @{ title = ''; content = '应该被拒绝' } | ConvertTo-Json
Invoke-RestMethod -Uri 'http://localhost:8080/api/learning-notes' -Method Post -ContentType 'application/json; charset=utf-8' -Body $badBody

# 删除
Invoke-RestMethod -Uri "http://localhost:8080/api/learning-notes/$id" -Method Delete
```
你会看到空标题请求返回了 `code: 400, message: "标题不能为空"`！

---

### 4.4 第 3 轮：用 MapStruct 干掉手工 `toResponse`

字段少时手写 `new LearningNoteResponse(entity.getId(), ...)` 还行，字段有 30 个就会写到崩溃。本项目用 **MapStruct** 在编译期自动帮你生成转换代码。

1. 在 `app/src/main/java/interview/guide/infrastructure/mapper/` 下新建 **`LearningNoteMapper.java`**：
```java
package interview.guide.infrastructure.mapper;

import interview.guide.modules.learningnote.model.LearningNoteEntity;
import interview.guide.modules.learningnote.model.LearningNoteResponse;
import org.mapstruct.Mapper;

@Mapper(componentModel = "spring")
public interface LearningNoteMapper {
  LearningNoteResponse toResponse(LearningNoteEntity entity);
}
```
- `componentModel = "spring"`：让 MapStruct 生成的实现类自动贴上 `@Component` 标签，可以直接注入到 Service 里用。

2. 打开 `LearningNoteService.java`：
   - 顶部加 import：`import interview.guide.infrastructure.mapper.LearningNoteMapper;`
   - 字段里加：`private final LearningNoteMapper mapper;`
   - 把 `toResponse(...)` 全换成 `mapper.toResponse(...)`，把 `.map(this::toResponse)` 换成 `.map(mapper::toResponse)`
   - 删除原来的私有方法 `toResponse(...)`。

3. 执行编译并**亲眼看看 MapStruct 自动生成的 Java 文件**：
```powershell
.\gradlew.bat :app:compileJava
```
编译成功后，去 IDEA 左侧展开 `app/build/generated/sources/annotationProcessor/java/main/interview/guide/infrastructure/mapper/`，打开 `LearningNoteMapperImpl.java`——你会恍然大悟：**原来框架根本没有魔法，它只是替你把重复的 `get/set` 代码生成好了！**

---

## 第 5 关：给你的代码写第 1 个单元测试

**什么是单元测试？**  
不用启动 8080 服务器、不用连数据库，直接用 Java 代码测试你写的某个类算得对不对。

1. 在 `app/src/test/java/interview/guide/` 下右键新建 package `learning.hello`。
2. 在里面新建 **`HelloServiceTest.java`**：

```java
package interview.guide.learning.hello;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import static org.assertj.core.api.Assertions.assertThat;

class HelloServiceTest {

  private final HelloService helloService = new HelloService();

  @Test
  @DisplayName("传入姓名时返回个性化问候")
  void shouldGreetNamedUser() {
    String result = helloService.greeting("小明");
    assertThat(result).isEqualTo("你好，小明。你已经成功用上了 Spring 依赖注入！");
  }

  @Test
  @DisplayName("姓名为空白时使用默认称呼")
  void shouldUseDefaultNameForBlankInput() {
    String result = helloService.greeting(" ");
    assertThat(result).contains("同学");
  }
}
```
3. 在 IDEA 里点类旁边的绿色三角运行，或者在 Terminal 运行：
```powershell
.\gradlew.bat :app:test --tests "interview.guide.learning.hello.HelloServiceTest" --no-daemon
```
看到两个绿色对勾，你就学会了最基本的 **JUnit 5 + AssertJ** 单元测试！

---

## 第 6 关：用刚学会的套路看懂真实项目「简历上传 → AI 分析」

你现在已经会了 `Controller → Service → Repository → Entity → DTO → Mapper`。现在把这套招式套进本项目最经典的真实业务——**简历模块**（路径都在 `app/src/main/java/interview/guide/modules/resume/` 下）。

### 6.1 上传接口其实分“前半段同步”和“后半段异步”

```mermaid
sequenceDiagram
    participant U as 浏览器
    participant C as ResumeController
    participant S as ResumeUploadService
    participant R as Redis Stream
    participant W as AnalyzeStreamConsumer
    participant AI as 大模型 (LLM)
    participant DB as PostgreSQL

    U->>C: POST /api/resumes/upload (上传PDF)
    C->>S: ①校验格式/大小 → ②SHA-256哈希去重 → ③Tika提取文字 → ④存进RustFS
    S->>DB: ⑤写入记录 (状态: PENDING)
    S->>R: ⑥往排队机投递消息 {resumeId}
    S-->>U: 立刻返回 {id, status: "PENDING"}
    Note over R,W: 后台消费者线程慢慢干活（不卡页面）
    W->>R: ⑦领取消息 {resumeId}
    W->>DB: ⑧条件抢单 (PENDING → PROCESSING)
    W->>AI: ⑨调用 ResumeGradingService 让AI评分
    AI-->>W: 返回结构化 JSON
    W->>DB: ⑩保存报告 (状态: COMPLETED)
```

### 6.2 逐个打开这 4 个真实文件对照看（每看懂一个你就升级了）

1. **[ResumeController.java](file:///d:/Java%20Project/interview-guide/app/src/main/java/interview/guide/modules/resume/ResumeController.java)**  
   比你写的 `LearningNoteController` 只多了两样东西：
   - `@RateLimit(dimension = Dimension.IP, count = 5)`：限制同一个 IP 每秒最多传 5 次（防刷接口）；
   - `MultipartFile file`：专门用来接收上传的文件字节。

2. **[ResumeGradingService.java](file:///d:/Java%20Project/interview-guide/app/src/main/java/interview/guide/modules/resume/service/ResumeGradingService.java)**（**怎么用 Java 调 AI？**）  
   打开 `app/src/main/resources/prompts/resume-analysis-user.st` 和 `resume-analysis-system.st`，它们就是给 AI 看的“考卷模板”，里面的 `{resumeText}` 会被替换成简历纯文本。  
   核心流程只有 4 步：
   - 用 `PromptTemplate` 把简历文本填进 `.st` 模板；
   - 用 `BeanOutputConverter` 把内部 `record ResumeAnalysisResponseDTO` 翻译成“你必须按这些 JSON 字段回答”的指令拼进系统提示词；
   - 通过 `LlmProviderRegistry` 拿到当前默认聊天模型 `ChatClient`；
   - 交给 `StructuredOutputInvoker` 去请求模型，如果 AI 没按 JSON 格式返回，它会自动带错误原因重试。

3. **[AnalyzeStreamConsumer.java](file:///d:/Java%20Project/interview-guide/app/src/main/java/interview/guide/modules/resume/listener/AnalyzeStreamConsumer.java)**（**后台消费者怎么防重复？**）  
   核心看 `tryMarkProcessing`：它执行了一条带条件的 `UPDATE` SQL（`WHERE id = ? AND analyze_status = 'PENDING'`）。只有把状态从 `PENDING` 改成 `PROCESSING` 的那一个线程才算“抢单成功”，并且带着唯一 `attemptId` 和心跳时间干活，防止多台服务器重复分析同一份简历。

4. **真实动手体验一次**：  
   在 `.env` 里填好有效的 `AI_BAILIAN_API_KEY`（去阿里云百炼控制台申请），重启 `bootRun`，打开 Swagger 里的 `POST /api/resumes/upload` 上传一份你自己写的测试 PDF，再连续查询 `GET /api/resumes/{id}/detail`，亲眼看着 `analyzeStatus` 从 `PENDING` → `PROCESSING` → `COMPLETED`！

---

## 第 7 关：大白话搞懂 RAG 知识库 + 3 个进阶亮点

### 7.1 知识库 RAG 问答（为什么 AI 能回答你自己的资料？）

如果直接问大模型“我们实验室的服务器 IP 是什么”，它肯定瞎编。**RAG** 就是“先翻你上传的笔记，再照着笔记回答”：

**阶段 A — 存资料（入库）：**
1. 上传 PDF/Word/Markdown → `KnowledgeBaseParseService` 用 Tika 提取文字；
2. 把长文章切成小段（每段叫一个 **Chunk**，约 800 Token）；
3. 调用 **Embedding 模型**（默认 1024 维 `qwen3.7-text-embedding`），把每个 Chunk 变成一串数字向量；
4. 存进 PostgreSQL 的 `vector_store` 表（**pgvector** 扩展提供向量存储与余弦距离搜索）。

**阶段 B — 问问题（检索 + 流式回答）：**
1. 用户提问 → 按需改写问题（Query Rewrite），让关键词更清晰；
2. 把问题也变成 1024 维向量 → 在 `vector_store` 里找最像的前 **TopK** 段资料（过滤掉相似度低于阈值的噪音）；
3. 把“找到的资料 + 用户问题”一起填进 `knowledgebase-query-user.st`；
4. 调用大模型生成答案，用 **SSE（`Flux<String>`，`text/event-stream`）** 边生成边往浏览器吐字，实现打字机效果！

建议按顺序打开这 3 个文件对照读：
- `modules/knowledgebase/KnowledgeBaseController.java`
- `modules/knowledgebase/service/KnowledgeBaseVectorService.java`
- `modules/knowledgebase/service/KnowledgeBaseQueryService.java`

### 7.2 顺便看懂项目里的 3 个高频面试亮点

1. **`@RateLimit` 分布式限流（AOP + Redis Lua）**：  
   在方法上贴 `@RateLimit`，[`RateLimitAspect.java`](file:///d:/Java%20Project/interview-guide/app/src/main/java/interview/guide/common/aspect/RateLimitAspect.java) 会自动在方法执行前拦截，去 Redis 执行一段 Lua 脚本做“原子计数 + 扣减”，防止多台机器各自算账导致超发。
2. **Java 25 虚拟线程**：  
   `application.yml` 里配置了 `spring.threads.virtual.enabled: true`。调 AI 和等数据库都是“等待网络”（I/O 密集型），虚拟线程让少量物理线程也能同时扛住海量等待连接。
3. **PDF 导出（iText 8）**：  
   返回普通 JSON 用 `Result<T>`；导出 PDF 文件是二进制字节流，所以接口返回 `ResponseEntity<byte[]>`，并在响应头里告诉浏览器“这是附件 PDF”。

---

## 第 8 关：文字面试、语音面试与启动 React 前端

### 8.1 一张表彻底分清 REST、SSE、WebSocket

| 协议 | 怎么通信 | 像什么 | 本项目哪里用 |
| :--- | :--- | :--- | :--- |
| **REST (HTTP)** | 一问一答，答完就挂 | 发微信文字消息 | 查列表、上传简历、创建面试 |
| **SSE** | 一次提问，服务器一直单向吐字 | 看新闻直播字幕 | 知识库问答的打字机流式回复 |
| **WebSocket** | 接通后双方同时收发 | 打微信语音电话 | 实时语音面试（上传麦克风音频 + 下发字幕和 AI 语音） |

### 8.2 面试模块两个巧妙设计
- **Skill 驱动出题**：不同岗位（Java、前端、算法、AI Agent）的出题规则写在 `app/src/main/resources/skills/` 下的文本文件里，换岗位不用改 Java 代码。
- **统一评估 + 上下文压缩**：文字和语音共用 `common/evaluation/UnifiedEvaluationService.java` 分批评估（每批 8 组问答，失败拆小重试最多 6 次）；语音对话太长时，`VoiceContextCompressor` 会把早期对话压成摘要，防止超出模型字数上限和烧钱。

### 8.3 启动 React 前端，看看前后端怎么“牵手”

保持后端 `bootRun` 正常运行，在 IDEA 底部点 `+` **新开一个 Terminal 标签页**：

```powershell
cd frontend
corepack enable
pnpm install
pnpm dev
```

打开浏览器访问 **`http://localhost:5173`** 🎉

**为什么浏览器开的是 `5173`，却能连上 `8080` 的后端？**  
打开 [`frontend/vite.config.ts`](file:///d:/Java%20Project/interview-guide/frontend/vite.config.ts#L31-L52)：Vite 开发服务器配置了代理——页面发往 `/api/...` 和 `/ws/...` 的请求，都会由 Vite 悄悄转发给 `http://localhost:8080`。这样做还能顺便绕开浏览器的 **CORS（跨域拦截）** 限制！

再看一眼 [`frontend/src/api/request.ts`](file:///d:/Java%20Project/interview-guide/frontend/src/api/request.ts#L166-L194)：Axios 响应拦截器会自动检查后端的 `Result<T>` 信封，如果 `code === 200` 就自动把里面的 `data` 拆出来交给页面显示，失败就把 `message` 抛出去弹窗提示。

---

## 第 9 关：排错急救站 & 完整自检清单

### 9.1 遇到报错不要慌，按表直接查

| 你看到的现象 / 报错 | 原因 | 解决办法 |
| :--- | :--- | :--- |
| `Set RUSTFS_RPC_SECRET in .env` | `.env` 里的 `RUSTFS_RPC_SECRET` 是空的 | 用 1.3 的命令生成随机串填进去，重跑 `docker compose -f docker-compose.dev.yml up -d` |
| `APP_AI_CONFIG_ENCRYPTION_KEY` 相关启动失败 | `.env` 里加密密钥为空，或用了 `App.java` 绿三角没读到 `.env` | 填好密钥，并改用 **Gradle 面板的 `bootRun`** 启动 |
| `Connection to localhost:5432 refused` | Docker 没启动，或容器端口没映射出来 | 打开 Docker Desktop → `docker compose -f docker-compose.dev.yml up -d --force-recreate postgres redis` |
| `password authentication failed` | 第一次启动容器时的密码与当前 `.env` 不同 | 改回原密码；或（会清空本地练习数据）`docker compose -f docker-compose.dev.yml down -v` 后重新 `up -d` |
| Flyway 报 `checksum mismatch` | 改了已经执行过的 `.sql` 文件 | 还原该 `.sql` 文件；结构要改就新建版本号更大的 `.sql` |
| 编译报找不到 `getXxx()` 或 `XxxMapperImpl` | IDEA 注解处理器没打开 | `Settings` → `Compiler` → `Annotation Processors` → 勾选 **Enable annotation processing** |
| 控制台中文变乱码 | PowerShell 默认 GBK 编码 | 先运行 `chcp 65001` 和 `[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)` |
| 前端提示“无法连接后端服务” | 8080 后端没起起来 | 查看后端控制台是否有 `Started App`，访问 `http://localhost:8080/actuator/health` |
| 简历一直卡在 `PENDING` / `PROCESSING` | Redis 没起来，或百炼 API Key 无效/没额度 | 看后端控制台搜索 `ERROR` 或 `RESUME_ANALYSIS_FAILED` |

### 9.2 毕业自检清单（打完这些勾，你就正式入门 Spring Boot 了！）

- [ ] 我能说清 `App.main` 启动后 Spring 容器、Bean、依赖注入分别干了什么。
- [ ] 我亲手写出了 `HelloController` + `HelloService`，并通过浏览器访问成功。
- [ ] 我亲手用 Flyway + JPA + Lombok + MapStruct 完成了一个能存进 PostgreSQL 的「学习笔记」增删改查功能。
- [ ] 我亲手写并跑通了 `HelloServiceTest` 单元测试。
- [ ] 我能对照源码说出简历上传的同步步骤（Tika、RustFS、哈希去重）和异步步骤（Redis Stream、LLM 结构化输出）。
- [ ] 我能用自己的话讲清楚 RAG 知识库、REST/SSE/WebSocket 的区别，以及 Vite 代理怎么把 5173 连上 8080。
- [ ] 改完后端我会跑 `.\gradlew.bat :app:compileJava`；改完前端我会跑 `pnpm run build`。

> **下一步可以挑战的小任务**：  
> 给你的「学习笔记」功能加一个 `GET /api/learning-notes/search?keyword=Spring` 接口（提示：在 `LearningNoteRepository` 里加一行 `List<LearningNoteEntity> findByTitleContaining(String keyword);`，Spring Data JPA 会自动生成 `LIKE %keyword%` 查询！），写完后试着用 Swagger 搜一下！
