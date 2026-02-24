# 智能检索编排系统 - 任务清单

## 📋 项目概述

**目标**: 构建Agent驱动的智能检索编排系统,通过时间分片+多query并行+智能聚合,解决RAGFlow跨月份召回率低的问题,同时保持100%溯源完整性。

**核心问题**:
- 单个query在长时间跨度时召回不全
- 跨月份检索时部分月份数据缺失
- 需要强溯源(金融合规要求)
- 响应时间 < 10秒

**解决方案**:
- 时间分片: 并行检索每个月份
- 多query扩展: 语义变体并行召回
- 智能聚合: RRF融合 + 完整溯源

---

## ✅ Phase 1: 环境准备

### 1.1 创建Fork (手动操作)

**步骤**:
1. 访问 https://github.com/bytedance/deer-flow
2. 点击右上角 "Fork" 按钮
3. 选择你的GitHub账号
4. 创建fork后,添加为远程仓库:

```bash
# 添加fork远程仓库
git remote add my-fork https://github.com/YOUR_USERNAME/deer-flow.git

# 或者使用SSH
git remote add my-fork git@github.com:YOUR_USERNAME/deer-flow.git

# 验证
git remote -v
```

### 1.2 创建开发分支

```bash
# 创建feature分支
git checkout -b feature/smart-retrieval-orchestration

# 设置上游跟踪
git push -u my-fork feature/smart-retrieval-orchestration
```

### 1.3 准备开发环境

```bash
# 确保在DeerFlow项目根目录
cd /home/calvin/github/deer-flow

# 检查当前状态
git status

# 查看已修改的文件
git diff --name-only
```

**状态检查**:
- [ ] Fork已创建
- [ ] 远程仓库已添加
- [ ] 开发分支已创建
- [ ] 当前分支: `feature/smart-retrieval-orchestration`

---

## 🚀 Phase 2: MCP服务器开发 (Day 1)

### 2.1 创建项目结构

```bash
# 创建MCP服务器目录
mkdir -p /home/calvin/ragflow-smart-mcp
cd /home/calvin/ragflow-smart-mcp

# 初始化Python项目
uv init --name ragflow-smart-mcp

# 创建依赖文件
cat > pyproject.toml << 'EOF'
[project]
name = "ragflow-smart-mcp"
version = "0.1.0"
description = "Smart RAGFlow MCP server with time-split and multi-query strategies"
requires-python = ">=3.10"
dependencies = [
    "mcp>=0.1.0",
    "requests>=2.31.0",
    "python-dateutil>=2.8.0",
]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
EOF
```

### 2.2 实现MCP服务器核心代码

**文件**: `ragflow_smart_mcp.py`

**任务清单**:
- [ ] 定义Citation溯源数据结构
- [ ] 实现search_ragflow基础检索函数
- [ ] 实现search_by_time_range时间分片检索
- [ ] 实现search_multi_query多query并行检索
- [ ] 实现search_time_aware智能时间分解
- [ ] 实现parse_month_range月份解析
- [ ] 实现去重函数 (dedup_by_similarity, dedup_by_content)
- [ ] 实现融合算法 (reciprocal_rank_fusion, weighted_fusion)
- [ ] 实现format_results_with_citations格式化输出
- [ ] 实现时间检测函数 (detect_time_range, extract_pure_query)

**关键代码片段**:

```python
# 溯源数据结构
class Citation:
    def __init__(self, doc_id: str, doc_name: str, chunk_id: str,
                 page_num: int = None, timestamp: str = None):
        self.doc_id = doc_id
        self.doc_name = doc_name
        self.chunk_id = chunk_id
        self.page_num = page_num
        self.timestamp = timestamp

    def to_markdown(self):
        ref = f"[来源: {self.doc_name}"
        if self.page_num:
            ref += f" P{self.page_num}"
        if self.timestamp:
            ref += f" ({self.timestamp})"
        ref += f" | 文档ID: {self.doc_id}]"
        return ref
```

### 2.3 金融领域Query扩展规则

**任务清单**:
- [ ] 定义FINANCIAL_QUERY_PATTERNS规则库
- [ ] 实现expand_financial_query函数
- [ ] 定义FINANCIAL_QUERY_TEMPLATES模板
- [ ] 实现generate_research_queries函数
- [ ] 集成到search_multi_query_impl

