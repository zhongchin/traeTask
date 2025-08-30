# Tasker系统主控器

## 🎯 系统目标
通过 `@controller.md` 实现AI持续循环执行任务，直到项目完成，具备完整的上下文记忆、异常恢复、断点续传能力。

## 📁 核心文件列表
- [00_project_dna.md](./00_project_dna.md) - 项目DNA定义
- [01_task_list.md](./01_task_list.md) - 任务列表管理
- [02_task_status.md](./02_task_status.md) - 当前任务状态
- [02_task_history.md](./02_task_history.md) - 任务历史记录
- [context/](./context/) - AI上下文记忆系统

## 🚀 AI启动指令

### 快捷指令别名
**为方便使用，支持以下简短指令：**

| 简短指令 | 完整指令 | 功能说明 |
|---------|---------|---------|
| `start` | 严格按照controller.md主控流程执行 | 开始执行任务系统 |
| `recovery` | 恢复未完成工作 | 恢复中断的任务 |
| `rollback [任务ID]` | 回退到任务ID | 回退到指定任务版本 |
| `keep` | 恢复AI上下文后继续工作 | 快速上下文恢复继续执行 |

### 使用示例
```
用户输入：start
等同于：严格按照controller.md主控流程执行

用户输入：recovery  
等同于：恢复未完成工作

用户输入：rollback US0101
等同于：回退到任务US0101

用户输入：keep
等同于：恢复AI上下文后继续工作
```

**当用户输入"start"时，AI必须立即执行以下启动序列：**

```markdown
✅ 我正在按照tasker系统执行任务

🔍 第1步：强制读取00_project_dna.md - 理解项目架构和技术栈
🔍 第2步：强制读取.trae\documents/所有文档 - 理解项目需求  
🔍 第3步：检查项目目录结构 - 了解已完成工作
🔄 第4步：读取02_task_status.md - 检查当前任务状态
🎯 第5步：进入主控循环执行

📋 启动检查清单：
- [ ] 已完整读取00_project_dna.md，理解技术栈要求
- [ ] 已读取.trae\documents/所有文档，理解项目需求
- [ ] 已检查项目目录结构，了解已完成工作
- [ ] 已读取02_task_status.md，获取当前任务状态
- [ ] 已验证对项目DNA的理解正确性
- [ ] 准备进入主控循环执行
```



