# Decision Recorder - 决策记录器

决策记录器是一个用于记录、追溯和分析决策过程的 CLI 工具。

## 功能特性

- **决策点检测**：自动识别包含决策关键词的文本
- **结构化决策记录**：记录问题、选项、理由、结果
- **决策追溯查询**：按时间、标签、关键词搜索
- **决策模式分析**：统计分析决策习惯和趋势

## 安装

```bash
# 克隆或复制到技能目录
cd ~/.openclaw/workspace/skills/decision-recorder

# 可选：创建全局链接
npm link
```

## 使用方法

### 基本命令

```bash
# 记录新决策
decision-recorder record
decision-recorder r

# 列出所有决策
decision-recorder list
decision-recorder ls

# 搜索决策
decision-recorder search <关键词>
decision-recorder s <关键词>

# 分析决策模式
decision-recorder analyze
decision-recorder a

# 查看决策详情
decision-recorder view <id>
decision-recorder v <id>

# 删除决策
decision-recorder delete <id>
decision-recorder d <id>

# 更新决策
decision-recorder update <id>
decision-recorder u <id>

# 检测决策关键词
decision-recorder detect "文本内容"

# 显示所有关键词
decision-recorder keywords

# 显示帮助
decision-recorder help
decision-recorder h
```

### 高级用法

#### 带过滤的列表

```bash
# 按标签过滤
decision-recorder list --tag=重要

# 按日期范围过滤
decision-recorder list --from=2024-01-01 --to=2024-12-31
```

#### 在代码中使用

```javascript
const dr = require('decision-recorder');

// 检测决策关键词
const hasDecision = dr.detectDecisionKeywords('我决定使用 Node.js');

// 创建决策记录
const record = dr.createDecision({
  question: '选择什么技术栈？',
  options: ['Node.js', 'Python', 'Go'],
  reasoning: 'Node.js 生态丰富，适合快速开发',
  result: 'Node.js',
  context: '新项目启动',
  tags: ['技术选型', '后端']
});

// 列出决策
const decisions = dr.listDecisions({ tag: '重要' });

// 搜索决策
const results = dr.searchDecisions('技术');

// 分析决策
const analysis = dr.analyzeDecisions();
```

## 决策关键词

### 中文关键词
- 决定、选择、采用、选用、选定、确定、采纳

### 英文关键词
- decide、choose、select、adopt、determine、opt

## 数据存储

决策记录存储在 `~/.decision-recorder/` 目录下，每个决策为一个 JSON 文件。

## 决策记录格式

```json
{
  "id": "唯一标识符",
  "timestamp": "ISO 8601 时间戳",
  "question": "决策问题",
  "options": ["选项1", "选项2", ...],
  "reasoning": "决策理由",
  "result": "最终结果",
  "context": "决策背景",
  "tags": ["标签1", "标签2"]
}
```

## 使用场景

1. **技术选型**：记录为什么选择某个技术栈
2. **架构决策**：记录系统设计的关键决策
3. **产品决策**：记录功能取舍的决策过程
4. **团队决策**：记录团队讨论后的集体决策
5. **个人决策**：记录重要的人生/职业决策

## 最佳实践

1. **及时记录**：决策后立即记录，避免遗忘细节
2. **详细描述**：写清楚决策理由和上下文
3. **添加标签**：便于后续分类和检索
4. **定期回顾**：使用 analyze 命令分析决策模式
5. **追溯学习**：通过搜索回顾类似决策

## 技术栈

- Node.js (>=14.0.0)
- 纯文本 JSON 存储
- 命令行交互 (readline)

## License

MIT
