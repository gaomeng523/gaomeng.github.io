# Spring AI 中的 MCP（模型上下文协议）完全指南

> 本文基于 Spring AI 应用开发课程整理，系统介绍 MCP 的概念、架构以及在 Spring AI 中的应用实践。

## 目录

- [一、什么是 MCP？](#一什么是-mcp)
- [二、MCP 的核心价值](#二mcp-的核心价值)
- [三、MCP Java SDK 架构](#三mcp-java-sdk-架构)
- [四、Spring AI 接入 MCP Server](#四spring-ai-接入-mcp-server)
- [五、自定义 MCP Server](#五自定义-mcp-server)
- [六、MCP 部署策略](#六mcp-部署策略)
- [七、推荐的 MCP Server](#七推荐的-mcp-server)
- [八、总结](#八总结)

---

## 一、什么是 MCP？

### 1.1 MCP 的由来

在 AI 应用开发中，我们经常遇到这样的场景：

- 智能助手需要调用高德地图获取位置信息
- 用户提问时，系统需要通过联网搜索获取最新信息
- 企业内部多个 AI 应用都依赖同一个用户权限校验服务、知识库查询工具

传统的 **Tool Calling（工具调用）** 虽然能让大模型突破语言生成的局限，主动调用外部系统完成任务，但随着工具数量增长和应用场景复杂化，暴露出一系列工程挑战：

- ❌ 工具接口格式不统一，需为每个服务定制解析逻辑
- ❌ 模型侧需硬编码工具定义（函数名、参数 schema），缺乏动态发现能力
- ❌ 多平台兼容性差

**MCP（Model Context Protocol，模型上下文协议）** 应运而生。它不是替代 Tool Calling，而是为其提供一个**统一、可扩展、跨平台的连接基础设施**。

### 1.2 MCP 是什么？

> MCP (Model Context Protocol) is an open-source standard for connecting AI applications to external systems.
> 
> Think of MCP like a USB-C port for AI applications. Just as USB-C provides a standardized way to connect electronic devices, MCP provides a standardized way to connect AI applications to external systems.

**核心理解：**

- **Tool Calling** 是"决策行为"：模型决定"要不要调用工具"、"调哪个工具"、"传什么参数"
- **MCP** 是"通信协议"：规定"如何描述工具"、"如何发起调用"、"如何传递结果"、"如何管理会话状态"

这就像 Web 应用中的浏览器与 HTTP 协议的关系：
- 浏览器决定要访问哪个页面（相当于模型发起 Tool Calling）
- 而真正完成数据传输的是底层的 HTTP 协议（相当于 MCP 承载调用过程）

### 1.3 MCP 能做什么？

MCP 让 AI 模型不再只是"聊天机器人"，而是可以：

✅ 获取你的私人数据（在授权前提下）  
✅ 使用专业工具执行任务  
✅ 自动完成复杂工作流

**典型案例：**

**企业级数据分析助手**

销售经理问："为什么上个月华南区销量下降了？"

AI 通过 MCP 同时访问：
- CRM 系统（客户跟进记录）
- ERP 系统（库存与发货数据）
- 邮件系统（内部沟通异常报告）

分析发现：某关键供应商延迟交货导致缺货，自动生成可视化图表 + 改进建议文档。

---

## 二、MCP 的核心价值

### 2.1 对比传统方式

**没有 MCP 的情况：**

假设你要做一个旅游推荐机器人，它可以查天气、查景点信息、预定酒店。这些功能分别由三个不同的团队提供服务。

如果每个服务都自己定义一套交互方式——有的用 REST API，有的用 gRPC，有的返回 XML，有的要求特定 Header 认证……你的 AI 应用程序就要写三套调用逻辑，维护三种错误处理机制。

更糟糕的是，AI 本身并不直接理解 HTTP 请求怎么发、JSON 怎么构造。它只能告诉你："我想查某个用户的地址。"至于怎么调用接口、传什么参数、如何解析结果，必须有人帮它完成。

**有了 MCP 之后：**

就像所有设备都统一用 USB-C 充电一样，只要遵循这个标准，就能**即插即用**。

### 2.2 生态价值

- **对于开发者**：不再为每个 AI 应用重复开发插件，只需做一个 MCP Server，多个 AI 都能调用
- **对于 AI 应用商**：可以快速集成海量工具，增强产品竞争力
- **对于普通用户**：可以获得更聪明、更懂你、能办事的 AI 助手，而不是只会回答问题的"百科机器人"

---

## 三、MCP Java SDK 架构

### 3.1 三层架构

Java MCP 实现采用三层架构：

```
┌─────────────────┐
│  Client/Server   │  ← 谁发起请求？谁处理任务？
├─────────────────┤
│     Session      │  ← 管理会话生命周期，确保不丢单、不错乱
├─────────────────┤
│    Transport     │  ← 消息怎么传过去？用什么方式送？
└─────────────────┘
```

**形象比喻：点外卖系统**

| MCP 架构层 | 功能说明 | 比喻 |
|-----------|---------|------|
| Client / Server | 谁发起请求？谁处理任务？ | 顾客和餐厅厨师 |
| Session 层 | 管理会话生命周期，确保不丢单、不错乱 | 订单管理系统（订单号、状态跟踪） |
| Transport 层 | 消息怎么传过去？用什么方式送？ | 手机消息通道 + 外卖骑手 |

#### 第一层：Client/Server —— "谁点餐？谁做饭？"

- **McpClient（客户端）**：你是顾客，AI 是你的"点餐代理"
  - 接收你说的话："点牛肉汉堡"
  - 转化成标准格式的请求，发给餐厅系统
  - 不关心怎么送消息、也不管网络细节，只关心："我要下单"

- **McpServer（服务端）**：麦当劳厨房 + 订单处理系统
  - 收到请求后，检查菜单是否存在、库存是否充足
  - 安排厨师做汉堡
  - 返回结果："订单已创建，预计 25 分钟送达"

#### 第二层：Session 层（DefaultMcpSession）—— "订单管理系统"

负责管理对话过程，确保不丢单、不错乱、能追踪状态：

- 当你第一次点餐时，创建一个"会话"（就像打开一个聊天窗口）
- 给每个请求分配唯一编号（如 order-1001），防止多个订单混淆
- 记录当前状态：初始化中 → 下单成功 → 制作中 → 骑手取餐 → 配送中 → 已送达
- 支持异步通信：你可以继续问"奶茶好了吗？"，而不用等汉堡先送到

#### 第三层：Transport 层（McpTransport）—— "外卖骑手 + 通信管道"

解决：消息怎么传过去？用什么方式送？

McpTransport 的任务：
- 把你的点餐请求（Java 对象）变成一串可以传输的数据（JSON-RPC 格式）
- 通过某种"运输方式"发送给服务器
- 再把服务器的回复原样带回来，还原成 Java 对象

**整个过程简化为：**

```
用户
  ↓
[ McpClient ] ← AI助手（我要点餐！）
  ↓
[ DefaultMcpSession ] ← 订单管家（这是order-1001，正在处理...）
  ↓
[ McpTransport ] ← 快递员（把订单纸条交给厨房）
  ↓
[ McpServer ] ← 厨房+收银台（收到！马上做）
```

### 3.2 传输协议

MCP Java SDK 提供了多种"通信方式"，目前支持三种传输协议：

#### 1. Stdio（标准输入输出）

- 通过标准输入/输出（stdin 和 stdout）在两个程序之间传消息
- 高效直接，就像两个人面对面交谈
- **适用场景**：本地插件化 MCP Server

#### 2. SSE（Server-Sent Events）

- 基于 Java HttpClient 发起 HTTP 请求，并接收服务端持续发送的事件流
- 就像两个人使用微信聊天，微信持续发消息更新进度
- **适用场景**：作为独立服务部署的 MCP Server

#### 3. WebFlux SSE

- 基于 WebFlux 的非阻塞、响应式编程模型，处理 SSE 流
- 类似开车上班，导航不只是告诉你一次路线，而是全程动态调整
- 能同时监控多个车辆、自动调节信息频率
- **适用场景**：高并发、响应式系统

> 💡 **实际开发建议**：阅读目标 MCP Server 的文档或源码，查看其入口脚本或服务器监听逻辑，可快速确认所用传输协议。

---

## 四、Spring AI 接入 MCP Server

### 4.1 环境准备

在使用 MCP Client 之前，通常需要先运行一个或多个 MCP Server 实例。许多 MCP Server 是通过 `npx` 或 `uvx` 命令启动的。

**示例配置：**

```json
{
  "mcpServers": {
    "fetch": {
      "command": "uvx",
      "args": ["mcp-server-fetch"]
    },
    "baidu-map": {
      "command": "npx",
      "args": ["-y", "@baidumap/mcp-server-baidu-map"],
      "env": {
        "BAIDU_MAP_API_KEY": "xxx"
      }
    }
  }
}
```

### 4.2 主流 MCP 客户端

市面上有很多类型的 MCP 客户端，比如电脑软件、代码编辑器插件、智能自动化框架等。

**功能支持矩阵：**

| 客户端 | Resources | Prompts | Tools | Sampling | Roots |
|--------|-----------|---------|-------|----------|-------|
| Claude Desktop App | ✅ | ✅ | ✅ | ❌ | ❌ |
| Cursor | ❌ | ❌ | ✅ | ❌ | ❌ |
| Cline | ✅ | ❌ | ✅ | ❌ | ❌ |
| Continue | ✅ | ✅ | ✅ | ❌ | ❌ |

**表头说明：**
- **Resources**：资源访问能力，能否读取或列出远程 MCP 服务器提供的文件、数据集等资源
- **Prompts**：提示工程支持，允许客户端发送预定义或动态构造的 Prompt 模板
- **Tools**：工具调用能力，表示客户端是否支持调用 MCP 服务器暴露的功能接口
- **Sampling**：采样生成，支持生成多个候选结果并进行对比、排序或选择最优输出
- **Roots**：定义客户端可访问的资源根目录范围，控制权限边界

接下来重点介绍两款具有代表性的 MCP 客户端：**Cursor** 和 **Cline**。

### 4.3 Cursor 集成 MCP

Cursor 是一个完整的 AI 驱动编程工具（AI 驱动的 IDE），可以直接用自然语言和它对话。

#### 安装方式一：一键安装

从 MCP 库中安装 MCP 服务器，并通过 OAuth 完成认证。

#### 安装方式二：使用 mcp.json

通过 JSON 文件配置自定义 MCP 服务器：

**步骤：**

1. 从 MCP 社区找到你要安装的 MCP 服务器（如百度地图）
2. 申请 API Key（以百度地图为例，在 Baidu Maps Open Platform 注册并创建服务器端 API 密钥）
3. 打开 Cursor Settings → MCP → Add Custom MCP
4. 添加配置：

```json
{
  "mcpServers": {
    "baidu-map": {
      "command": "npx",
      "args": ["-y", "@baidumap/mcp-server-baidu-map"],
      "env": {
        "BAIDU_MAP_API_KEY": "<YOUR_API_KEY>"
      }
    }
  }
}
```

5. 看到 MCP 处对应的 MCP 服务器显示绿色，并且有 `[XX tools enabled]` 就说明安装成功了

#### 测试效果

**请求：** "帮我查询西安的天气"

**执行过程：**

1. 大模型把用户任务分成两步：
   - 获取西安市的地理坐标
   - 根据西安市的地理坐标，查询实时和预报天气
2. 调用相应的工具（可能需要用户授权）
3. 返回详细的天气信息

**关闭 MCP 服务后重新查询：** 大模型就通过搜索获知天气信息了（效果较差）。

#### 添加多个 MCP 服务

可以继续添加其他 MCP 服务，如 12306：

```json
{
  "mcpServers": {
    "baidu-map": {
      "command": "npx",
      "args": ["-y", "@baidumap/mcp-server-baidu-map"],
      "env": {
        "BAIDU_MAP_API_KEY": "<YOUR_API_KEY>"
      }
    },
    "12306-mcp": {
      "command": "npx",
      "args": ["-y", "12306-mcp"]
    }
  }
}
```

**复合任务测试：**

请求："我明天上午打算从西安去北京，帮我推荐列车信息及穿搭衣物"

客户端会根据请求拆分任务，调用多个 MCP 服务（百度地图 + 12306），共同完成。

### 4.4 Cline 集成 MCP

Cline 是一个基于 MCP 协议构建的独立命令行 AI 代理工具，允许用户通过自然语言与本地系统进行交互。

#### 安装步骤

1. 打开 VSCode，搜索插件 [Cline Chinese]（中文版本）
2. 安装后进入 Cline 界面
3. 配置 API 提供商（如阿里云 Qwen、Anthropic 等）
4. 点击 MCP 服务器，进行安装配置

#### 配置方式

与 Cursor 类似，使用配置 JSON 的方式安装 MCP 服务器：

```json
{
  "mcpServers": {
    "baidu-map": {
      "command": "npx",
      "args": ["-y", "@baidumap/mcp-server-baidu-map"],
      "env": {
        "BAIDU_MAP_API_KEY": "<YOUR_API_KEY>"
      }
    },
    "12306-mcp": {
      "command": "npx",
      "args": ["-y", "12306-mcp"]
    }
  }
}
```

配置文件位置：`cline_mcp_settings.json`

### 4.5 Spring AI 代码接入 MCP Server

除了上述客户端，我们也可以通过 Spring AI 代码来接入 MCP 资源。

#### 创建项目

**pom.xml 依赖：**

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>com.alibaba.cloud.ai</groupId>
        <artifactId>spring-ai-alibaba-starter-dashscope</artifactId>
    </dependency>
    <!-- MCP Client -->
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-starter-mcp-client</artifactId>
    </dependency>
</dependencies>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.alibaba.cloud.ai</groupId>
            <artifactId>spring-ai-alibaba-bom</artifactId>
            <version>1.0.0.2</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

**application.yml 配置：**

```yaml
spring:
  ai:
    dashscope:
      api-key: ${DASHSCOPE_API_KEY}
    mcp:
      client:
        request-timeout: 60000
        stdio:
          servers-configuration: classpath:/mcp/mcp-servers-config.json

logging:
  level:
    io.modelcontextprotocol.client: DEBUG
    io.modelcontextprotocol.spec: DEBUG
```

**mcp/mcp-servers-config.json：**

```json
{
  "mcpServers": {
    "baidu-map": {
      "command": "npx.cmd",
      "args": ["-y", "@baidumap/mcp-server-baidu-map"],
      "env": {
        "BAIDU_MAP_API_KEY": "${BAIDU_MAP_API_KEY}"
      }
    }
  }
}
```

> ⚠️ **注意**：在 IDEA 中配置 MCP 服务时，为了确保命令能够被正确识别和执行，需要将 `npx` 改成 `npx.cmd`，避免因扩展名缺失导致的启动失败。

**启动类：**

```java
@SpringBootApplication
public class McpClientDemo {
    public static void main(String[] args) {
        SpringApplication.run(McpClientDemo.class, args);
    }
}
```

**Controller：**

```java
@RestController
@RequestMapping("/chat")
public class ChatController {
    
    private final ChatClient chatClient;

    public ChatController(DashScopeChatModel chatModel, 
                         ToolCallbackProvider toolCallbackProvider) {
        this.chatClient = ChatClient.builder(chatModel)
                .defaultToolCallbacks(toolCallbackProvider)
                .build();
    }

    @RequestMapping("/call")
    public String call(String prompt) {
        return chatClient.prompt()
                .user(prompt)
                .call()
                .content();
    }
}
```

**关键点：**

- 注入 `ToolCallbackProvider`，它会自动从配置的 MCP Server 中获取工具
- 通过 `.defaultToolCallbacks(toolCallbackProvider)` 将工具添加到 ChatClient

**测试：**

```
http://127.0.0.1:8080/chat/call?prompt=今天西安的天气怎么样
```

**效果对比：**

- **无工具时**：抱歉，我无法获取实时天气信息。建议你通过天气预报网站查询。
- **添加工具后**：返回详细的实时天气、未来几天天气趋势、生活指数建议等。

---

## 五、自定义 MCP Server

在 MCP 社区中，开发者可以发现大量由社区成员贡献的 MCP 服务，也可以基于自身需求，创建和发布自己的 MCP 服务。

### 5.1 STDIO 方式

#### 创建项目

**pom.xml 依赖：**

```xml
<dependencies>
    <!-- MCP Server -->
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-starter-mcp-server</artifactId>
    </dependency>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
    </dependency>
</dependencies>
```

#### 定义工具

**UserInfo 实体：**

```java
@Data
@AllArgsConstructor
public class UserInfo {
    private String name;
    private int age;
    private String sex;
    private String address;
}
```

**UserService：**

```java
@Service
public class UserService {

    static Map<String, UserInfo> map = new HashMap<>();
    
    static {
        map.put("zhangsan", new UserInfo("zhangsan", 18, "男", "北京"));
        map.put("lisi", new UserInfo("lisi", 19, "男", "上海"));
        map.put("wangwu", new UserInfo("wangwu", 20, "女", "广州"));
        map.put("zhaoliu", new UserInfo("zhaoliu", 21, "女", "深圳"));
        map.put("sunqi", new UserInfo("sunqi", 22, "男", "西安"));
        map.put("zhouba", new UserInfo("zhouba", 23, "女", "天津"));
    }

    @Tool(description = "根据用户的姓名，获取用户信息")
    public String getUserInfo(String username) {
        if (map.containsKey(username)) {
            return map.get(username).toString();
        }
        return "未查询到用户信息";
    }
}
```

#### 暴露工具

```java
@Configuration
public class ToolConfig {
    
    @Bean
    public ToolCallbackProvider getUserInfo(UserService userService) {
        return MethodToolCallbackProvider.builder()
                .toolObjects(userService)
                .build();
    }
}
```

#### 配置文件

```yaml
spring:
  ai:
    mcp:
      server:
        name: user-info
        version: 0.0.1
  main:
    web-application-type: none
    banner-mode: off
```

#### 打包

```bash
mvn package
```

确认 `target/` 目录下生成了 jar 包则成功。

### 5.2 客户端调用

#### Cursor 调用

在 `mcp.json` 中配置：

```json
{
  "mcpServers": {
    "user-info": {
      "command": "java",
      "args": [
        "-Dspring.ai.mcp.server.stdio=true",
        "-Dlogging.pattern.console=",
        "-jar",
        "D:\\path\\to\\mcp-stdio-server-demo-1.0-SNAPSHOT.jar"
      ]
    }
  }
}
```

**测试：** "查询 zhangsan 的用户信息"

**返回：**

```
UserInfo(name=zhangsan, age=18, sex=男, address=北京)
```

#### Spring AI 接入

1. 在 `mcp-servers-config.json` 文件中配置 MCP Server（同上）
2. 添加工具到 ChatClient（同上）
3. 测试接口：

```
http://127.0.0.1:8080/chat/call?prompt=查询用户zhangsan的信息
```

**返回：** 用户 zhangsan 的信息如下：姓名：zhangsan，年龄：18岁，性别：男，地址：北京

### 5.3 SSE 方式

SSE 的实现方式和 STDIO 有一些配置不同。

#### 创建项目

复制 `mcp-stdio-server-demo`，修改名称为 `mcp-sse-server-demo`。

**pom.xml 依赖：**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-server-webmvc</artifactId>
</dependency>
```

或者使用 WebFlux：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-server-webflux</artifactId>
</dependency>
```

> ⚠️ **注意**：如果用户在使用 `spring-boot-starter-web` 构建的项目中添加 `spring-ai-starter-mcp-server-webflux`，就会导致 MCP 端点（例如 `/sse`）无法正常工作。这是因为项目中同时存在 `DispatcherServlet` 和 `DispatcherHandler`，Spring Boot 默认优先考虑前者。可以通过设置 `spring.main.web-application-type=reactive` 来解决。

#### 配置文件

```yaml
server:
  port: 8088
spring:
  ai:
    mcp:
      server:
        name: user-info
        version: 0.0.1
  main:
    web-application-type: reactive  # 如果使用 WebFlux
```

#### 测试

访问接口：`http://127.0.0.1:8088/sse`

**返回：**

```
event:endpoint
data:/mcp/message?sessionId=13476f36-94ae-456e-bb26-eda6ee5a061f
```

#### 客户端调用

**Spring AI 客户端配置：**

```yaml
spring:
  ai:
    mcp:
      client:
        request-timeout: 60000
        sse:
          connections:
            user-info:
              url: http://127.0.0.1:8088/sse
```

**Cursor 配置：**

```json
{
  "mcpServers": {
    "user-info": {
      "url": "http://127.0.0.1:8088/sse"
    }
  }
}
```

### 5.4 Spring AI MCP Starter 总结

Spring AI 为 MCP 服务器提供了三个启动器：

1. **spring-ai-starter-mcp-server**：基础 starter，适用于 STDIO 方式
2. **spring-ai-starter-mcp-server-webmvc**：适用于 Servlet 栈（Tomcat 等）
3. **spring-ai-starter-mcp-server-webflux**：专为响应式项目设计

---

## 六、MCP 部署策略

MCP 支持多种传输方式，而不同的协议决定了不同的部署策略。

### 6.1 本地部署

**适用场景：** Stdio 传输方式（进程间通信）

**部署方式：**

1. 把 MCP Server 的代码进行打包（如 jar 包）
2. 将 jar 包上传到 MCP Client 能访问的路径
3. 在配置文件中写清楚怎么启动它（如 `java -jar xxx.jar`）
4. 主项目通过标准输入输出（stdio）跟它通信

**优缺点：**

✅ 优点：
- 简单粗暴，适合小项目或 Demo
- 不需要复杂的网络接口
- 不用搞微服务，直接本地跑起来就行

❌ 缺点：
- 如果有 5 个、10 个这样的 MCP 服务，每个都得单独打包、上传、配一遍
- 不够灵活，扩展性差
- 管理起来比较麻烦

**思考：** 为什么不直接在主项目里多写几个工具调用，非要使用 MCP 的方式呢？

### 6.2 远程部署

**适用场景：** SSE、WebFlux SSE 传输方式（基于 SSE 协议的通信）

**部署方式：**

MCP 服务远程部署与部署后端项目的流程是一样的，需要在服务器上部署服务。

**推荐方案：**

作为 Java 开发者，更推荐使用远程部署，将 MCP Server 注册为服务：

- 使用 Nacos、Consul 或 Eureka 将 MCP Server 注册为微服务
- 由 API Gateway 统一暴露接口

**优势：**

✅ 统一管理  
✅ 易于扩展  
✅ 符合微服务架构理念

### 6.3 提交到平台

MCP 服务部署好之后，还可以提交到各种 MCP 开源社区，让其他人也能使用你的 MCP 服务。

**推荐平台：**

- https://mcp.so/
- https://mcpcc.cc/
- https://mcpflow.io/home
- https://www.mcpservers.cn/servers

每个平台的提交规则不同，按各个平台要求就可以。

---

## 七、推荐的 MCP Server

### 7.1 Playwright MCP Server

Playwright MCP Server 是一个基于 Playwright 构建的 Model Context Protocol 服务实现，它作为 AI 模型与浏览器自动化之间的桥梁，使大语言模型能够通过标准化协议直接操作网页内容。

**Playwright 功能：**

- 控制浏览器（Chrome、Firefox、Safari）
- 自动点击、输入、截图、爬网页
- 模拟真实用户操作

**参考：** https://github.com/microsoft/playwright-mcp

#### 安装

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

#### 使用示例

**请求 1：** "打开百度"

LLM 会通过 Playwright 打开网页（执行过程中，会有提示词，进行安装，确认即可）。

**请求 2：** "搜索网易，并打开第一个网站"

执行过程：
1. Fetch Baidu search results for "网易"
2. Extract the first result link
3. Open it in your default browser

### 7.2 Fetch MCP Server

MCP Fetch 是一个网页内容抓取服务器，使大型语言模型能够：

- 从互联网检索网页内容
- 将 HTML 转换为易读的 Markdown 格式
- 分块读取长网页

**参考：** https://github.com/modelcontextprotocol/servers/tree/main/src/fetch

#### 安装

```json
{
  "mcpServers": {
    "fetch": {
      "command": "uvx",
      "args": ["mcp-server-fetch"]
    }
  }
}
```

#### 使用示例

**请求：** "抓取这个网页的内容，并保存为 markdown: https://www.netease.com/?utf=1"

---

## 八、总结

### 核心要点回顾

1. **MCP 的本质**：MCP 是 Tool Calling 的"标准化运行时"，提供统一、可扩展、跨平台的连接基础设施。

2. **三层架构**：
   - Client/Server：谁发起请求？谁处理任务？
   - Session：管理会话生命周期
   - Transport：消息传输方式（Stdio、SSE、WebFlux SSE）

3. **Spring AI 集成**：
   - 通过 `spring-ai-starter-mcp-client` 接入 MCP Server
   - 注入 `ToolCallbackProvider`，自动获取工具
   - 支持 STDIO 和 SSE 两种传输方式

4. **自定义 MCP Server**：
   - 使用 `@Tool` 注解定义工具
   - 通过 `MethodToolCallbackProvider` 暴露工具
   - 可选择 STDIO 或 SSE 方式部署

5. **部署策略**：
   - 本地部署：适合 Demo 和小项目
   - 远程部署：推荐用于生产环境，可注册为微服务
   - 提交到平台：共享给社区

### 学习建议

1. **动手实践**：按照本文的步骤，亲自搭建一个 MCP Client 和 MCP Server
2. **深入理解**：阅读 Spring AI 官方文档和 MCP 协议规范
3. **关注社区**：关注 MCP 社区的最新动态和优秀实践
4. **结合实际**：在自己的项目中尝试引入 MCP，解决实际问题


---

**最后提醒：** MCP 是一个快速发展的领域，本文内容可能随着技术演进而过时。建议定期查阅官方文档和社区最新动态，保持知识的更新。

