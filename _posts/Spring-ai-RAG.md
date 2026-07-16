# Spring AI RAG 实战指南：从零构建检索增强生成系统

## 📖 目录

- [什么是 RAG？](#什么是-rag)
- [RAG 核心工作流程](#rag-核心工作流程)
- [关键技术概念](#关键技术概念)
- [Spring AI RAG 快速入门](#spring-ai-rag-快速入门)
- [ETL 数据处理流水线](#etl-数据处理流水线)
- [向量数据库集成](#向量数据库集成)
- [高级优化：重排序（Re-Ranking）](#高级优化重排序re-ranking)
- [实际应用场景](#实际应用场景)
- [学习心得与最佳实践](#学习心得与最佳实践)

---

## 什么是 RAG？

### 传统 LLM 的局限性

你有没有遇到过这样的情况：向 AI 提问"公司最新的隐私政策是什么"，结果它一本正经地胡编乱造？这就是传统大型语言模型（LLM）的"幻觉"问题——它们依赖训练数据中的知识，但无法获取最新信息以及一些非公开信息。

### RAG 的解决方案

RAG（Retrieval Augmented Generation，检索增强生成）是一种结合信息检索（Retrieval）和文本生成（Generation）的混合架构。

RAG 就像给 AI 装上了"外挂大脑"，让它在回答问题时：
1. 先从外部知识库（如文档、数据库）中检索相关片段
2. 再将这些片段作为上下文输入给模型
3. 基于真实、最新的数据生成答案

这样大幅减少了"幻觉"，同时支持动态知识更新。

### 生动比喻

想象你是个学生参加开卷考试：

- **传统 LLM** 就像闭卷考试——只能靠死记硬背，可能把"秦始皇统一六国"错记成"秦始皇统一七国"
- **RAG** 就像开卷考试——给你发了一本历史书（RAG 的知识库），你先快速翻书找到"秦朝"章节（检索），再根据书里的内容组织答案（生成），确保答案是真实的

RAG 让 AI 从"背书机器"升级为"会查资料的专家"，特别适合需要高准确性的场景（如医疗咨询、法律问答）。

---

## RAG 核心工作流程

RAG 不是魔法，而是一套严谨的流水线，主要包括以下核心步骤：

```mermaid
graph LR
    A[文档加载] --> B[文本分割]
    B --> C[向量化 Embedding]
    C --> D[存储到向量数据库]
    D --> E[用户查询]
    E --> F[语义检索]
    F --> G[增强生成]
    G --> H[返回答案]
```

### 详细流程说明

#### 1. 文档加载（Document Loading）
从各种数据源读取文档，包括：
- PDF、Word、PPT 等非结构化文档
- 数据库记录、API 响应等结构化数据
- 网页内容、Markdown 文件等

#### 2. 文本分割（Splitting）
将长文档切分为指定大小的块（Chunk），避免 AI 记不住长内容。类似把一个大文档按章节进行拆分，方便检索。

#### 3. 存储（Storage）
包含两个关键环节：
- **Embedding（嵌入）**：用 Embedding 模型把每段文本转成一串"数字条形码"（向量），语义相似的内容数字也相似
- **存入向量数据库**：把向量数据存储在智能文件柜（向量数据库）中

#### 4. 检索（Retrieval）
当用户提问时：
- 将问题转换为向量
- 在向量数据库中查找语义相似的文档块
- 基于语义匹配而非关键词搜索

#### 5. 输出（Output）
- 将用户问题 + 检索到的文档块一起提交给 LLM
- LLM 基于问题和检索到的上下文生成更合理的答案

### 生活化示例

RAG 就像给 AI 配了个智能小秘书：

1. **收资料**：公司来了一个小秘书，你扔给她一摞资料（员工报销指南 PDF、客户订单记录数据库、最新产品价目表 Excel）
2. **拆文档**：把长文档分成小纸条（比如每个小纸条 500 字），方便检索
3. **贴码存柜**：
   - 用 Embedding 模型把每张小纸条转成"数字条形码"
   - 把"数字条形码"存在智能文件柜（向量数据库）
4. **智能检索**：问"网约车能报销吗"，小秘书扫问题条形码，弹出匹配纸条（打车报销、发票要求、费用上限等）
5. **生成答案**：把问题 + 检索到的文档块喂给 LLM，生成最终答案

---

## 关键技术概念

### 向量（Vector）

向量是高维空间中的数值数组（如 `[0.2, -1.5, 3.1, ...]`），每个维度代表语义特征。

在人工智能领域，向量常被用来将文本、图像、音频等复杂对象映射到高维空间中的点。语义相似的文本（如"香蕉"和"橘子"）在向量空间中距离更近。

**相似性度量方法：**
- **余弦相似度**：衡量两个向量方向的夹角，值越接近 1 表示越相似
- **欧氏距离**：衡量两点之间的直线距离，距离越小越相似

### Embedding 模型

Embedding 模型就像是一个"文本翻译器"，把文字翻译成数字向量——一串能代表其含义的数字。

这些数字不是随机的，而是经过精心计算，使得语义相近的内容对应的向量也彼此接近。计算机天生擅长处理数字，但不理解文字的含义，Embedding 的核心思想就是将人类世界的符号转换为计算机能够理解的数值形式。

**常用 Embedding 模型：**
- OpenAI 的 text-embedding-ada-002
- 阿里百炼的 text-embedding-v1/v2/v3/v4
- BERT 系列模型

### 向量数据库（Vector Database）

向量数据库是专门用于存储、管理和高效检索高维向量数据的数据库系统。

**核心能力：**
1. **向量化处理**：将原始数据转换为高维向量
2. **相似性度量**：使用余弦相似度、欧氏距离等方法实现"语义搜索"
3. **高效检索**：采用高效的索引算法，大幅提升查询速度

**常见向量数据库：**
- SimpleVectorStore（Spring AI 内置，内存版，适合测试）
- Redis Vector Store
- Pinecone
- Milvus
- Elasticsearch
- PostgreSQL（pgvector 扩展）

---

## Spring AI RAG 快速入门

### 环境准备

#### 1. 创建项目并添加依赖

```xml
<dependencies>
    <!-- Spring Boot Web -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    
    <!-- Spring AI Alibaba DashScope -->
    <dependency>
        <groupId>com.alibaba.cloud.ai</groupId>
        <artifactId>spring-ai-alibaba-starter-dashscope</artifactId>
    </dependency>
    
    <!-- Spring WebFlux（必需） -->
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-webflux</artifactId>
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

#### 2. 配置文件

```yaml
spring:
  ai:
    dashscope:
      api-key: ${DASHSCOPE_API_KEY}
      embedding:
        options:
          model: text-embedding-v4
          dimensions: 1024
```

### 文本向量化测试

```java
@SpringBootTest
public class TextEmbedTest {
    
    @Autowired
    private DashScopeEmbeddingModel embeddingModel;

    @Test
    void testTextEmbed() {
        float[] embedded = embeddingModel.embed("比特就业课");
        System.out.println("向量维度: " + embedded.length);
        System.out.println("向量内容: " + Arrays.toString(embedded));
    }
}
```

**输出示例：**
```
向量维度: 1536
向量内容: [0.16077474, 2.5287435, -1.4514486, ...]
```

### 向量存储与检索

#### 1. 配置 VectorStore

```java
@TestConfiguration
static class TestConfig {
    @Bean
    public VectorStore vectorStore(DashScopeEmbeddingModel embeddingModel) {
        return SimpleVectorStore.builder(embeddingModel).build();
    }
}
```

#### 2. 存储文档

```java
@Test
public void init(@Autowired VectorStore vectorStore) {
    // 创建文档
    Document doc1 = Document.builder()
        .text("2025年夏季奥运会将于巴黎举行，预计吸引全球数百万观众")
        .build();
    
    Document doc2 = Document.builder()
        .text("对比学习框架下多语言BERT模型的语义表示分析")
        .build();
    
    Document doc3 = Document.builder()
        .text("暮色中的老槐树在风中摇曳，枯枝划破绯红的晚霞")
        .build();
    
    Document doc4 = Document.builder()
        .text("基于Transformer的预训练模型在机器翻译中的迁移学习研究")
        .build();
    
    // 存储文档（自动向量化）
    vectorStore.add(Arrays.asList(doc1, doc2, doc3, doc4));
    System.out.println("向量数据库初始化完成");
}
```

#### 3. 相似性检索

```java
@Test
void similaritySearchTest(@Autowired VectorStore vectorStore) {
    // 构建搜索请求
    SearchRequest searchRequest = SearchRequest.builder()
        .query("机器学习")
        .topK(5)
        .similarityThreshold(0.3)
        .build();
    
    // 执行检索
    List<Document> results = vectorStore.similaritySearch(searchRequest);
    
    // 输出结果
    results.forEach(doc -> {
        System.out.println("文本: " + doc.getText());
        System.out.println("相似度: " + doc.getScore());
    });
}
```

### 使用 Advisor 实现 RAG

Spring AI 提供了两种核心 Advisor 来实现 RAG：

#### QuestionAnswerAdvisor（开箱即用）

专为问答场景设计，自动完成检索和增强：

```java
@Test
void chatRagTest(@Autowired VectorStore vectorStore,
                 @Autowired DashScopeChatModel chatModel) {
    
    ChatClient chatClient = ChatClient.builder(chatModel).build();
    
    String message = "奥运会什么时候举行";
    
    String content = chatClient.prompt()
        .advisors(new QuestionAnswerAdvisor(vectorStore))
        .user(message)
        .call()
        .content();
    
    System.out.println(content);
}
```

#### 自定义 Prompt 模板

```java
@Test
void chatRagWithCustomPrompt(@Autowired VectorStore vectorStore,
                             @Autowired DashScopeChatModel chatModel) {
    
    // 自定义提示词模板
    PromptTemplate customPromptTemplate = PromptTemplate.builder()
        .template("""
            <query>
            
            下面是上下文信息：
            ----
            <question_answer_context>
            ----
            
            根据给定的上下文信息，回答问题，并遵循以下规则：
            1. 如果答案不在上下文中，你就说不知道
            2. 回复中避免使用"根据您提供的信息..."之类的语句
            """)
        .build();
    
    ChatClient chatClient = ChatClient.builder(chatModel).build();
    
    QuestionAnswerAdvisor qaAdvisor = QuestionAnswerAdvisor.builder(vectorStore)
        .promptTemplate(customPromptTemplate)
        .build();
    
    String message = "奥运会什么时候举行";
    String content = chatClient.prompt()
        .advisors(qaAdvisor)
        .user(message)
        .call()
        .content();
    
    System.out.println(content);
}
```

---

## ETL 数据处理流水线

ETL（Extract, Transform, Load）是 RAG 系统中数据准备的关键环节，负责将原始文档转化为可以被高效检索的结构化数据。

### ETL 三大阶段

```mermaid
graph TD
    A[Extract 提取] --> B[Transform 转换]
    B --> C[Load 加载]
    
    A1[PDF/Word/PPT] --> A
    A2[数据库/API] --> A
    A3[网页/Markdown] --> A
    
    B1[文本清洗] --> B
    B2[分块处理] --> B
    B3[元数据标注] --> B
    B4[关键词提取] --> B
    B5[摘要生成] --> B
    
    C1[向量数据库] --> C
    C2[对象存储] --> C
```

**餐厅比喻：**
- **Extract**：去菜市场采购新鲜蔬菜（原始数据）
- **Transform**：洗菜、切菜、去皮、焯水（数据清洗、分块、向量化）
- **Load**：把处理好的食材放进厨房备菜区，随时供厨师炒菜使用（存入向量数据库）

### Spring AI ETL API 核心组件

#### 1. Document 数据模型

Document 是 ETL API 的核心数据模型，包含：
- **Content**：主要文本内容
- **Metadata**：元数据（来源、类型、标签等）
- **Media**：可选的多媒体内容（图像、音频、视频）

#### 2. DocumentReader（文档阅读器）

负责从各种原始数据源中提取内容。

**支持的格式：**
- JSON
- Text
- HTML（JSoup）
- Markdown
- PDF（Page/Paragraph）
- Tika（DOCX、PPTX、HTML 等多格式）
- 数据库（MySQL、PostgreSQL 等）

**示例：读取不同格式文档**

```java
// 读取 JSON
@Test
void testJsonReader(@Value("classpath:/file/web.json") Resource resource) {
    JsonReader jsonReader = new JsonReader(resource);
    List<Document> documents = jsonReader.get();
    documents.forEach(doc -> System.out.println(doc.getText()));
}

// 读取文本
@Test
void testTextReader(@Value("classpath:/file/text.txt") Resource resource) {
    TextReader textReader = new TextReader(resource);
    textReader.customMetadata().put("author", "bit");
    List<Document> documents = textReader.get();
    documents.forEach(doc -> System.out.println(doc.getText()));
}

// 读取 HTML
@Test
void testHtmlReader(@Value("classpath:/file/my-page.html") Resource resource) {
    JsoupDocumentReaderConfig config = JsoupDocumentReaderConfig.builder()
        .selector("article p")
        .includeLinkUrls(true)
        .metadataTags(List.of("author", "date"))
        .build();
    
    JsoupDocumentReader reader = new JsoupDocumentReader(resource, config);
    List<Document> documents = reader.get();
    documents.forEach(doc -> System.out.println(doc.getText()));
}

// 读取 Markdown
@Test
void testMarkdownReader(@Value("classpath:/file/code.md") Resource resource) {
    MarkdownDocumentReaderConfig config = MarkdownDocumentReaderConfig.builder()
        .withHorizontalRuleCreateDocument(true)
        .withIncludeCodeBlock(false)
        .build();
    
    MarkdownDocumentReader reader = new MarkdownDocumentReader(resource, config);
    List<Document> documents = reader.get();
    documents.forEach(doc -> System.out.println(doc.getText()));
}

// 读取 PDF
@Test
void testPdfReader() {
    PagePdfDocumentReader pdfReader = new PagePdfDocumentReader(
        "classpath:/file/sample.pdf",
        PdfDocumentReaderConfig.builder()
            .withPageTopMargin(0)
            .withPagesPerDocument(1)
            .build()
    );
    List<Document> documents = pdfReader.get();
    documents.forEach(doc -> System.out.println(doc.getText()));
}

// 通用读取器（Tika）
@Test
void testTikaReader(@Value("classpath:/file/tika.docx") Resource resource) {
    TikaDocumentReader tikaReader = new TikaDocumentReader(resource);
    List<Document> documents = tikaReader.get();
    documents.forEach(doc -> System.out.println(doc.getText()));
}
```

#### 3. DocumentTransformer（文档转换器）

负责对提取的文档进行必要的转换和处理。

**主要转换器：**

##### TokenTextSplitter（文本切分器）

基于 OpenAI 推荐的 CL100K_BASE 分词编码方案，智能地将长文本按 token 数量切分。

```java
@Test
void testTextSplitter(@Value("classpath:/file/rule.txt") Resource resource) {
    // 读取文档
    TextReader reader = new TextReader(resource);
    List<Document> documents = reader.get();
    
    // 创建分块器
    TokenTextSplitter splitter = new TokenTextSplitter(
        800,    // defaultChunkSize: 每块目标 token 数
        350,    // minChunkSizeChars: 每块最少字符数
        5,      // minChunkLengthToEmbed: 最小长度
        10000,  // maxNumChunks: 最大块数
        true    // keepSeparator: 保留分隔符
    );
    
    // 执行分块
    List<Document> chunks = splitter.apply(documents);
    chunks.forEach(chunk -> {
        System.out.println("块内容: " + chunk.getText());
        System.out.println("---");
    });
}
```

**工作原理：**
1. 使用 CL100K_BASE 编码将文本转为 token 列表
2. 根据 `defaultChunkSize` 获取前 N 个 token
3. 找到最后一个句号/问号/感叹号/换行符进行截断
4. 清理格式并检查长度
5. 继续处理剩余部分

**通俗比喻：** 像一个"懂语法的裁缝"，先按 AI 能理解的单位（token）数好长度，然后尽量在句号、问号这些自然停顿的地方下剪刀。

##### KeywordMetadataEnricher（关键词提取器）

利用 ChatModel 分析文档内容，自动生成关键词并添加到元数据中。

```java
@Test
void testKeywordExtractor(@Value("classpath:/file/rule.txt") Resource resource,
                          @Autowired ChatModel chatModel) {
    // 读取并分块
    TextReader reader = new TextReader(resource);
    List<Document> documents = reader.get();
    TokenTextSplitter splitter = new TokenTextSplitter();
    List<Document> chunks = splitter.apply(documents);
    
    // 创建关键词提取器
    KeywordMetadataEnricher enricher = KeywordMetadataEnricher.builder(chatModel)
        .keywordCount(5)
        .build();
    
    // 提取关键词
    List<Document> enrichedDocs = enricher.apply(chunks);
    
    // 查看结果
    enrichedDocs.forEach(doc -> {
        System.out.println("关键词: " + doc.getMetadata().get("excerpt_keywords"));
        System.out.println("内容: " + doc.getText());
        System.out.println("---");
    });
}
```

**自定义提示词模板：**

```java
KeywordMetadataEnricher enricher = KeywordMetadataEnricher.builder(chatModel)
    .keywordsTemplate(new PromptTemplate("""
        根据给定的文本：{context_str}，生成关键字，只允许以下关键字
        [会员宗旨，会员类型，会员注册，积分制度，会员权益，会员行为，会员服务，公告，隐私保护]
        只返回关键字，其他信息不返回
        """))
    .build();
```

##### SummaryMetadataEnricher（摘要生成器）

为每个文档生成摘要信息，支持当前文档、前一个文档、后一个文档的摘要。

```java
@Test
void testSummaryGenerator(@Value("classpath:/file/rule.txt") Resource resource,
                          @Autowired ChatModel chatModel) {
    // 读取并分块
    TextReader reader = new TextReader(resource);
    List<Document> documents = reader.get();
    TokenTextSplitter splitter = new TokenTextSplitter();
    List<Document> chunks = splitter.apply(documents);
    
    // 创建摘要生成器
    SummaryMetadataEnricher enricher = new SummaryMetadataEnricher(
        chatModel,
        List.of(
            SummaryType.PREVIOUS,  // 前一段落摘要
            SummaryType.CURRENT,   // 当前段落摘要
            SummaryType.NEXT       // 下一段落摘要
        )
    );
    
    // 生成摘要
    List<Document> enrichedDocs = enricher.apply(chunks);
    
    // 查看结果
    enrichedDocs.forEach(doc -> {
        System.out.println("元数据: " + doc.getMetadata());
        System.out.println("---");
    });
}
```

**自定义摘要模板：**

```java
String customPrompt = "根据给定的文本：{context_str}，生成文档摘要，限制在50字以内，只返回摘要，其他信息不返回";

SummaryMetadataEnricher enricher = new SummaryMetadataEnricher(
    chatModel,
    List.of(SummaryType.CURRENT),
    customPrompt,
    MetadataMode.NONE
);
```

#### 4. DocumentWriter（文档编写器）

管理 ETL 流程的最后阶段，负责将处理后的文档持久化到目标存储系统。

**FileDocumentWriter（文件写入器）：**

```java
@Test
void testFileWriter(@Value("classpath:/file/rule.txt") Resource resource) {
    TextReader reader = new TextReader(resource);
    List<Document> documents = reader.get();
    
    TokenTextSplitter splitter = new TokenTextSplitter();
    List<Document> chunks = splitter.apply(documents);
    
    // 写入文件
    FileDocumentWriter writer = new FileDocumentWriter(
        "output.txt",   // 文件名
        true,           // 带文档标记
        MetadataMode.ALL, // 包含元数据
        false           // 覆盖模式
    );
    writer.accept(chunks);
}
```

**VectorStore（向量数据库写入）：**

```java
@Autowired
VectorStore vectorStore;

// 存储文档（自动向量化）
vectorStore.add(documents);
```

---

## 向量数据库集成

### SimpleVectorStore（内存版）

Spring AI 内置的内存版向量数据库，无需外部依赖，适合本地测试和快速原型开发。

**优点：**
- 开箱即用，零配置
- 适合学习和测试
- 无需安装额外服务

**缺点：**
- 数据存储在内存中，重启丢失
- 不适合生产环境

### Redis Vector Store

Redis 通过 RedisSearch 扩展支持向量存储和相似性搜索。

#### 环境准备

1. **启动 Redis（Docker）**

```bash
docker run -d --name redis-stack -p 6379:6379 -p 8001:8001 redis/redis-stack:latest
```

2. **添加依赖**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-redis</artifactId>
</dependency>
```

3. **配置文件**

```yaml
spring:
  ai:
    vectorstore:
      redis:
        initialize-schema: true
        index-name: spring-ai-index
        prefix: "embedding:"
  data:
    redis:
      url: redis://localhost:6379
```

4. **使用示例**

```java
@Autowired
VectorStore vectorStore;

@Test
void testRedisVectorStore() {
    // 存储文档
    List<Document> documents = List.of(
        new Document("Spring AI 很强大! 支持多种向量数据库",
            Map.of("category", "tech", "year", 2024)),
        new Document("北京是中国的首都，历史悠久",
            Map.of("category", "geo", "year", 2023)),
        new Document("人工智能正在改变世界",
            Map.of("category", "ai", "year", 2024))
    );
    vectorStore.add(documents);
    
    // 检索
    List<Document> result = vectorStore.similaritySearch(
        SearchRequest.builder()
            .query("机器学习")
            .topK(2)
            .similarityThreshold(0.5)
            .build()
    );
    
    result.forEach(doc -> {
        System.out.println("文本: " + doc.getText());
        System.out.println("相似度: " + doc.getScore());
    });
}
```

### Pinecone Vector Store

Pinecone 是全托管的生产级向量数据库服务，适用于高维向量数据的高效存储、索引与查询。

#### 环境准备

1. **注册 Pinecone 账号**
   - 访问 https://www.pinecone.io/
   - 选择个人免费版
   - 获取 API Key

2. **创建索引**
   - 在 Pinecone 控制台创建索引
   - 设置维度（需与 Embedding 模型输出维度一致）

3. **添加依赖**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-pinecone</artifactId>
</dependency>
```

4. **配置文件**

```yaml
spring:
  ai:
    dashscope:
      api-key: ${DASHSCOPE_API_KEY}
      embedding:
        options:
          model: text-embedding-v4
    vectorstore:
      pinecone:
        api-key: ${PINECONE_API_KEY}
        index-name: pinecone-index
```

5. **使用示例**

```java
@Autowired
VectorStore vectorStore;

@Test
void testPineconeVectorStore() {
    List<Document> documents = List.of(
        new Document("Spring AI 很强大！支持多种向量数据库",
            Map.of("category", "tech", "year", 2024)),
        new Document("北京是中国的首都，历史悠久",
            Map.of("category", "geo", "year", 2023)),
        new Document("人工智能正在改变世界",
            Map.of("category", "ai", "year", 2024))
    );
    
    vectorStore.add(documents);
    
    List<Document> result = vectorStore.similaritySearch(
        SearchRequest.builder()
            .query("机器学习")
            .topK(2)
            .build()
    );
    
    result.forEach(doc -> {
        System.out.println("文本: " + doc.getText());
        System.out.println("相似度: " + doc.getScore());
    });
}
```

---

## 高级优化：重排序（Re-Ranking）

### 为什么需要重排序？

在当前 RAG 架构中，向量数据库基于余弦相似度进行检索，但存在一个问题：

**最相似的向量 ≠ 最相关的答案**

**示例：**
- 查询："如何申请产假"
- 文档A："员工请病假需提交医院证明。"
- 文档B："女职工享有188天带薪产假及哺乳时间。"

从词向量角度看，"请假"、"申请"、"病假"、"产假"可能处于相近空间区域，系统或许会误判文档A更相关；但从真实需求出发，文档B显然更具回答价值。

### 重排序工作流程

```mermaid
graph LR
    A[用户查询] --> B[粗排: 向量检索 top-50]
    B --> C[精排: Re-Rank 模型打分]
    C --> D[重新排序取 top-k]
    D --> E[注入 Prompt]
    E --> F[LLM 生成答案]
```

1. **粗排阶段（Retrieve）**：使用向量数据库进行快速 ANN 搜索，召回一批候选文档（如 top-50）
2. **精排阶段（Rerank）**：调用更精细的排序模型（如 Cross-Encoder 类重排序模型），计算每个文档与原始查询之间的细粒度语义匹配分数
3. **重新排序**：根据重排序后的得分重新排列文档顺序，选取 top-k 高质量上下文
4. **生成答案**：将优化后的上下文注入 Prompt，交由 LLM 生成最终回答

### Spring AI 实现

Spring AI 提供了开箱即用的 `RetrievalRerankAdvisor` 组件。

#### 1. 添加依赖

```xml
<dependency>
    <groupId>com.alibaba.cloud.ai</groupId>
    <artifactId>spring-ai-alibaba-starter-dashscope</artifactId>
</dependency>
```

#### 2. 配置 Re-Rank 模型

```yaml
spring:
  ai:
    dashscope:
      api-key: ${DASHSCOPE_API_KEY}
      rerank:
        options:
          model: gte-rerank
```

#### 3. 使用 RetrievalRerankAdvisor

```java
@SpringBootTest
public class TestRerank {
    
    @TestConfiguration
    static class TestConfig {
        @Bean
        public VectorStore vectorStore(DashScopeEmbeddingModel embeddingModel) {
            return SimpleVectorStore.builder(embeddingModel).build();
        }
    }
    
    @Autowired
    VectorStore vectorStore;
    
    @Autowired
    DashScopeChatModel chatModel;
    
    @Autowired
    DashScopeRerankModel rerankModel;
    
    @BeforeEach
    public void init(@Value("classpath:file/rule.txt") Resource resource) {
        // 读取文档
        TextReader textReader = new TextReader(resource);
        textReader.customMetadata().put("filename", resource.getFilename());
        List<Document> documents = textReader.read();
        
        // 分块
        TokenTextSplitter splitter = new TokenTextSplitter(200, 10, 5, 10000, true);
        List<Document> chunks = splitter.apply(documents);
        
        // 存储
        vectorStore.add(chunks);
    }
    
    @Test
    public void testRerank() {
        ChatClient chatClient = ChatClient.builder(chatModel).build();
        
        // 创建重排序 Advisor
        RetrievalRerankAdvisor rerankAdvisor = new RetrievalRerankAdvisor(
            vectorStore,
            rerankModel,
            SearchRequest.builder().topK(200).build()
        );
        
        // 使用重排序进行问答
        String content = chatClient.prompt()
            .user("金卡会员折扣")
            .advisors(rerankAdvisor)
            .call()
            .content();
        
        System.out.println(content);
    }
}
```

#### 4. 观察重排序效果

可以通过 Debug 观察 `RetrievalRerankAdvisor` 中精排前后 Document 的顺序变化：

```java
public class RetrievalRerankAdvisor implements BaseAdvisor {
    @Override
    public ChatClientRequest before(ChatClientRequest request, AdvisorChain advisorChain) {
        // 向量数据库搜索（粗排）
        List<Document> documents = this.vectorStore.similaritySearch(searchRequestToUse);
        context.put(RETRIEVED_DOCUMENTS, documents);
        
        // 重排序（精排）
        documents = doRerank(request, documents);
        
        // ... 后续处理
    }
}
```

**注意：** Embedding 模型效果越差，重排序的效果越明显。

---

## 实际应用场景

RAG 不是取代 LLM，而是给它装上"知识雷达"。当答案需要基于特定文档（如企业内容文档、非公开文档）时，RAG 会让 AI 准确率明显提升。

### 1. 智能客服

**场景描述：** 实时关联企业产品文档、用户手册、历史工单等，让客服回答自动匹配最新产品信息。

**技术实现：**
- 将产品文档、FAQ、用户手册导入 RAG 知识库
- 用户提问时，自动检索相关文档
- LLM 基于检索结果生成准确回答
- 支持实时更新知识库，无需重新训练模型

**优势：**
- 回答基于最新产品信息
- 减少人工客服工作量
- 提高客户满意度

### 2. 企业知识库

**场景描述：** 将公司 Wiki、SOP 文档、会议纪要等文档导入 RAG 知识库，员工快速检索获得精准答案。

**技术实现：**
- 使用 TikaDocumentReader 读取多种格式文档（PDF、Word、PPT）
- 使用 TokenTextSplitter 智能分块
- 使用 KeywordMetadataEnricher 自动打标签
- 存储到向量数据库（Redis/Pinecone）
- 员工通过自然语言提问，快速找到所需信息

**优势：**
- 打破信息孤岛
- 提高知识检索效率
- 降低培训成本

### 3. 法律咨询服务

**场景描述：** 构建法律条文 + 历史判例知识库，让 AI 当"临时律师"。

**技术实现：**
- 收集法律条文、司法解释、历史判例
- 使用 SummaryMetadataEnricher 生成案例摘要
- 建立法律知识图谱
- 提供法律咨询、合同审查等服务

**优势：**
- 快速检索相关法律条文
- 参考类似判例
- 降低法律服务门槛

### 4. 医疗健康咨询

**场景描述：** 基于医学文献、诊疗指南构建知识库，辅助医生诊断。

**技术实现：**
- 导入医学文献、诊疗指南、药品说明书
- 使用重排序提高检索准确性
- 提供症状分析、用药建议等

**注意：** 医疗场景需要严格的质量控制和人工审核。

### 5. 教育辅导系统

**场景描述：** 基于教材、题库构建知识库，提供个性化学习辅导。

**技术实现：**
- 导入教材、习题、解析
- 根据学生问题检索相关知识点的讲解
- 提供举一反三的练习题

**优势：**
- 个性化学习路径
- 即时答疑解惑
- 提高学习效率

---

## 学习心得与最佳实践

### 学习心得

通过一个月的学习，我对 RAG 技术有了深入的理解：

1. **RAG 解决了 LLM 的核心痛点**：幻觉问题和知识时效性问题
2. **ETL 是 RAG 的基础**：高质量的 ETL  pipeline 决定了 RAG 系统的上限
3. **向量数据库是关键基础设施**：选择合适的向量数据库对性能和成本影响巨大
4. **重排序显著提升质量**：在高精度要求的场景中，重排序几乎是必选项
5. **Spring AI 降低了开发门槛**：统一的 API 抽象让开发者可以专注于业务逻辑

### 最佳实践

#### 1. 文档处理

- **合理分块**：根据文档类型和内容特点调整 chunk size
  - 技术文档：500-800 tokens
  - 对话数据：200-400 tokens
  - 法律法规：800-1200 tokens
- **保留上下文**：启用 `keepSeparator` 保持段落完整性
- **添加元数据**：为每个 chunk 添加来源、页码、章节等信息，便于溯源

#### 2. Embedding 模型选择

- **中文场景**：优先选择阿里百炼 text-embedding-v4 或 v3
- **英文场景**：OpenAI text-embedding-ada-002 或 text-embedding-3-large
- **多维度权衡**：考虑维度、成本、延迟、准确率等因素

#### 3. 向量数据库选型

| 数据库 | 适用场景 | 优点 | 缺点 |
|--------|---------|------|------|
| SimpleVectorStore | 学习测试 | 零配置、开箱即用 | 内存存储、不支持生产 |
| Redis | 中小规模应用 | 高性能、熟悉度高 | 需要运维 |
| Pinecone | 生产环境 | 全托管、易扩展 | 成本较高、需科学上网 |
| Milvus | 大规模应用 | 功能强大、开源 | 部署复杂 |
| PostgreSQL | 已有 PG 集群 | 无需新增组件 | 性能相对较弱 |

#### 4. 检索优化

- **调整 topK**：根据场景平衡召回率和精确率
- **设置相似度阈值**：过滤低相关性文档
- **使用混合检索**：结合关键词搜索和向量检索
- **启用重排序**：高精度场景必选

#### 5. Prompt 工程

- **自定义模板**：根据业务需求定制 Prompt 模板
- **明确指令**：告诉 LLM 如何处理检索到的上下文
- **处理无答案情况**：明确要求 LLM 在找不到答案时如实告知
- **避免泄露**：防止 Prompt 注入攻击

#### 6. 性能优化

- **批量处理**：使用 Batch API 降低 Embedding 成本
- **缓存机制**：对常见问题和检索结果进行缓存
- **异步处理**：ETL 过程采用异步方式，避免阻塞主线程
- **监控告警**：监控检索延迟、准确率等关键指标

### 常见陷阱

1. **分块过大**：导致单个 chunk 包含过多无关信息，降低检索精度
2. **分块过小**：丢失上下文，导致 LLM 无法理解完整语义
3. **忽略元数据**：无法追溯答案来源，难以验证准确性
4. **未做重排序**：在复杂查询场景下，检索结果质量不佳
5. **过度依赖 RAG**：简单问题直接让 LLM 回答更快更准确

### 未来展望

RAG 技术仍在快速发展，未来可能的方向：

1. **GraphRAG**：结合知识图谱，提升推理能力
2. **Multi-modal RAG**：支持图像、音频、视频等多模态检索
3. **Agentic RAG**：引入 Agent 机制，实现多轮检索和推理
4. **自适应检索**：根据问题复杂度动态调整检索策略
5. **端到端优化**：联合优化 Embedding、检索、生成各环节

---

## 总结

RAG 技术为 LLM 应用带来了革命性的变化，它让 AI 从"闭门造车"走向"博采众长"。通过 Spring AI 框架，我们可以快速构建高质量的 RAG 系统，将企业的私有知识转化为 AI 的能力。

**核心要点回顾：**

✅ RAG = 检索 + 生成，解决 LLM 幻觉和知识时效问题  
✅ ETL 是 RAG 的基础，决定系统上限  
✅ 向量数据库是核心基础设施，选型需谨慎  
✅ 重排序显著提升检索质量，高精度场景必备  
✅ Spring AI 提供统一 API，降低开发门槛  