**规则示例**:

```python
FINANCIAL_QUERY_PATTERNS = {
    "AI": ["人工智能", "大模型", "LLM", "生成式AI", "机器学习"],
    "风险": ["风险", "挑战", "威胁", "问题", "隐患"],
    "监管": ["监管", "合规", "政策", "法规", "治理"],
    # ... 更多规则
}
```

### 2.4 本地测试MCP服务器

```bash
# 测试MCP服务器是否正常运行
uv run python ragflow_smart_mcp.py

# 设置环境变量测试
export RAGFLOW_API_URL="https://your-ragflow-instance.com"
export RAGFLOW_API_KEY="your-api-key"
export RAGFLOW_DATASET_ID="your-dataset-id"

# 运行测试
uv run python ragflow_smart_mcp.py
```

**验收标准**:
- [ ] MCP服务器启动无错误
- [ ] 工具列表正常加载 (3个工具)
- [ ] 能够连接RAGFlow API
- [ ] 能够返回检索结果

---

## 🔧 Phase 3: DeerFlow集成 (Day 2)

### 3.1 配置DeerFlow

**文件**: `/home/calvin/github/deer-flow/extensions_config.json`

```json
{
  "mcpServers": {
    "ragflow-smart": {
      "enabled": true,
      "type": "stdio",
      "command": "uv",
      "args": [
        "--directory",
        "/home/calvin/ragflow-smart-mcp",
        "run",
        "python",
        "ragflow_smart_mcp.py"
      ],
      "env": {
        "RAGFLOW_API_URL": "https://your-ragflow-instance.com",
        "RAGFLOW_API_KEY": "your-api-key",
        "RAGFLOW_DATASET_ID": "your-dataset-id",
        "RAGFLOW_VERIFY_SSL": "false"
      },
      "description": "Smart RAGFlow retrieval with time-split and multi-query strategies"
    }
  },
  "skills": {
    "smart-financial-research": {
      "enabled": true
    }
  }
}
```

**任务清单**:
- [ ] 复制extensions_config.example.json到extensions_config.json
- [ ] 配置ragflow-smart MCP服务器
- [ ] 设置环境变量 (RAGFLOW_API_URL, RAGFLOW_API_KEY)
- [ ] 启用smart-financial-research技能

### 3.2 创建DeerFlow研究技能

**文件**: `/home/calvin/github/deer-flow/skills/custom/smart-financial-research/SKILL.md`

**任务清单**:
- [ ] 创建skills/custom/smart-financial-research目录
- [ ] 编写SKILL.md (包含检索策略、工作流程、最佳实践)
- [ ] 定义工具使用指南
- [ ] 添加实际案例

**核心内容**:

```markdown
# 智能金融研究技能

你是一名专业的金融分析师,擅长使用**智能检索编排**能力。

## 核心能力

### 1. 时间分片检索
- 跨月份查询**必须**使用 `search_by_time_range`
- 每个月独立检索,并行执行
- 验证所有月份都有数据

### 2. 多Query并行检索
- 复杂概念使用 `search_multi_query`
- 同义词替换提升召回
- RRF融合结果

### 3. 子Agent协作
- 复杂研究分解为子任务
- 并行执行,最后综合

## 工作流程
1. 理解查询意图 (时间/地域/主题)
2. 选择检索策略
3. 执行检索
4. 验证召回完整性
5. 生成带溯源的报告
```

### 3.3 配置DeerFlow模型

**文件**: `/home/calvin/github/deer-flow/config.yaml`

**任务清单**:
- [ ] 复制config.example.yaml到config.yaml
- [ ] 配置支持长上下文的模型 (Claude 3.5 / DeepSeek V3)
- [ ] 启用thinking模式
- [ ] 配置子Agent并发

**配置示例**:

```yaml
models:
  - name: deepseek-v3
    display_name: DeepSeek V3
    use: langchain_deepseek:ChatDeepSeek
    model: deepseek-v3
    api_key: $DEEPSEEK_API_KEY
    supports_thinking: true
    max_tokens: 32000

# 启用子Agent
subagent:
  enabled: true
  max_concurrent: 5
```