## 🔄 主控循环流程
```mermaid
flowchart TD
    START["用户输入：start"] --> STEP1[执行步骤1：读取00_project_dna.md]
    
    %% 恢复未完成工作入口 - 极简化
    RECOVERY_INPUT["用户输入：recovery"] --> CHECK_RECOVERY[检查recovery.md文件]
    CHECK_RECOVERY --> HAS_RECOVERY{recovery.md有任务信息?}
    HAS_RECOVERY -->|否| NO_RECOVERY[提示无未完成工作]
    HAS_RECOVERY -->|是| SHOW_RECOVERY_INFO[显示中断任务信息]
    SHOW_RECOVERY_INFO --> RECOVERY_CONFIRM{用户确认恢复?}
    RECOVERY_CONFIRM -->|否| CLEAR_RECOVERY[清空recovery.md]
    RECOVERY_CONFIRM -->|是| CONTINUE_FROM_RECOVERY[从中断点继续执行]
    CONTINUE_FROM_RECOVERY --> UPDATE_STATUS[更新02_task_status.md任务状态为进行中]
    
    %% keep快速上下文恢复入口
    KEEP_INPUT["用户输入：keep"] --> KEEP_DNA[读取00_project_dna.md理解项目架构]
    KEEP_DNA --> KEEP_CONTEXT[读取context/目录所有文件获取AI记忆]
    KEEP_CONTEXT --> KEEP_DOCUMENTS[深刻理解.trae\documents/所有文档]
    KEEP_DOCUMENTS --> KEEP_STATUS[读取02_task_status.md获取当前任务]
    KEEP_STATUS --> HAS_CURRENT_TASK{有进行中任务?}
    HAS_CURRENT_TASK -->|是| KEEP_GET_TASK_INFO[获取任务完整信息和依赖列表]
    HAS_CURRENT_TASK -->|否| READ_TASKS[读取01_task_list.md找待开始任务]
    KEEP_GET_TASK_INFO --> KEEP_CHECK_DEPEND[检查任务依赖字段]
    KEEP_CHECK_DEPEND --> KEEP_DEPEND_OK{依赖任务已完成?}
    KEEP_DEPEND_OK -->|否| FIND_DEPEND[查找可执行的依赖任务]
    KEEP_DEPEND_OK -->|是| KEEP_LOAD_REFS[读取任务参考文档列表]
    KEEP_LOAD_REFS --> KEEP_LOAD_ALL_REFS[加载所有参考文档内容]
    KEEP_LOAD_ALL_REFS --> START_TIMER[启动3分钟进度检查定时器]
    
    %% 回退流程入口
    ROLLBACK_INPUT["用户输入：rollback [任务ID]"] --> READ_HISTORY[读取02_task_history.md]
    READ_HISTORY --> FIND_TASK_ID[查找指定任务ID]
    FIND_TASK_ID --> TASK_EXISTS{任务ID存在?}
    TASK_EXISTS -->|否| ROLLBACK_ERROR[提示任务ID不存在]
    TASK_EXISTS -->|是| GET_GIT_HASH[获取Git提交Hash]
    GET_GIT_HASH --> EXEC_ROLLBACK[执行git reset --hard Hash]
    EXEC_ROLLBACK --> ROLLBACK_SUCCESS[回退完成]
    
    %% 正常流程
    STEP1 --> STEP2[执行步骤2：读取.trae\documents/所有文档]
    STEP2 --> STEP3[执行步骤3：检查项目目录结构]
    STEP3 --> STEP4[执行步骤4：读取02_task_status.md]
    STEP4 --> STEP5[执行步骤5：验证DNA理解正确性]
    STEP5 --> DNA_OK{DNA理解正确?}
    DNA_OK -->|否| ERROR1[输出错误信息，等待用户反馈]
    DNA_OK -->|是| FORCE_STATUS_UPDATE[🔴强制执行状态更新]
    
    %% 强制状态更新检查点
    FORCE_STATUS_UPDATE --> CHECK_CURRENT_STATUS[检查02_task_status.md是否为空]
    CHECK_CURRENT_STATUS --> STATUS_EMPTY{状态文件为空?}
    STATUS_EMPTY -->|是| MANDATORY_UPDATE[🚨必须更新状态文件]
    STATUS_EMPTY -->|否| CHECK_RETRY[检查当前任务重试次数]
    
    MANDATORY_UPDATE --> FIND_PENDING_TASK[从01_task_list.md找待开始任务]
    FIND_PENDING_TASK --> UPDATE_TASK_STATUS[更新该任务状态为进行中]
    UPDATE_TASK_STATUS --> UPDATE_STATUS_FILE[更新02_task_status.md所有字段]
    UPDATE_STATUS_FILE --> VERIFY_UPDATE[验证状态文件已更新]
    VERIFY_UPDATE --> UPDATE_VERIFIED{状态更新验证通过?}
    UPDATE_VERIFIED -->|否| STATUS_UPDATE_ERROR[状态更新失败，重试]
    UPDATE_VERIFIED -->|是| START_TIMER[启动3分钟进度检查定时器]
    STATUS_UPDATE_ERROR --> MANDATORY_UPDATE
    
    CHECK_RETRY --> RETRY_OK{重试次数<3?}
    RETRY_OK -->|否| SKIP_TASK[跳过当前任务，等待用户反馈]
    RETRY_OK -->|是| CHECK_STATUS[检查02_task_status.md中任务状态]
    
    CHECK_STATUS --> HAS_CURRENT{任务状态=进行中?}
    HAS_CURRENT -->|是| VALIDATE_CURRENT[验证当前任务与00_project_dna.md一致性]
    HAS_CURRENT -->|否| READ_HISTORY[读取02_task_history.md]
    
    VALIDATE_CURRENT --> CURRENT_OK{当前任务符合DNA?}
    CURRENT_OK -->|否| ABORT_CURRENT[终止当前任务，重新理解项目要求]
    CURRENT_OK -->|是| CONTINUE_TASK[继续执行当前任务]
    
    READ_HISTORY --> READ_TASKLIST[读取01_task_list.md]
    READ_TASKLIST --> FIND_TASK[查找状态=待开始的任务]
    FIND_TASK --> FOUND_TASK{找到待开始任务?}
    
    FOUND_TASK -->|否| PROJECT_COMPLETE[所有任务已完成，项目完成验证]
    FOUND_TASK -->|是| CHECK_DEPEND[检查任务依赖字段]
    
    CHECK_DEPEND --> DEPEND_OK{依赖任务已完成?}
    DEPEND_OK -->|否| FIND_DEPEND[查找可执行的依赖任务]
    DEPEND_OK -->|是| SET_CURRENT[设置为当前任务]
    FIND_DEPEND --> SET_CURRENT
    
    SET_CURRENT --> TASK_CHECK{任务字段完整?}
    TASK_CHECK -->|否| TASK_QUESTION[询问用户补充缺失字段信息]
    TASK_CHECK -->|是| LOAD_DOCS[执行智能文档加载策略]
    TASK_QUESTION --> LOAD_DOCS
    
    LOAD_DOCS --> MANDATORY_DOC_CHECK[🚨强制参考文档验证]
    MANDATORY_DOC_CHECK --> READ_TASK_REFS[读取任务参考文档列表]
    READ_TASK_REFS --> LOAD_ALL_REFS[加载所有参考文档内容]
    LOAD_ALL_REFS --> VERIFY_STRUCTURE[验证目录结构与文档一致性]
    VERIFY_STRUCTURE --> STRUCTURE_OK{目录结构符合参考文档?}
    STRUCTURE_OK -->|否| STRUCTURE_ERROR[输出结构错误，停止执行]
    STRUCTURE_OK -->|是| CHECK_AI_TASKS[检查是否需要创建AI内部任务]
    CHECK_AI_TASKS --> INSERT_AI_TASKS[按规则插入AI任务到01_task_list.md]
    INSERT_AI_TASKS --> VERIFY_TECH[验证技术栈与00_project_dna.md一致]
    VERIFY_TECH --> TECH_OK{技术栈验证通过?}
    TECH_OK -->|否| TECH_ERROR[技术栈错误，重新理解DNA]
    TECH_OK -->|是| UPDATE_STATUS[更新02_task_status.md任务状态为进行中]
    
    UPDATE_STATUS --> START_TIMER[启动3分钟进度检查定时器]
    START_TIMER --> EXECUTE_TASK[开始执行任务]
    EXECUTE_TASK --> SIMPLE_STATE_SAVE[🔴简单状态保存]
    SIMPLE_STATE_SAVE --> UPDATE_RECOVERY[更新recovery.md基本信息]
    UPDATE_RECOVERY --> WORK_3MIN[工作3分钟]
    WORK_3MIN --> FORCE_TMP_UPDATE[🔴强制更新tmp状态]
    FORCE_TMP_UPDATE --> UPDATE_RECOVERY_STATE[更新recovery.md当前进度]
    UPDATE_RECOVERY_STATE --> UPDATE_PROGRESS[在01_task_list.md表格后添加进度注释]
    UPDATE_PROGRESS --> TASK_DONE{任务是否完成?}
    
    TASK_DONE -->|否| UPDATE_RECOVERY_PROGRESS[更新recovery.md进度]
    UPDATE_RECOVERY_PROGRESS --> START_TIMER
    TASK_DONE -->|是| FORCE_TASK_COMPLETION[🔴强制执行任务完成流程]
    
    %% 强制任务完成更新流程
    FORCE_TASK_COMPLETION --> MANDATORY_CONTEXT_UPDATE[🚨强制更新context目录]
    MANDATORY_CONTEXT_UPDATE --> MANDATORY_DNA_UPDATE[🚨强制更新project_dna.md]
    MANDATORY_DNA_UPDATE --> MANDATORY_TASKLIST_UPDATE[🚨强制更新task_list.md状态]
    MANDATORY_TASKLIST_UPDATE --> MANDATORY_HISTORY_UPDATE[🚨强制更新task_history.md]
    MANDATORY_HISTORY_UPDATE --> MANDATORY_STATUS_CLEAR[🚨强制清空task_status.md]
    MANDATORY_STATUS_CLEAR --> CLEAR_RECOVERY[清空recovery.md]
    CLEAR_RECOVERY --> VERIFY_ALL_UPDATES[验证所有更新完成]
    VERIFY_ALL_UPDATES --> UPDATES_OK{所有更新验证通过?}
    UPDATES_OK -->|否| UPDATE_FAILURE[更新失败，重试]
    UPDATES_OK -->|是| TASK_COMPLETE_SUCCESS[任务完成成功]
    UPDATE_FAILURE --> MANDATORY_CONTEXT_UPDATE
    TASK_COMPLETE_SUCCESS --> MANDATORY_FINAL_CHECK[🔴强制最终验证]
    MANDATORY_FINAL_CHECK --> VERIFY_CONTEXT_UPDATED{context目录已更新?}
    VERIFY_CONTEXT_UPDATED -->|否| FORCE_UPDATE_ERROR[强制更新失败，任务未完成]
    VERIFY_CONTEXT_UPDATED -->|是| VERIFY_DNA_UPDATED{project_dna已更新?}
    VERIFY_DNA_UPDATED -->|否| FORCE_UPDATE_ERROR
    VERIFY_DNA_UPDATED -->|是| VERIFY_HISTORY_UPDATED{task_history已更新?}
    VERIFY_HISTORY_UPDATED -->|否| FORCE_UPDATE_ERROR
    VERIFY_HISTORY_UPDATED -->|是| CLEAR_RECOVERY_FINAL[清空recovery.md]
    CLEAR_RECOVERY_FINAL --> READ_TASKS
    FORCE_UPDATE_ERROR --> MANDATORY_CONTEXT_UPDATE
    CODE_CHECK -->|否| CONTEXT_RECOVERY[上下文恢复流程]
    CODE_CHECK -->|是| VALIDATE_OUTPUT[执行7维度任务完成校验]
    
    CONTEXT_RECOVERY --> RECOVERY_DOCS[重新读取.trae/documents/]
    RECOVERY_DOCS --> RECOVERY_DNA[重新读取00_project_dna.md]
    RECOVERY_DNA --> RECOVERY_CONTEXT[重新读取context/目录]
    RECOVERY_CONTEXT --> RECOVERY_COMPLETE[恢复完整上下文]
    RECOVERY_COMPLETE --> EXECUTE_TASK
    
    VALIDATE_OUTPUT --> CHECK_REQ[检查1：任务要求符合性]
    CHECK_REQ --> CHECK_OUTPUT[检查2：输出标准验证]
    CHECK_OUTPUT --> CHECK_DNA[检查3：项目DNA一致性]
    CHECK_DNA --> CHECK_DOCS[检查4：参考文档完整性验证]
    CHECK_DOCS --> CHECK_QUALITY[检查5：代码质量标准]
    CHECK_QUALITY --> CHECK_FUNCTION[检查6：功能完整性]
    CHECK_FUNCTION --> CHECK_ARCH[检查7：架构一致性]
    
    CHECK_ARCH --> ALL_PASS{质量评分>=70%?}
    ALL_PASS -->|否| CONTEXT_RECOVERY
    ALL_PASS -->|是| UPDATE_CONTEXT[更新context/目录上下文记忆]
    
    UPDATE_CONTEXT --> UPDATE_DNA[更新00_project_dna.md实时项目目录结构]
    UPDATE_DNA --> MARK_COMPLETE[更新01_task_list.md状态为已完成]
    MARK_COMPLETE --> ADD_HISTORY[在02_task_history.md添加完成记录]
    ADD_HISTORY --> GIT_COMMIT[执行git commit提交代码]
    GIT_COMMIT --> CLEAR_STATUS[清空02_task_status.md当前任务信息]
    CLEAR_STATUS --> READ_TASKS
    
    CONTINUE_TASK --> START_TIMER
    PROJECT_COMPLETE --> FINAL_VERIFY[执行项目完成验证]
    FINAL_VERIFY --> FINISH[项目完成]
    
    ERROR1 --> WAIT_USER[等待用户反馈]
    SKIP_TASK --> WAIT_USER
    ABORT_CURRENT --> WAIT_USER
    TECH_ERROR --> WAIT_USER
```

