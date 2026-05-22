# Spring 业务开发参考

## 前置确认

写 Spring 业务代码前，先确认：

- 主业务动作是什么。
- 主表或聚合根是什么。
- 相关表有哪些，关系是什么。
- 这是一个原子业务命令，还是多个独立资源接口。
- 请求参数、字段含义和响应结构。
- 必填校验、格式校验、重复校验、存在性校验。
- 状态流转和失败场景。
- 事务边界和参与事务的写操作。
- 是否涉及外部系统、文件、消息、通知、缓存。
- 是否需要补充数据库、API、业务流程设计文档。

涉及 CRUD 业务时，按项目约定在以下目录保存设计产物：

- `docs/developing-business-design/plan/database/`
- `docs/developing-business-design/plan/api/`
- `docs/developing-business-design/plan/business/`

## 技术基线

- Java 17。
- Spring Boot Web。
- MyBatis-Plus。
- `common-core`、`common-mybatis`、`common-swagger`、`common-redis`。
- Lombok。
- MapStruct。
- Hutool `StrUtil`、Apache `StringUtils` 或项目已有工具。
- Hutool `LocalDateTimeUtil`、`DatePattern` 或项目已有日期工具。
- JUnit 5、AssertJ、Mockito。

## 模块与包结构

- `api` 模块放对外契约：`api`、`dto`、`vo`、`enums`、`constants`。
- `biz` 模块放业务实现：`controller`、`service`、`service.impl`、`mapper`、`entity`、`converter`、`config`、`domain`、`infrastructure`、`support`、`job`、`exception`。

职责：

- `controller`：HTTP 协议适配、参数接收、响应包装、调用 Service。
- `controller.api`：实现 `api` 模块定义的远程接口。
- `service`：定义业务能力。
- `service.impl`：业务编排、事务和规则校验。
- `mapper`：数据访问，不放业务判断。
- `entity`：数据库表结构映射。
- `dto`：请求入参或内部传输对象。
- `vo`：接口响应对象。
- `converter`：Entity、DTO、VO 集中转换。
- `domain`：领域计算、解析、状态判定。
- `infrastructure`：外部系统或第三方能力适配。

## Controller

Controller 必须保持薄层：

- 只接收参数、调用 Service、包装响应。
- 普通 JSON 接口返回 `R.ok(...)` 或 `R.ok()`。
- 下载、预览等流式接口可以直接写 `HttpServletResponse` 或返回 `ResponseEntity<Resource>`。
- 每个接口应使用 `@Operation(summary = "...")`。
- 每个接口应使用 `@Valid` 校验接口入参。
- Controller 不写数据库查询、不组装复杂对象、不决定事务边界。

路由：

- 路径使用稳定业务名词。
- 管理接口可以按资源建模，例如 `/file/{fileId}/rename`。
- 远程 API 路径必须与 `api` 模块接口保持一致。
- 当 `api` 与 `controller` 功能重叠时，业务入口可以相同，但必须同时保留两者入口。

校验：

- 协议级必填、格式校验可放在 Controller 或 DTO。
- 数据库状态、业务状态、权限语义、跨字段关系校验必须放在 Service。

## API 契约

- `api` 模块是对外契约，修改必须谨慎。
- 禁止随意删除字段、改字段名、改枚举值、改路径。
- 新增字段必须考虑旧调用方兼容性。
- DTO 和 VO 字段必须有 `@Schema` 描述。
- Feign 或远程接口方法必须与实现 Controller 路径、HTTP 方法、入参注解保持一致。
- 契约变化必须补充或调整 contract test。

## Service 与事务

Service 是业务规则和事务边界的主要位置。

顺序：

1. 入参收敛和基础校验。
2. 查询并校验业务对象。
3. 执行业务计算或外部适配。
4. 持久化状态变化。
5. 转换并返回结果。

写操作：

- 多表写入、状态流转、对象存储与数据库组合操作使用 `@Transactional(rollbackFor = Exception.class)`。
- 状态流转必须先校验当前状态，再修改目标状态。
- 外部资源写入和数据库写入顺序必须有明确理由。
- 失败时抛出业务语义明确的异常。
- 新增关键写操作时，Service 层记录关键业务路径或失败原因。

## MyBatis-Plus

- 查询使用 `Wrappers.lambdaQuery()` 或 `LambdaQueryWrapper<T>`。
- 更新使用 `Wrappers.lambdaUpdate()`。
- 条件查询使用带布尔条件的 `.eq(...)`、`.like(...)`、`.ge(...)`、`.le(...)`。
- 分页查询使用 `Page<?>` 或模块已有 DTO 的 `toPage()`。
- 分页结果可以使用 `.convert(converter::toPageVO)`。

Service 层：