### 3.4 启动DeerFlow

```bash
# 返回DeerFlow目录
cd /home/calvin/github/deer-flow

# 初始化Docker环境 (首次)
make docker-init

# 启动所有服务
make docker-start

# 查看日志
make docker-logs

# 访问
# 前端: http://10.1.9.133:18001
```

**验收标准**:
- [ ] 所有容器正常运行
- [ ] MCP工具成功加载 (在Gateway日志中确认)
- [ ] 可以访问Web界面
- [ ] 可以看到3个新的检索工具

---

## 🧪 Phase 4: 核心测试场景 (Day 3)

### 场景1: 季度行业分析 (时间分片验证)

**测试输入**:
```
"分析2024年Q2人工智能行业的发展趋势和市场表现"
```

**预期行为**:
1. Agent识别时间范围: 2024-04, 2024-05, 2024-06
2. 使用search_by_time_range并行检索3个月
3. 每月召回5-10条结果
4. 去重后得到12-25条不重复结果
5. 每条结果包含相似度+溯源信息

**验收标准**:
- [ ] 3个月都有数据返回
- [ ] 溯源信息完整率100%
- [ ] 总耗时 < 10秒
- [ ] 去重后结果数合理

**测试脚本**:

```bash
# 记录开始时间
time_start=$(date +%s)

# 执行测试 (在DeerFlow界面输入query)

# 记录结束时间
time_end=$(date +%s)
echo "耗时: $((time_end - time_start))秒"
```

### 场景2: 多Query语义召回提升

**测试输入**:
```
"研究金融科技在反欺诈领域的应用情况和技术方案"
```

**对比测试**:
- A组: 单query "金融科技反欺诈应用"
- B组: 多query自动扩展

**验收标准**:
- [ ] 召回率提升 > 30%
- [ ] 融合结果Top10相关度 > 0.7
- [ ] 总耗时 < 8秒

**记录数据**:
```
| 方案 | 召回数量 | 平均相似度 | 耗时 |
|-----|---------|-----------|-----|
| 单query | ? | ? | ? |
| 多query | ? | ? | ? |
| 提升 | ?% | ?% | ?秒 |
```

### 场景3: 复杂研究任务 (子Agent协作)

**测试输入**:
```
"全面分析2024年全球主要经济体对AI技术的监管政策变化"
```

**预期行为**:
1. Lead Agent识别地区: US, EU, China, UK
2. 分解为4个子Agent并行
3. 每个子Agent使用search_by_time_range(2024-01~12)
4. 综合生成对比报告

**验收标准**:
- [ ] 4个子Agent并行执行
- [ ] 每个地区召回12个月数据
- [ ] 总引用数 > 50条
- [ ] 溯源完整率100%
- [ ] 总耗时 < 60秒
- [ ] 报告结构清晰

### 场景4: 边界测试

**测试用例**:

1. **超长时间跨度**:
   ```
   "分析2020-2024年五年AI行业发展"
   ```
   预期: 60个月分解,不超时

2. **极端query组合**:
   ```
   "研究量子计算在金融领域的应用前景和风险"
   ```
   预期: 5个变体,相关度 > 0.6

3. **无数据月份**:
   ```
   "分析2025年AI行业趋势" (未来时间)
   ```
   预期: 明确提示数据缺失

---

## 📊 Phase 5: 性能基准测试

### 性能对比表

记录实际测试数据:

| 测试场景 | 单Query | 智能编排 | 提升幅度 |
|---------|---------|----------|---------|
| **Q2行业分析** | | | |
| 召回文档数 | __条 | __条 | __% |
| 跨月份覆盖 | __/__月 | __/__月 | __% |
| 溯源完整性 | __% | __% | __% |
| 响应时间 | __秒 | __秒 | __ |
| **多Query召回** | | | |
| 召回文档数 | __条 | __条 | __% |
| 语义相关度 | __ | __ | __% |
| 响应时间 | __秒 | __秒 | __ |
| **复杂研究任务** | | | |
| 总召回数 | __条 | __条 | __% |
| 地区覆盖 | __/__地区 | __/__地区 | __% |
| 报告质量 | __级 | __级 | __ |
| 总耗时 | __秒 | __秒 | __% |

