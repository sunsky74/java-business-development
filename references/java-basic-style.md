# Java 基础风格参考

## 日常编码

- 只改完成当前任务必须修改的代码。
- 优先复用项目已有工具类、公共组件和异常体系。
- 不主动引入新框架、新依赖、新架构层。
- 不做无关格式化、导入排序、命名修正或顺手优化。
- 不为了未来可能变化提前抽象。
- 一个方法只处理一个层级的事情。
- 优先使用卫语句减少嵌套。
- 前置分支已经 `return` 或 `throw` 时，不写无意义的 `else`。
- 复杂流程拆成私有方法，私有方法名必须表达业务意图。

## 常量与相等比较

- 禁止在代码中直接使用字面量或魔法值。
- 固定值必须先命名为有明确业务含义的常量，再使用该常量。
- 公共常量使用 `public static final`。
- 比较相等或调用 `equals` 方法时，必须使用常量或已知非空值调用 `equals`。

推荐：

```java
if (!FileStatus.ACTIVE.getCode().equals(fileObject.getStatus())) {
    throw FileBusinessError.FILE_STATUS_INVALID.toBusinessException();
}
```

禁止：

```java
if (fileObject.getStatus().equals(1)) {
    return;
}
```

## 包结构与职责

- `model`：通用模型、领域对象、值对象。
- `domain`：业务计算、解析、状态判定。
- `service`：业务能力、业务流程编排。
- `repository`：数据读写抽象，不写复杂业务判断。
- `converter`：不同对象模型之间的集中转换。
- `constants`：常量、枚举等稳定业务值。
- `exception`：业务异常、错误码、异常转换。
- `support`：围绕明确业务主题的辅助能力。
- `infrastructure`：外部系统、第三方能力、SDK 适配。
- `config`：配置对象、默认值、开关定义。

新增类必须放在职责最准确的包中。不要把业务逻辑塞进模型对象、数据读写对象或工具类。

## 命名

- 业务服务：`XxxService`。
- 领域对象：业务名词，例如 `FileObject`。
- 请求对象：`XxxRequest`。
- 结果对象：`XxxResult`。
- 转换器：`XxxConverter`。
- 仓储抽象：`XxxRepository`。
- 枚举：业务名词，例如 `FileStatus`。
- 业务错误枚举：`XxxBusinessError` 或模块已有风格。
- 工具类：`XxxUtils` 或 `XxxHelper`，职责必须明确。

方法命名：

- 查询单个对象：`getXxx`、`findXxx`、`requireXxx`。
- 查询集合：`listXxx`、`findXxxList`。
- 创建、更新、删除：`create`、`update`、`delete`。
- 状态转换：`enable`、`disable`、`publish`、`archive`。
- 校验：`validateXxx`。
- 构建：`buildXxx`。
- 解析：`parseXxx`、`resolveXxx`。

变量命名：

- 不使用 `data`、`info`、`obj`、`temp` 表示长期存在的业务变量。
- 集合变量使用复数或表达内容的名称。
- 布尔字段表达肯定含义，例如 `enabled`、`deleted`、`previewSupported`。

## 注释

- 注释解释意图、边界、顺序依赖或失败策略，不逐行翻译代码。
- 新增复杂方法体超过 5 行时，在关键业务步骤前写简短中文注释。
- 修改旧文件时，注释语言保持同文件风格。
- 禁止留下空泛 `TODO`、`FIXME`。
- 必须延期时写清原因、影响和触发条件。

## 日志

- 日志必须服务排查问题，不制造噪音。
- 跨系统调用失败、外部资源操作失败、异步/定时/批处理单条失败、关键写操作失败或重试必须记录日志。
- 日志必须包含关键业务标识，例如 `fileId`、`recordNo`、`taskNo`、`providerType`。
- 异常日志必须带异常对象。
- 异常日志输出必须使用中文。
- 不打印密钥、连接串、内部路径、第三方原始敏感信息。

推荐：

```java
log.error("文件读取失败，fileId={}, providerType={}", fileId, providerType, ex);
```

## 异常

- 业务异常必须有明确错误码和明确错误消息。
- 业务系统通过继承 `IError` 顶级接口派生 `BusinessError` 枚举。
- 业务代码使用 `IError.toBusinessException()` 派生 `BusinessException`。
- 禁止新增只有消息、没有明确错误码的业务异常。
- 禁止多个不同业务失败复用无法区分场景的通用错误码。
- 包装底层异常时保留 cause。
- 禁止捕获 `Exception` 后只打印日志不处理。

## 空值与默认值

- 空值处理必须在入口收敛。
- 字符串判空沿用当前模块已有工具。
- 对象判空可使用 `obj == null` 或 `Objects.isNull()`，同文件已有写法优先。
- 集合入参允许为 `null` 时，在入口转为安全默认值或显式返回。
- 返回空集合时返回 `List.of()`、`Map.of()` 或空集合对象，不返回 `null`。
- `Optional` 不用于普通模型字段，也不作为公开方法入参。

## 业务流程

推荐顺序：

1. 入参收敛和基础校验。
2. 查询或加载必要业务对象。
3. 校验业务对象状态。
4. 执行业务计算或外部适配。
5. 持久化状态变化或生成结果。
6. 转换并返回结果。

状态流转必须先校验当前状态，再修改目标状态。失败时抛出业务语义明确的异常，不静默吞掉。

## 设计模式与抽象

允许在真实复杂度存在时使用：

- 策略模式：多个 provider/channel/storage 实现。
- 注册表模式：按业务编码选择实现。
- 适配器模式：隔离第三方 SDK。
- 转换器模式：集中处理对象转换。
- 模板方法：流程稳定但局部步骤可变化。
- 领域服务：纯业务计算、状态判定、解析规则。

禁止为未来可能变化提前设计层级。禁止新增职责模糊的 `CommonUtils`、`BusinessUtils`、`DataUtils`。

## 测试与验证

- 测试贴近改动风险。
- 优先补纯业务计算、业务流程、对象转换、外部适配、异常分支测试。
- 测试名表达行为。
- 断言必须具体，不只判断非空。
- 一个测试只验证一个核心行为。
- 异常测试必须断言异常类型，必要时断言消息和错误码。
- 交付前说明已验证和未验证内容。
