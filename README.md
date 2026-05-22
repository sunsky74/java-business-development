# Java Business Development

## 用途

这个 skill 用于 Java 与 Spring 业务代码的实现、修改、评审和规划，覆盖日常编码风格、命名、常量、异常、日志、测试、Spring Boot API、MyBatis-Plus、DTO/VO/Entity 转换、事务和业务流程组织。

适用场景：

- 编写或修改 Java 业务代码。
- 评审 Java 或 Spring Boot 业务实现。
- 约束代码风格、异常码、日志、常量和测试写法。
- 处理 Controller、Service、Mapper、Converter、DTO/VO/Entity 等常见业务分层。

## 如何使用

在 Codex 中可以这样调用：

```text
Use $java-business-development to implement or review Java business code.
```

使用时会先读取 `SKILL.md`。如果只是 Java 基础编码、命名、异常、日志、测试规则，按需读取：

```text
references/java-basic-style.md
```

如果涉及 Spring Boot 业务接口、CRUD、Controller、Service、事务、MyBatis-Plus 或 API 契约，按需读取：

```text
references/spring-business-development.md
```

## 目录结构

```text
java-business-development/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── java-basic-style.md
    └── spring-business-development.md
```
