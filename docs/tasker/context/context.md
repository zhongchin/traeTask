# Context 上下文管理系统 - 规则文档

## 🏗️ 目录结构

```
docs/tasker/context/
├── tech_context/           # 技术上下文 (使用AI原生格式)
├── standard_context/       # 开发规范上下文 (使用AI原生格式)
├── business_context/       # 业务上下文 (使用AI原生格式)
├── problem_context/        # 问题解决上下文 (使用AI原生格式)
├── task_context/          # 任务执行上下文 (使用AI原生格式)
├── index.yaml             # 上下文索引文件
├── context.md             # 本文件：系统规则
└── history.md           # 历史记录文件
```

## 📊 目录功能说明

| 目录 | 功能 | 文件格式 | 示例 |
|------|------|----------|------|
| `tech_context/` | 技术上下文存储 | `{任务ID}.md` | `US0101.md` |
| `standard_context/` | 开发规范上下文 | `{任务ID}.md` | `US0101.md` |
| `business_context/` | 业务上下文存储 | `{任务ID}.md` | `US0101.md` |
| `problem_context/` | 问题解决上下文 | `{任务ID}.md` | `US0101.md` |
| `task_context/` | 任务执行记录 | `{任务ID}.md` | `US0101.md` |

## 📄 AI原生格式标准

### tech_context/{任务ID}.md
```yaml
# US0101 技术上下文
TaskID: US0101
TaskName: 项目初始化
Timestamp: 2025-08-28 17:50:00

## 技术栈
Backend: Go1.21 + Fiber2.52 → app.go,config.go ✅
Database: MySQL8.0 + GORM1.25 → 连接池20/10,tp_前缀 ✅
Cache: Redis7.0 → 单机模式,连接池10 ✅
Config: Viper1.18 → YAML配置,ANTIPAY_前缀 ✅
Logger: Logrus1.9 → JSON格式,多级别 ✅
Queue: Kafka0.4 → Segmentio客户端 ✅

## 关键配置
Database_Pool: MaxOpen=20, MaxIdle=10, Lifetime=3600s
Redis_Pool: Size=10, SingleMode=true
Error_Handling: 统一AppError结构,分层错误码
Middleware: Logger + RequestID + CORS

## 重要决策
- 选择Fiber作为Web框架 (性能考虑)
- 采用GORM自定义命名策略 (tp_前缀)
- 实现统一错误处理机制 (便于维护)
```

### business_context/{任务ID}.md
```yaml
# US0101 业务上下文
TaskID: US0101
TaskName: 项目初始化

## 业务模块
Merchant: 商户管理 ✅基础架构
  - Entity: Merchant (MerchantNo,APIKey,SecretKey)
  - API: /api/v1/merchants
  - Rules: 自动生成密钥对,支持软删除

Health: 健康检查 ✅已完成
  - API: /api/v1/health
  - Returns: status,version

## 领域概念
商户: 使用聚合支付服务的商业实体
  - 唯一标识: MerchantNo (自动生成)
  - 认证信息: APIKey + SecretKey
  - 状态管理: 正常/禁用

## 业务约束
- 商户编号全局唯一 ✓
- API密钥对安全生成 ✓
- 支持商户状态管理 ✓
```

### task_context/{任务ID}.md
```yaml
# US0101 任务执行记录
TaskID: US0101
TaskName: 项目初始化
Type: 项目初始化
Duration: 2025-08-28 17:30:00 → 2025-08-28 17:45:00 (15分钟)
Status: ✅成功
Quality: 9.5/10
Retry: 0次

## 关键经验
- Go项目标准布局: cmd/,internal/,pkg/
- Fiber框架集成: 配置中间件顺序很重要
- GORM配置: 自定义命名策略是关键
- 统一错误处理: 提前设计架构很重要

## 产出文件
Core: go.mod, main.go, app.go, config.go ✅
Entity: merchant.go ✅
Repository: merchant.go ✅
Service: merchant.go ✅
Middleware: common.go ✅
Pkg: database.go, redis.go, logger.go, errors.go ✅
Config: app.yaml, README.md ✅

## 经验教训
✅ Go模块依赖管理需要明确版本
✅ Fiber中间件配置要按顺序
✅ GORM自定义命名策略很重要
✅ 错误处理机制要统一设计

## 后续任务
Next: US0102 开发环境配置 (依赖US0101完成)
```

## 🔄 AI更新规则

### 强制更新流程
每个任务完成时，AI必须按顺序执行：

1. **创建或更新** `tech_context/{任务ID}.md` - 技术相关内容
2. **创建或更新** `standard_context/{任务ID}.md` - 开发规范内容
3. **创建或更新** `business_context/{任务ID}.md` - 业务逻辑内容
4. **创建或更新** `task_context/{任务ID}.md` - 任务执行记录
5. **如有问题解决**，创建 `problem_context/{任务ID}.md`
6. **更新** `index.yaml` 索引文件

### 索引文件维护
AI必须在index.yaml中维护：
```yaml
# 索引状态信息
last_updated: "2025-08-28 17:50:00"
version: "v2.0"
total_tasks: 1
directory_size: "15KB"
next_compression: 30

# 任务索引
tasks:
  US0101:
    contexts: [tech, business, standard, task]
    timestamp: "2025-08-28 17:50:00"
    status: completed
```

## 🧠 智能压缩策略

### 压缩触发条件
- **目录大小** > 50KB
- **累计任务数** >= 30个
- **信息密度** < 60%

### Compact压缩机制
```
压缩前: US0101.md, US0102.md, US0103.md → 删除
压缩后: compact.md (包含压缩信息) + 新任务继续独立存储
```

### 关键信息保留原则
永远保留：
- 架构决策和技术选型原因
- 重复问题解决模式
- 影响项目架构的重要决策
- [禁止修改]区域的变更记录

## 🎯 AI友好格式优势

### 设计理念
- **原生语义**: AI直接理解，减少解析成本
- **紧凑表示**: 关键信息密度高，Token使用少
- **结构化**: 层次清晰，便于AI快速定位
- **可扩展**: 支持增量更新和压缩

### Token优化效果
- 传统JSON: 2000+ tokens
- AI原生格式: 500-800 tokens
- 节省比例: 60-75%

---

**系统版本**: v2.0  
**文件职责**: 上下文管理规则  
**维护者**: AI上下文管理系统