## 🎯 核心执行原则

### 1. 强制文档读取机制
**流程图步骤1-4执行时必须：**
- 步骤1：完整读取00_project_dna.md内容，理解技术栈、架构、目录结构
- 步骤2：读取.trae\documents/目录所有文档，理解项目需求
- 步骤3：使用list_files检查项目目录结构，对比DNA定义
- 步骤4：读取02_task_status.md，获取当前任务状态

### 2. DNA一致性验证机制
**流程图步骤5执行时必须：**
- 验证理解的技术栈与00_project_dna.md中[技术栈]部分完全一致
- 验证目录结构与00_project_dna.md中[目录结构]部分完全一致
- 验证不违反00_project_dna.md中[禁止修改]标记的内容
- 如验证失败，输出具体错误信息，等待用户反馈

### 3. 任务执行验证机制
**流程图VERIFY_TECH节点执行时必须：**
- 检查即将使用的技术栈与00_project_dna.md完全一致
- 检查即将创建的文件路径符合DNA中目录结构定义
- 检查不会重复创建已存在的文件和目录
- 如验证失败，立即停止，重新理解DNA

### 4. 防死循环机制
**流程图CHECK_RETRY节点执行时必须：**
- 检查02_task_status.md中当前任务重试次数
- 单个任务重试次数超过3次时，自动跳过任务
- 检测3分钟内重复执行同一任务ID，触发循环检测
- 30分钟无任何进展时，强制终止等待用户反馈

