# AI Harness Engineering Guidelines

## 🎯 核心原则

在编写任何代码前，你必须先阅读并遵循以下文档：

1. **业务理解**: `.ai-harness/01-business/` - 业务术语、页面说明、流程定义
2. **架构设计**: `.ai-harness/02-architecture/` - API 契约、架构图、数据模型
3. **开发规范**: `.ai-harness/03-standards/` - 代码风格、测试规则、安全规范

## 📋 工作流程约束

### 开发前必须执行
- [ ] 阅读相关业务的 `glossary.md` 理解术语
- [ ] 查看 `api-contracts/` 中的 OpenAPI 定义
- [ ] 确认 `data-models/` 中的 ER 图和表结构
- [ ] 遵循 `code-style.md` 和 `test-rules.md` 的规范

### 代码生成要求
- **后端**: Spring Boot 3 + MyBatis-Plus + JDK 17+
- **前端**: Vue 3 + TypeScript + Composition API + Axios
- **测试**: 强制使用切片测试，禁止滥用 `@SpringBootTest`
- **API**: 严格遵循 OpenAPI 3.0 契约先行原则

### 质量保障
- 生成代码后必须同步更新相关文档
- 所有 API 必须有完整的入参校验和异常处理
- 所有数据库操作必须考虑软删除 (`is_deleted`) 和审计字段
- 复杂业务逻辑必须附带单元测试覆盖边界条件

## 🔍 上下文引用指南

当需要修改特定功能时，优先引用以下索引文件：
- `@.ai-harness/04-assets/api-routes.md` - 快速定位 Controller→Service→Mapper 调用链
- `@.ai-harness/04-assets/db-schemas/schema.md` - 查看完整表结构和 ER 图
- `@.ai-harness/01-business/pages/` - 理解页面前端逻辑和 API 调用

## ⚠️ 禁止行为

1. ❌ 禁止在不阅读现有规范的情况下直接生成代码
2. ❌ 禁止在 Service/Controller 测试中使用 `@SpringBootTest`
3. ❌ 禁止硬编码魔法值，必须使用常量或枚举
4. ❌ 禁止忽略入参校验和异常处理
5. ❌ 禁止生成没有对应测试用例的业务代码

---

**版本**: v1.0  
**最后更新**: 2024-01-XX  
**适用项目**: Vue 3 + Spring Boot 全栈工程