- 实体 Service 接口必须继承 `IService<Entity>`。
- 实体 Service 实现必须继承 `ServiceImpl<EntityMapper, Entity>` 并实现对应 Service 接口。
- `service.impl` 访问其他实体数据时，优先注入其他实体 Service 接口。
- 不要习惯性直接注入另一个实体 Mapper，除非有明确非例行原因。

禁止：

- 在 Service 中拼接不受控 SQL。
- 把复杂 SQL 字符串散落在业务代码里。
- 无条件使用 `.last(...)`。
- 绕过逻辑删除、状态字段、租户或权限条件。

## Entity、DTO、VO 与枚举

Entity：

- 使用 `@TableName` 标识表名。
- 主键按现有项目使用 `@TableId(type = IdType.ASSIGN_ID)`。
- 公共审计字段优先继承 `BaseEntity`。
- 字段使用 `@Schema(description = "...")`。
- 逻辑删除字段使用项目已有 MyBatis-Plus 写法。
- Entity 不直接作为接口响应对象暴露。

DTO：

- 只表达请求需要的字段。
- 分页 DTO 可以继承 `PageQuery` 并提供 `toPage()`，但不能包含业务查询逻辑。
- Controller 入参命名使用 `dto` 或表达具体语义的名称。

VO：

- 只表达响应字段。
- 派生字段优先在 converter 中集中生成。
- 不塞入内部存储密钥、临时凭证、数据库内部状态或敏感字段。

枚举：

- 必须有明确 `code` 和 `description` 字段。
- 数据库存储枚举时优先存储 `getCode()`。
- 解析外部传入枚举值时集中处理默认值和错误提示。

## 对象转换

- Entity、DTO、VO 转换优先集中在 MapStruct Mapper。
- 转换器使用 `@Mapper`。
- 字段名不一致时使用 `@Mapping` 显式声明。
- 默认值、忽略字段、派生字段必须写在 converter 中。
- 禁止在多个 Service 中复制同一套 Entity 到 VO 的赋值代码。

## 依赖注入

Spring Bean 优先使用项目现有 Setter 注入风格：

```java
@Setter(onMethod_ = {@Autowired})
private FileObjectService fileObjectService;
```

不要默认改成构造器注入；保持项目局部一致性。

## 异常

- 业务异常必须使用带明确错误码和明确错误消息的 `BusinessException`。
- 每个业务系统按业务边界定义 `BusinessError` 枚举并实现 `IError`。
- 业务代码通过 `IError.toBusinessException()` 派生 `BusinessException`。
- 禁止只使用 `new BusinessException("...")` 或默认 `CommonConstants.FAIL`。
- Service 层把底层异常转换为带明确错误码和错误消息的业务异常。
- 禁止把 SDK 原始错误、密钥、连接串、对象存储内部路径暴露给接口调用方。

## 日志

- 使用 Lombok `@Slf4j`。
- 跨系统调用失败、外部资源操作失败、异步/定时/批处理单条失败、关键写操作失败或重试必须记录日志。
- 日志包含关键业务标识。
- 异常日志必须带异常对象。
- 异常日志输出必须使用中文。
- 成功日志使用 `debug` 或模块已有习惯，避免高频 `info`。

## 异步与任务

- 禁止新增 `@Async`。
- 确实需要异步时，使用 `CompletableFuture` 配合明确指定的线程池。
- 线程池必须有业务命名和容量约束。
- 每个 `CompletableFuture` 必须通过 `exceptionally()` 或等价方式处理异常。
- 定时任务和批处理必须保证单条失败不影响其他记录。

## 配置与外部适配

- 配置类使用 `@ConfigurationProperties` 或模块已有方式。
- 配置有明确前缀。
- 字段命名表达业务含义。
- 默认值必须安全。
- 密钥、endpoint、bucket、provider 编码不得硬编码。
- 多 provider 配置应通过 Map 或列表表达。
- 配置读取失败时必须给出明确错误。

外部适配：

- 先定义稳定接口，例如 `StorageProvider`、`MessageChannelSender`。
- 具体厂商或渠道放在独立实现类。
- 根据业务编码选择实现。
- 历史数据中的 provider 或 channel 编码必须优先使用。
- 不向上泄露 SDK 对象。
- 把 SDK 异常转换为模块内异常或业务异常。
- 不在适配器中写 Controller 响应逻辑。

## 测试

- 纯 domain 逻辑测试覆盖状态计算、模板占位符解析等。
- Service 单元测试使用 Mockito mock Mapper、Provider、下游 Service。
- Converter 测试覆盖字段映射、默认值、派生字段。
- Controller 或 API contract test 覆盖公开接口契约。
- 外部适配器测试使用本地 mock 或 fake，不依赖真实云资源。
- 异常测试断言异常类型，必要时断言消息和错误码。