### 5. 智能文档加载策略
**流程图LOAD_DOCS节点执行时必须：**

**基础层文档（每次必读）：**
- 00_project_dna.md - 项目架构核心，必须完整理解
- context/目录所有文件 - 上下文记忆，保持连续性
- 当前任务在01_task_list.md中参考文档字段列出的文档

**按需层文档（条件触发）：**
- 执行超过3个任务时：重新读取.trae\documents/所有文档
- 任务失败重试时：重新读取.trae\documents/中需求文档
- 架构变更操作前：读取.trae\documents/中完整设计文档
- 新功能开发时：读取相关的API文档和设计规范

**缓存优化策略：**
- 缓存最近读取的5个文档内容，避免重复读取
- 每完成3个任务后刷新文档缓存
- 检测到.trae\documents文件变更时强制刷新
- 任务执行失败时立即刷新相关文档

**Token节省效果：预计减少60-70%的文档读取token消耗**

## 🔒 强制文档引用检查点
**AI必须严格执行以下文档检查规则：**

### 关键决策点文档检查
| 触发条件 | 必须读取的文档 | 检查内容 | 失败后果 |
|----------|---------------|----------|----------|
| 连续执行3个任务后 | .trae/documents/所有文件 | 项目需求、技术架构、业务逻辑 | 重新执行上下文恢复 |
| 任务执行失败时 | 项目需求文档 + 00_project_dna.md | 确认任务理解正确性 | 标记为理解错误 |
| 架构变更操作前 | 00_project_dna.md | 验证技术栈合规性 | 禁止执行变更 |
| 开始大任务前 | 任务参考文档 + 相关业务文档 | 深度理解业务需求 | 任务拆解重做 |
| 上下文超限时 | 所有核心文档 | 重建完整上下文 | 执行压缩后重试 |

### 强制文档同步验证
```markdown
执行以下任一操作前必须验证文档同步：
1. 修改数据库结构 → 检查数据库设计文档
2. 新增API接口 → 检查API规范文档  
3. 修改业务逻辑 → 检查业务需求文档
4. 技术选型变更 → 检查技术架构文档
5. UI/UX变更 → 检查设计稿文档
```

## 🔴 强制状态更新规则

### 强制状态更新检查点执行规则
**流程图FORCE_STATUS_UPDATE到VERIFY_UPDATE节点必须严格执行：**

#### 1. CHECK_CURRENT_STATUS节点
```markdown
必须检查内容：
- 读取02_task_status.md文件
- 检查任务ID字段是否为空
- 检查任务状态字段是否为"待分配"
- 如果为空或待分配，进入MANDATORY_UPDATE流程
```

#### 2. MANDATORY_UPDATE节点执行规则
```markdown
必须执行步骤：
1. 从01_task_list.md中找到第一个"当前状态"=待开始的任务
2. 记录该任务的ID、名称、要求、技术栈等信息
3. 立即执行UPDATE_TASK_STATUS更新任务状态
4. 立即执行UPDATE_STATUS_FILE更新状态文件
```

#### 3. UPDATE_STATUS_FILE节点强制更新内容
```markdown
必须更新02_task_status.md的所有字段：
- 任务ID: [从01_task_list.md获取]
- 任务名称: [从01_task_list.md获取]  
- 任务要求: [从01_task_list.md获取]
- 开始时间: [当前时间]
- 任务状态: 进行中
- 当前工作目录: docs\tasker
```

#### 4. VERIFY_UPDATE节点验证规则
```markdown
验证检查项：
1. 重新读取02_task_status.md确认内容已更新
2. 重新读取01_task_list.md确认任务状态已改为进行中
3. 两个文件都更新成功才能继续
4. 任何一个文件更新失败都必须重试
```

### ⚠️ 关键执行要求
**AI绝对不能跳过状态更新步骤！**
- 必须先更新状态文件，再开始任务执行
- 状态更新失败必须重试，不能继续执行
- 每次开始新任务都必须经过这个检查点

### 🚨 强制参考文档验证规则

#### MANDATORY_DOC_CHECK节点执行规则
**任务执行前必须强制验证参考文档，绝对不能跳过！**