---

## 🎯 Phase 6: 验收和优化

### V1 MVP验收清单

**功能完整性**:
- [ ] 时间分片检索可用
- [ ] 多query并行检索可用
- [ ] 智能时间分解可用
- [ ] 溯源信息100%完整
- [ ] 去重功能正常

**性能指标**:
- [ ] 跨3个月查询 < 10秒
- [ ] 跨6个月查询 < 20秒
- [ ] 多query(4个) < 8秒
- [ ] 复杂研究任务(4个子Agent) < 60秒

**质量指标**:
- [ ] 召回率提升 > 50%
- [ ] 跨月份覆盖 100%
- [ ] 溯源完整率 100%
- [ ] 去重后重复率 < 5%

**用户体验**:
- [ ] 报告格式清晰
- [ ] 溯源信息易读
- [ ] Agent交互流畅
- [ ] 错误提示友好

### 优化方向

**性能优化**:
- [ ] 添加月度结果缓存
- [ ] 实现增量更新策略
- [ ] 优化并发控制
- [ ] 添加请求重试机制

**功能增强**:
- [ ] LLM增强query生成
- [ ] 自适应时间分片粒度
- [ ] 可视化溯源链接
- [ ] 导出检索结果

---

## 📝 Phase 7: 文档和发布

### 文档任务

- [ ] 更新README.md (添加MCP服务器说明)
- [ ] 编写API文档 (工具使用指南)
- [ ] 记录测试结果
- [ ] 编写部署指南

### Git提交

```bash
# 查看变更
git status
git diff

# 添加文件
git add ragflow-smart-mcp/
git add skills/custom/smart-financial-research/
git add extensions_config.json
git add config.yaml

# 提交
git commit -m "feat: 添加智能检索编排系统

- 实现时间分片并行检索
- 实现多query语义召回
- 实现智能RRF融合
- 完整溯源支持(金融合规)
- 召回率提升50-100%

相关任务: #[issue号]"

# 推送到fork
git push my-fork feature/smart-retrieval-orchestration
```

### Pull Request

1. 访问你的fork: https://github.com/YOUR_USERNAME/deer-flow
2. 点击 "Compare & pull request"
3. 填写PR信息:

```
## 概述
实现Agent驱动的智能检索编排系统,解决RAGFlow跨月份召回率低的问题。

## 核心特性
- ✅ 时间分片: 并行检索每个月份
- ✅ 多query扩展: 语义变体并行召回
- ✅ 智能聚合: RRF融合 + 完整溯源
- ✅ 金融合规: 100%溯源完整性

## 测试结果
- 召回率提升: 50-100%
- 跨月份覆盖: 100%
- 响应时间: <10秒 (3个月)
- 溯源完整率: 100%

## 相关Issue
Closes #[issue号]
```

---

## 🔗 相关资源

- **计划文档**: `/home/calvin/.claude/plans/validated-prancing-cascade.md`
- **MCP协议**: https://modelcontextprotocol.io
- **DeerFlow文档**: https://deerflow.tech
- **RAGFlow文档**: https://ragflow.io

---

## 📅 时间规划

| 日期 | 上午 (9-12) | 下午 (14-18) | 产出 |
|------|------------|-------------|------|
| Day 1 | MCP服务器开发 | Query规则库 | 可运行的MCP工具 |
| Day 2 | DeerFlow技能 | 集成测试 | 端到端可用系统 |
| Day 3 | 核心测试场景 | 性能优化 | 测试报告+文档 |

---

## ✅ 当前状态

**环境准备**:
- [x] 当前分支: main
- [ ] Fork已创建
- [ ] 开发分支已创建

**开发进度**:
- [ ] Phase 1: 环境准备 (0%)
- [ ] Phase 2: MCP服务器开发 (0%)
- [ ] Phase 3: DeerFlow集成 (0%)
- [ ] Phase 4: 核心测试场景 (0%)
- [ ] Phase 5: 性能基准测试 (0%)
- [ ] Phase 6: 验收和优化 (0%)
- [ ] Phase 7: 文档和发布 (0%)

**下一步**:
1. 创建GitHub Fork
2. 创建开发分支
3. 开始MCP服务器开发

---

**开始实施吧! 🚀**