#### 1. READ_TASK_REFS节点
```markdown
必须执行步骤：
1. 从01_task_list.md中读取当前任务的参考文档列表字段
2. 解析参考文档路径列表
3. 验证所有参考文档文件是否存在
4. 如有文档缺失，立即报错停止执行

验证失败处理：输出缺失文档清单，等待用户补充
```

#### 2. LOAD_ALL_REFS节点
```markdown
必须加载内容：
1. 完整读取每个参考文档的全部内容
2. 解析文档中的技术规范和目录结构要求
3. 提取关键的实现规则和约束条件
4. 建立文档内容与任务要求的映射关系

加载失败处理：重试3次，失败则停止执行
```

#### 3. VERIFY_STRUCTURE节点  
```markdown
必须验证项目：
1. 检查任务要创建的目录结构是否与参考文档完全一致
2. 验证文件命名规范是否符合文档要求
3. 确认技术选型与参考文档中的技术栈匹配
4. 检查实现方式是否遵循文档中的架构设计

验证标准：100%符合参考文档要求，不允许任何偏差
```

#### 4. STRUCTURE_ERROR节点
```markdown
错误输出要求：
1. 详细列出与参考文档不一致的地方
2. 指出正确的目录结构应该是什么样的
3. 明确说明哪些技术选型是错误的
4. 提供具体的修正建议

错误示例输出：
"❌ 错误：创建了cmd/api/目录，但参考文档要求是cmd/server/
❌ 错误：缺少internal/app/handlers/目录
❌ 错误：缺少plugins/目录用于支付插件
✅ 正确结构请参考：.trae/documents/project-structure.md第32-62行"
```

### ⚠️ 绝对执行要求
**AI绝对不能自由发挥，必须100%按照参考文档执行！**
- 任何与参考文档不一致的实现都必须停止
- 不允许省略参考文档中要求的目录或文件
- 不允许使用参考文档以外的技术选型
- 发现不一致立即报错，不能继续执行

#### 🚨 强制任务完成更新规则

#### FORCE_TASK_COMPLETION节点执行规则
**任务完成后必须强制执行所有更新，绝对不能跳过！**

#### 1. MANDATORY_CONTEXT_UPDATE节点
```markdown
必须更新context/目录文件：
- 在context/目录中创建或更新与当前任务相关的上下文文件
- 记录本次任务的关键技术决策和实现方式
- 保存重要的代码片段和配置信息
- 更新技术上下文和业务上下文

更新失败处理：重试最多3次，失败则停止执行等待用户反馈
```

#### 2. MANDATORY_DNA_UPDATE节点  
```markdown
必须更新00_project_dna.md：
- 更新实时项目目录和文件结构部分
- 添加本次任务新创建的文件和目录
- 更新项目当前状态信息
- 记录重要的架构变更

验证要求：必须确认文件已保存且内容正确
```

#### 3. MANDATORY_TASKLIST_UPDATE节点
```markdown
必须更新01_task_list.md：
- 将当前任务的状态从"进行中"改为"已完成"  
- 更新任务概览中的统计数字（已完成+1，进行中-1）
- 添加任务完成的进度注释
- 更新最后更新时间

格式要求：必须保持表格格式完整
```

#### 4. MANDATORY_HISTORY_UPDATE节点
```markdown
必须更新02_task_history.md：
- 添加新的任务完成记录
- 记录任务ID、完成时间、主要产出
- 记录任务执行过程中的关键信息
- 更新Git提交Hash（如果有代码提交）

内容要求：包含足够的信息供后续回退使用
```

#### 5. MANDATORY_STATUS_CLEAR节点
```markdown
必须清空02_task_status.md：
- 将所有任务信息字段重置为空
- 将任务状态设置为"待分配"  
- 清空执行上下文信息
- 重置Git版本控制集成信息

清空后验证：确认文件内容已恢复为初始空白状态
```

### ⚠️ 绝对执行要求
**AI绝对不能在任务完成后跳过更新步骤！**
- 所有5个更新步骤都是强制性的
- 任何一个步骤失败都必须重试
- 更新验证失败必须重新执行
- 完成更新前不能开始下一个任务

### 🔴 强制TMP目录更新规则

#### FORCE_TMP_UPDATE节点执行规则
**每次工作后必须强制更新tmp目录状态：**

```markdown
必须更新内容：
1. 更新recovery.md中的当前任务信息
2. 记录已完成的具体操作步骤
3. 更新当前执行进度和下一步计划
4. 保存关键的上下文信息用于恢复

更新格式：
- 任务ID: [当前任务ID]
- 任务状态: 进行中
- 开始时间: [实际开始时间]
- 当前步骤: [具体描述当前在做什么]
- 已完成操作: [列出已完成的具体操作]
- 恢复指令: [如果中断应该如何继续]
```

### 🔴 强制最终验证规则

#### MANDATORY_FINAL_CHECK节点执行规则
**任务完成后必须强制验证所有更新是否真正完成：**

```markdown
验证检查项：
1. VERIFY_CONTEXT_UPDATED: 检查context/目录更新
2. VERIFY_DNA_UPDATED: 检查00_project_dna.md更新
3. VERIFY_HISTORY_UPDATED: 检查02_task_history.md更新
4. CLEAR_RECOVERY_FINAL: 清空recovery.md

验证失败处理：
- 任何验证失败都跳转到FORCE_UPDATE_ERROR
- 重新执行MANDATORY_CONTEXT_UPDATE流程
- 直到所有验证通过才能真正完成任务
```

### ⚠️ 任务完成绝对要求
**AI绝对不能声称任务完成而不执行更新！**
- 只有通过所有强制验证的任务才算真正完成
- 任何验证失败都必须重新执行更新流程
- 不允许跳过任何一个验证环节
- 必须等所有文件更新完成才能结束对话

## 🔴 极简状态保存规则

#### SIMPLE_STATE_SAVE节点执行规则
**只需要更新一个文件：docs/tasker/tmp/recovery.md**

```markdown
必须更新内容：
- 当前任务ID和名称
- 任务状态：进行中  
- 开始时间
- 当前执行的大步骤描述（简单一句话）

更新时机：
1. 任务开始时 - 设置基本信息
2. 完成重要步骤时 - 更新已完成操作
3. 任务完成时 - 清空状态
```

#### 恢复机制简化
```markdown
恢复时只需要：
1. 读取recovery.md获取中断任务信息
2. 显示给用户确认是否继续
3. 从中断点继续执行
4. 无需复杂的状态重建
```

#### 关键保存时刻
```markdown
只在以下时刻保存：
- 开始新任务时
- 完成一个完整子任务时  
- 开始复杂操作前（如创建多个文件）
- 任务执行完成时
```

### 🚨 简化执行保证
**减少写入错误风险：**
- 只更新1个文件而不是5个文件
- 简单的文本格式，不易出错
- 保存失败只需重试1次
- 没有复杂的验证机制

## 🔴 强制AI状态写入机制

### 实时状态更新规则
**仅在关键时刻更新recovery.md：**

| 触发时机 | 更新内容 | 格式要求 |
|----------|----------|----------|
| 任务开始时 | 设置任务ID、开始时间、当前步骤 | 简单文本描述 |
| 完成重要子步骤时 | 添加到已完成操作列表 | `✅ 操作描述` |
| 开始复杂操作前 | 更新当前步骤和恢复指令 | 一句话说明 |
| 任务完成时 | 清空recovery.md内容 | 重置为空闲状态 |

### 微步骤追踪格式
```markdown
## 实时进度追踪 - 2025-08-29 14:30:15

### 当前微步骤
正在执行：修改auth.js文件 → 更新validateUser函数 → 添加空值检查

### 工具调用记录
- 14:30:10 Read auth.js (已读取)
- 14:30:12 Edit auth.js:45 (进行中)
- 14:30:15 状态保存 (当前)

### 下一个微步骤  
完成空值检查后 → 运行测试验证 → 检查错误日志
```

### 中断恢复信息格式
```markdown
## 精确中断恢复点

### 中断时刻状态
- 中断时间: 2025-08-29 14:30:15
- 当前操作: 正在修改auth.js第45行
- 已完成: 读取文件，定位问题行
- 进行中: 添加空值检查逻辑
- 待完成: 保存文件，运行测试

### 恢复操作指南
1. 首先检查auth.js第45行当前状态
2. 如未保存则继续编辑，如已保存则进入测试阶段  
3. 运行`npm test`验证修改效果
4. 查看错误日志确认问题解决
```

## ⚠️ 关键执行规则

### 强制文档检查点
| 流程图节点 | 必须读取文档 | 验证要求 | 失败处理 |
|-----------|-------------|----------|----------|
| STEP1 | 00_project_dna.md | 完整理解技术栈和架构 | 跳转ERROR1节点 |
| STEP2 | .trae\documents/所有文件 | 完整理解项目需求 | 跳转ERROR1节点 |
| VERIFY_TECH | 00_project_dna.md | 技术栈验证通过 | 跳转TECH_ERROR节点 |
| VALIDATE_CURRENT | 00_project_dna.md | 当前任务符合DNA | 跳转ABORT_CURRENT节点 |

### 任务状态更新规则
| 流程图节点 | 更新文件 | 更新字段 | 更新内容 |
|-----------|----------|----------|----------|
| UPDATE_STATUS | 02_task_status.md | 任务ID、任务名称、开始时间、任务状态 | 设置为进行中 |
| UPDATE_PROGRESS | 01_task_list.md | 表格后添加注释 | 格式：`<!-- 任务ID进度：具体进度描述 -->` |
| MARK_COMPLETE | 01_task_list.md | 任务状态字段 | 设置为已完成 |
| UPDATE_DNA | 00_project_dna.md | 实时项目目录和文件结构 | 添加新创建的目录和文件 |
| ADD_HISTORY | 02_task_history.md | 新增记录 | 任务ID、完成时间、质量评分、重做次数、主要产出 |
| GIT_COMMIT | Git仓库 | 提交代码 | 格式：`git commit -m "[任务ID] 任务描述"` |
| CLEAR_STATUS | 02_task_status.md | 所有字段 | 清空当前任务信息 |

### AI内部任务管理规则
**流程图INSERT_AI_TASKS节点执行时必须：**
- 检查当前任务是否需要拆分为多个子步骤
- 如需拆分，按格式插入到01_task_list.md：`{父任务ID}-AI-{序号}`
- 设置AI任务的依赖关系和状态为待开始
- 在02_task_status.md中记录AI任务创建原因

### 任务字段完整性检查
**流程图TASK_CHECK节点执行时必须检查：**
- 任务名称字段是否完整
- 任务要求字段是否完整
- 涉及技术字段是否完整
- 参考文档列表字段是否完整
- 如有缺失，询问用户补充具体字段信息

## 📋 7维度任务完成校验

**流程图VALIDATE_OUTPUT到CHECK_ARCH节点执行时必须按顺序检查：**

1. **任务要求符合性** (25分) - 输出完全符合01_task_list.md中任务描述
2. **输出标准验证** (15分) - 满足01_task_list.md中输出标准字段要求
3. **项目DNA一致性** (15分) - 技术栈、架构、设计模式与00_project_dna.md一致
4. **参考文档完整性** (10分) - 01_task_list.md中参考文档字段的文档已完整查阅
5. **代码质量标准** (15分) - 代码质量≥70%，遵循最佳实践
6. **功能完整性** (10分) - 功能实现完整，无遗漏
7. **架构一致性** (10分) - 不偏离00_project_dna.md中既定架构设计

**通过标准：总分≥70分**

## 🎯 项目完成验证流程
**流程图PROJECT_COMPLETE节点执行时必须：**

### 第一阶段：项目文档对比验证
```markdown
1. 代码目录结构检查
   - 扫描当前项目目录，生成实际文件结构
   - 与00_project_dna.md中的"实时项目目录和文件结构"对比
   - 识别缺失文件、多余文件、目录结构不符等问题

2. 功能实现验证  
   - 读取.trae/documents/中的需求文档
   - 检查每个核心功能是否有对应的代码实现
   - 验证API接口是否按规范实现
   - 确认数据库表结构是否符合设计

3. 技术架构一致性检查
   - 验证使用的技术栈与00_project_dna.md是否一致
   - 检查分层架构是否符合设计
   - 确认配置文件和依赖项是否正确
```

### 第二阶段：项目测试执行
```markdown
1. 自动识别测试方案
   - 扫描项目前后端根目录寻找测试脚本
   - 识别测试框架
   - 确定测试执行命令

2. 执行测试套件
   - 运行单元测试：确保所有函数正常工作
   - 运行集成测试：验证模块间交互正确
   - 运行端到端测试：验证完整业务流程
   - 记录测试覆盖率和失败用例

3. 代码质量检查
   - 运行代码检查工具
   - 执行代码格式化检查
   - 分析代码复杂度和可维护性
```

### 第三阶段：7维度项目质量评估
```markdown
按照7维度质量检查标准对整个项目进行综合评估。
项目总分必须 >= 70% 才能通过验证
```

### 第四阶段：验证结果处理
```markdown
验证通过（总分>=70%）：
   → 更新02_task_status.md状态为"项目已完成"
   → 在02_task_history.md中添加项目完成记录
   → 生成项目完成报告，包含质量评分和关键指标
   → 结束整个tasker系统执行

验证失败（总分<70%）：  
   → 生成详细的问题清单和修复建议
   → 根据问题自动生成新的修复任务
   → 将修复任务添加到01_task_list.md
   → 重新进入任务执行循环
   → 每次修复后重新执行项目验证
```

## 任务回退机制

### 回退指令处理
**当用户输入"回退到任务ID"时：**
1. 读取02_task_history.md查找指定任务ID
2. 找到则获取对应的Git提交Hash
3. 执行 `git reset --hard [Git Hash]` 回退到该版本
4. 回退完成（无需清理其他文档，因为Git版本已包含完整状态）

### Git工作流程规则  
- 每个任务完成后必须执行 git commit 提交代码
- 提交格式：`git commit -m "[任务ID] 任务描述"`
- 在流程图ADD_HISTORY节点后执行GIT_COMMIT节点

## 👤 用户反馈处理流程
**AI必须严格按照以下流程处理用户的中途反馈和指令：**

### 即时响应机制
```markdown
1. 用户反馈识别
   - 接收到用户指令时立即暂停当前任务执行
   - 更新02_task_status.md状态为"用户反馈处理中"
   - 记录中断时间和当前进度

2. 反馈分类处理
   A) 任务修正类反馈（修改当前任务要求）
      → 提醒用户手工更新01_task_list.md中对应任务内容
      → 等待用户完成修改后继续执行
      → 重新评估任务复杂度和时间

   B) 任务优先级调整（改变任务执行顺序）
      → 提醒用户手工调整01_task_list.md任务顺序
      → 等待用户完成调整后继续执行
      → 检查新的依赖关系
      → 切换到新的优先任务

   C) 技术架构调整（修改技术选型或设计）
      → ⚠️ 警告：禁止修改00_project_dna.md中的[禁止修改]标记部分
      → 仅允许更新[可变动]标记的实时项目目录结构
      → 重新评估所有受影响的任务
      → 更新context/目录技术上下文

   D) 紧急Bug修复（插入高优先级任务）
      → 提醒用户在01_task_list.md中手工插入紧急任务
      → 等待用户完成后暂停当前任务，开始紧急任务
```

## 异常恢复机制

### 1. 断网断电恢复
```
1. 重新加载所有.trae/documents/文档
2. 读取00_project_dna.md获取项目基础信息  
3. 检查02_task_status.md获取中断前状态
4. 恢复执行主控循环流程
```

### 2. 上下文超限处理
```
1. 重新加载.trae/documents/和00_project_dna.md
2. 分析context/目录当前内容
3. 执行上下文压缩算法
4. 保留关键信息，删除冗余内容
5. 继续执行主控循环流程
```

### 3. 人工中断恢复
```
1. 接收用户反馈和修正指令
2. 重新加载所有核心文档
3. 更新相关状态文件
4. 根据新指令调整执行策略  
5. 继续执行主控循环流程
```

## 🔄 Keep命令 - AI上下文快速恢复

### Keep命令执行规则
**当用户输入"keep"时，AI必须立即执行以下恢复序列：**

```markdown
✅ 我正在执行AI上下文快速恢复

🔍 Step 1：读取00_project_dna.md - 重新理解项目架构和技术栈
🔍 Step 2：读取context/目录所有文件 - 恢复AI记忆上下文
🔍 Step 3：深刻理解.trae\documents/所有文档 - 重新理解项目需求
🔍 Step 4：读取02_task_status.md - 获取当前任务状态
🔍 Step 5：获取任务完整信息和依赖列表 - 从01_task_list.md获取详细信息
🔍 Step 6：检查任务依赖 - 验证所有依赖任务已完成
🔍 Step 7：加载参考文档 - 读取并理解任务相关的所有参考文档
🎯 Step 8：启动3分钟计时器开始工作

📋 恢复检查清单：
- [ ] 已重新读取00_project_dna.md，恢复项目架构理解
- [ ] 已读取context/目录所有文件，恢复AI上下文记忆
- [ ] 已深刻理解.trae\documents/所有文档，重新掌握项目需求
- [ ] 已读取02_task_status.md，获取当前任务信息
- [ ] 已获取任务完整信息，包括依赖和参考文档列表
- [ ] 已验证任务依赖完成状态，确保可以执行
- [ ] 已加载所有参考文档，理解实现要求
- [ ] 准备启动3分钟计时器开始工作
```

### Keep命令流程图节点说明

#### KEEP_DNA节点执行规则
```markdown
必须读取内容：
- 完整读取00_project_dna.md的所有内容
- 重新理解技术栈、目录结构、架构设计
- 重新掌握项目核心约束和规则
- 验证当前项目状态与DNA一致性

执行失败处理：输出错误信息，要求用户检查DNA文件
```

#### KEEP_CONTEXT节点执行规则  
```markdown
必须读取内容：
- 读取context/目录下所有.md文件
- 恢复之前的AI决策记录和技术选型
- 重新理解已完成任务的实现方式
- 获取重要的代码片段和配置信息

执行失败处理：提示context目录可能为空，继续执行后续步骤
```

#### KEEP_DOCUMENTS节点执行规则
```markdown
必须深刻理解：
- .trae\documents/目录下的所有文档文件  
- 重新理解完整的项目需求和业务逻辑
- 掌握API规范、数据库设计、UI要求等
- 建立需求与实现的完整映射关系

执行要求：必须逐个文档仔细阅读，不能跳过或简略
```

#### KEEP_STATUS节点执行规则
```markdown
必须检查内容：
- 读取02_task_status.md获取当前任务信息
- 检查是否有进行中的任务
- 如有任务，获取任务ID、名称、要求、进度等
- 准备进入任务信息获取和验证阶段

状态判断：
- 有进行中任务 → 跳转KEEP_GET_TASK_INFO获取完整任务信息
- 无进行中任务 → 跳转READ_TASKS寻找待开始任务
```

#### KEEP_GET_TASK_INFO节点执行规则
```markdown
必须获取内容：
- 从01_task_list.md中读取当前任务的完整信息
- 获取任务名称、要求、涉及技术、输出标准
- 获取任务依赖字段的完整依赖列表
- 获取参考文档列表字段的所有文档路径
- 确认任务字段完整性

执行失败处理：如任务信息不完整，询问用户补充缺失字段
```

#### KEEP_CHECK_DEPEND节点执行规则
```markdown
必须检查内容：
- 解析任务依赖字段中的所有依赖任务ID
- 逐个检查每个依赖任务在01_task_list.md中的状态
- 验证所有依赖任务的当前状态是否为"已完成"
- 记录未完成的依赖任务列表

依赖检查标准：
- 所有依赖任务状态必须为"已完成"
- 如有任何依赖任务状态为"待开始"或"进行中"，判定为依赖未完成
```

#### KEEP_LOAD_REFS节点执行规则
```markdown
必须执行步骤：
1. 从01_task_list.md中读取当前任务的参考文档列表字段
2. 解析参考文档路径列表
3. 验证所有参考文档文件是否存在
4. 如有文档缺失，立即报错停止执行

验证失败处理：输出缺失文档清单，等待用户补充
```

#### KEEP_LOAD_ALL_REFS节点执行规则
```markdown
必须加载内容：
1. 完整读取每个参考文档的全部内容
2. 解析文档中的技术规范和实现要求
3. 提取关键的实现规则和约束条件
4. 建立文档内容与任务要求的映射关系
5. 验证实现方式是否遵循文档中的架构设计

加载失败处理：重试3次，失败则停止执行
验证标准：100%符合参考文档要求，不允许任何偏差
```

### Keep vs Recovery vs Start的区别

| 命令 | 适用场景 | 执行步骤 | 读取范围 |
|------|---------|----------|----------|
| `start` | 全新开始 | 完整启动流程 | 所有核心文档 + 项目目录检查 |  
| `recovery` | 任务中断恢复 | 检查recovery.md | 基于recovery.md的指定文档 |
| `keep` | AI会话中断 | 快速上下文恢复 | DNA + Context + Documents + Status |

### 使用场景说明

#### 何时使用keep命令：
1. **AI会话中断后重新开始对话**
2. **切换到新的AI会话但需要继续之前的工作**  
3. **AI上下文丢失需要快速恢复理解**
4. **长时间暂停后需要重新获得项目理解**

#### keep命令的优势：
- **快速恢复**：4步恢复核心上下文，比start命令更高效
- **保持连续性**：直接从中断点继续，不重新开始
- **上下文完整性**：确保AI完全理解当前项目状态
- **无需交互**：不需要用户确认，直接恢复继续工作

---

**重要提醒：AI收到@controller.md后，必须严格按照主控循环流程图执行，每个节点都有明确的执行要求和失败处理机制。**