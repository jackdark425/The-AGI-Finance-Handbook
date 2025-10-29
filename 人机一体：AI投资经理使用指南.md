# 人机一体：AI投资经理使用指南

## 目录
- [一、核心理念](#一核心理念)
- [二、系统架构](#二系统架构)
- [三、数据获取能力](#三数据获取能力)
- [四、分析决策流程](#四分析决策流程)
- [五、实战应用场景](#五实战应用场景)
- [六、风险控制体系](#六风险控制体系)
- [七、最佳实践建议](#七最佳实践建议)

---

## 一、核心理念

### 1.1 人机协同投资模式

AI投资经理不是替代人类决策，而是建立"人类智慧+机器智能"的协同工作模式：

- **人类角色**：战略制定、风险偏好设定、最终决策
- **AI角色**：数据收集、模式识别、方案生成、执行监控
- **协同优势**：突破人类信息处理极限，同时保留人性化判断

### 1.2 MCP技术栈价值

本系统基于26个MCP服务模块，构建了完整的投资分析工作流：

```
数据层 → 分析层 → 决策层 → 执行层 → 反馈层
  ↓        ↓        ↓        ↓        ↓
实时数据  智能分析  风险评估  自动化   持续学习
```

---

## 二、系统架构

### 2.1 六大核心能力模块

#### 模块一：全球金融数据中枢
| 服务名称 | 覆盖范围 | 核心功能 |
|---------|---------|---------|
| **mcp-server-akshare** | 中国市场全覆盖 | A股/期货/债券/宏观经济数据 |
| **alpha-vantage** | 全球市场119个工具 | 美股/外汇/加密货币/技术指标 |
| **aigroup-market-mcp** | 深度量化分析 | 分钟K线/资金流向/融资融券 |
| **PrimeMatrixData** | 企业深度调研 | 工商/司法/财务/知识产权 |
| **Tianyancha** | 风险情报网络 | 企业风险/专利信息/关联分析 |

#### 模块二：智能分析引擎
- **aigroup-openai-mcp**：三大AI分析师
  - Enterprise Insight Pro（企业分析）
  - FinWise Sprite（财经资讯）
  - ProfitPulse（财报洞察）
- **wolfram-llm-mcp**：高阶数学建模与科学计算

#### 模块三：可视化决策支持
- **mcp-server-chart-private**：20+专业图表（K线/资金流/技术指标）
- **markmap**：投资逻辑思维导图
- **excel**：自动化财务模型构建

#### 模块四：信息情报系统
- **amap-amap-sse**：地理商业智能（门店分布/物流路径）
- **aigroup-video-mcp**：视频资料智能解析（路演/发布会）
- **github**：开源技术公司评估

#### 模块五：文档处理工作流
- **pdf-reader-mcp** + **markitdown-mcp**：研报/财报智能提取
- **aigroup-mdtoword-mcp**：投资备忘录生成
- **mcp-pandoc-omni**：多格式报告转换

#### 模块六：自动化执行层
- **chrome-mcp-server**：Web数据采集（交易所公告/新闻监控）
- **playwright/puppeteer**：自动化回测与监控
- **windows-mcp**：本地应用协同（交易终端操作）

---

## 三、数据获取能力

### 3.1 中国市场数据矩阵（基于mcp-server-akshare）

#### A股全维度数据
```python
# 股票代码查询示例
{
  "function_name": "akshare_stock_info_a_code_name",
  "parameters": {}
}

# 历史行情获取
{
  "function_name": "akshare_stock_zh_a_hist",
  "parameters": {
    "symbol": "000001",
    "period": "daily",
    "start_date": "20230101",
    "end_date": "20231231"
  }
}
```

**可获取数据类型**：
- 日K/周K/月K线数据
- 复权价格处理
- 成交量/换手率/振幅
- 资金流向（主力/散户）
- 龙虎榜机构席位

#### 宏观经济指标
```python
{
  "function_name": "akshare_macro_china_gdp",
  "parameters": {}
}
```

**覆盖指标**：
- GDP/CPI/PPI/PMI
- 货币供应量（M0/M1/M2）
- 社融数据/Shibor利率
- 进出口数据/外汇储备

#### 期货与衍生品
```python
{
  "function_name": "akshare_futures_main_sina",
  "parameters": {
    "symbol": "IF2309",
    "start_date": "20230101"
  }
}
```

#### 债券市场
```python
{
  "function_name": "akshare_bond_zh_hs_cov_daily",
  "parameters": {
    "symbol": "sh010107"
  }
}
```

### 3.2 全球市场数据矩阵（基于alpha-vantage）

#### 美股深度数据
```json
{
  "symbol": "AAPL",
  "interval": "daily",
  "datatype": "json"
}
```

**119个工具覆盖**：
- 时间序列：1min/5min/15min/30min/60min/daily/weekly/monthly
- 技术指标：TA-Lib完整库（MACD/RSI/BOLL等）
- 基本面：财报三表/盈利数据/分红拆股
- 市场情绪：新闻情绪分析/内幕交易
- 衍生品：期权实时/历史数据

#### 加密货币与外汇
```json
{
  "from_currency": "BTC",
  "to_currency": "USD",
  "interval": "daily"
}
```

#### 大宗商品
- 能源：WTI/BRENT/天然气
- 金属：铜/铝
- 农产品：小麦/玉米/棉花/糖/咖啡

### 3.3 企业深度情报（PrimeMatrixData + Tianyancha）

#### 工商基础信息
```json
{
  "tool": "company_name",
  "blur_name": "阿里巴巴"
}
```

**可获取数据**：
- 精确企业名称/统一社会信用代码
- 法人/注册资本/成立日期
- 行业分类/经营范围
- 股东结构/持股比例

#### 风险情报网络
```json
{
  "tool": "risk_info",
  "company_name": "阿里巴巴网络技术有限公司"
}
```

**风险类型**：
- 司法诉讼/法院公告
- 失信被执行人
- 经营异常/税收违法
- 限制高消费/欠税公告

#### 知识产权资产
```json
{
  "tool": "ip_info",
  "company_name": "华为技术有限公司"
}
```

**包含信息**：
- 专利数量/类型/申请时间
- 商标注册/国际分类
- 著作权/软件著作权

---

## 四、分析决策流程

### 4.1 标准化投资研究流程

#### 第一步：行业全景扫描
```markdown
**任务目标**：快速构建行业认知框架

**数据来源组合**：
1. akshare_macro_china_gdp → 宏观经济背景
2. aigroup-market-mcp.finance_news → 行业新闻聚类
3. PrimeMatrixData.statistic_info → 行业企业分布

**输出物**：
- 行业增长曲线图（mcp-server-chart-private生成）
- 产业链思维导图（markmap生成）
- 政策环境分析报告（aigroup-mdtoword-mcp导出）
```

#### 第二步：标的筛选建模
```python
# 多维度筛选示例
筛选条件 = {
    "财务健康度": {
        "ROE": ">15%",
        "资产负债率": "<60%",
        "经营现金流": "持续为正"
    },
    "成长性指标": {
        "营收增速": ">20%",
        "净利润增速": ">15%"
    },
    "估值安全边际": {
        "PE-TTM": "<行业中位数",
        "PB": "<3"
    },
    "风险排除": {
        "司法风险": "无重大诉讼",
        "质押比例": "<30%"
    }
}

# 数据获取流程
1. akshare_stock_info_a_code_name → 获取全市场股票池
2. PrimeMatrixData.company_performance → 批量获取财务数据
3. Tianyancha.risk → 批量风险扫描
4. alpha-vantage.COMPANY_OVERVIEW → 补充美股对标公司
```

#### 第三步：深度尽职调查
```markdown
**研究清单**：

A. 财务分析（3年财报穿透）
   ├─ PrimeMatrixData.finance_info → 三表数据
   ├─ excel.excel_create_table → 财务模型构建
   └─ wolfram-llm-mcp → 趋势预测建模

B. 商业模式解构
   ├─ pdf-reader-mcp → 招股书/年报解析
   ├─ aigroup-video-mcp → 路演视频分析
   └─ aigroup-openai-mcp.Enterprise Insight Pro → 商业模式评估

C. 竞争格局研判
   ├─ PrimeMatrixData.shareholder_info → 股东关联分析
   ├─ github → 技术实力评估（开源公司）
   └─ amap → 线下网点分布分析

D. 风险穿透检查
   ├─ Tianyancha.risk → 司法风险
   ├─ PrimeMatrixData.risk_info → 经营风险
   └─ chrome-mcp-server → 舆情监控
```

#### 第四步：估值定价模型
```python
# 多模型交叉验证
估值方法 = {
    "DCF模型": {
        "数据源": "PrimeMatrixData.finance_info",
        "计算工具": "wolfram-llm-mcp",
        "参数": {
            "WACC": "行业均值",
            "永续增长率": "2-3%",
            "预测期": "5年"
        }
    },
    "相对估值": {
        "PE对比": "alpha-vantage同行业PE-TTM",
        "PB对比": "akshare行业PB中位数",
        "PEG": "成长性调整"
    },
    "资产价值": {
        "净资产": "PrimeMatrixData.balance_sheet",
        "重置成本": "行业设备价格指数"
    }
}

# 可视化输出
mcp-server-chart-private.generate_dual_axes_chart({
    "X轴": "时间",
    "Y轴1": "股价",
    "Y轴2": "估值中枢"
})
```

#### 第五步：投资方案生成
```markdown
**标准投资备忘录结构**：

# 投资标的：XXX股份（000001）
## 执行摘要
- 投资逻辑（3句话）
- 目标价位/预期收益率
- 风险提示（3条）

## 行业分析
[插入markmap思维导图]
- 产业链位置
- 市场空间测算
- 竞争格局矩阵

## 公司分析
[插入mcp-server-chart-private财务图表]
- 商业模式画布
- 核心竞争力
- 管理层评估

## 财务建模
[插入excel自动化模型]
- 历史财务分析
- 未来三年预测
- 敏感性分析

## 估值定价
[插入wolfram计算结果]
- DCF估值：XX元
- 相对估值：XX元
- 综合目标价：XX元

## 风险矩阵
| 风险类型 | 概率 | 影响 | 应对措施 |
|---------|------|------|---------|
| 政策风险 | 中 | 高 | 仓位控制 |
| 技术风险 | 低 | 中 | 持续跟踪 |

## 交易策略
- 建仓区间：XX-XX元
- 分批策略：3次建仓
- 止损位：-15%
- 止盈位：+30%/+50%

[由aigroup-mdtoword-mcp导出为Word文档]
```

### 4.2 动态监控与调仓机制

#### 实时监控看板
```python
# 每日自动化监控任务
监控项目 = {
    "价格预警": {
        "数据源": "aigroup-market-mcp.stock_data",
        "触发条件": ["跌破支撑位", "突破压力位"],
        "执行": "chrome-mcp-server发送通知"
    },
    "资金流向": {
        "数据源": "aigroup-market-mcp.money_flow",
        "关注指标": "主力净流入连续3日>5000万"
    },
    "公司公告": {
        "工具": "chrome-mcp-server",
        "监控源": ["交易所公告", "重大事项提示"],
        "关键词": ["业绩预告", "重组", "诉讼"]
    },
    "舆情风险": {
        "工具": "aigroup-market-mcp.hot_news_7x24",
        "关键词": ["负面新闻", "监管处罚"]
    }
}
```

#### 调仓决策树
```mermaid
graph TD
    A[持仓标的] --> B{基本面变化?}
    B -->|业绩低于预期| C[减仓50%]
    B -->|业绩符合预期| D{估值水平?}
    D -->|高估>30%| E[止盈减仓]
    D -->|合理估值| F{技术面?}
    F -->|跌破止损位| G[止损清仓]
    F -->|正常波动| H[持仓不动]
    B -->|业绩超预期| I{仓位水平?}
    I -->|<50%| J[加仓至满仓]
    I -->|>50%| H
```

---

## 五、实战应用场景

### 5.1 场景一：新能源车产业链投资

#### 研究路径
```markdown
**第一阶段：产业链全景图**
1. amap → 充电桩地理分布热力图
2. akshare_macro_china_gdp → 新能源车销量数据
3. markmap → 产业链上中下游思维导图

**第二阶段：核心标的筛选**
宁德时代（300750）深度分析：

├─ 财务数据
│  ├─ PrimeMatrixData.finance_info → 2020-2024财报
│  ├─ alpha-vantage.INCOME_STATEMENT → 特斯拉对标
│  └─ excel → 毛利率趋势模型
│
├─ 专利壁垒
│  ├─ Tianyancha.enterprisePatent → 电池技术专利分析
│  └─ github → 开源BMS系统研究
│
├─ 供应链分析
│  ├─ PrimeMatrixData.shareholder_info → 上游锂矿股东关联
│  └─ amap → 生产基地分布
│
└─ 竞争格局
   ├─ PrimeMatrixData.statistic_info → 同行业企业筛选
   └─ aigroup-market-mcp.finance_news → 竞争动态追踪

**第三阶段：估值与策略**
- wolfram-llm-mcp → DCF模型（WACC=8%）
- mcp-server-chart-private → 估值带图表
- aigroup-mdtoword-mcp → 投资备忘录导出
```

### 5.2 场景二：医药股财报季突击

#### 财报发布前（T-7天）
```python
# 预期管理
1. aigroup-market-mcp.company_performance → 获取业绩预告
2. alpha-vantage.EARNINGS_CALENDAR → 全球同类公司财报日历
3. aigroup-openai-mcp.ProfitPulse → AI预测财报关键指标
```

#### 财报发布后（T+0）
```python
# 快速解读流程（30分钟完成）
步骤1: pdf-reader-mcp → 提取财报关键数据
步骤2: excel → 自动生成同比/环比分析表
步骤3: mcp-server-chart-private → 可视化营收/利润/现金流
步骤4: aigroup-openai-mcp.ProfitPulse → AI财报解读
步骤5: chrome-mcp-server → 监控盘后交易异动
步骤6: aigroup-mdtoword-mcp → 生成决策报告
```

### 5.3 场景三：量化策略回测

#### 双均线策略示例
```python
# 策略逻辑
IF 5日均线上穿20日均线 THEN 买入
IF 5日均线下穿20日均线 THEN 卖出

# 数据获取
akshare_stock_zh_a_hist({
    "symbol": "000001",
    "period": "daily",
    "start_date": "20200101",
    "end_date": "20241231"
})

# 技术指标计算
alpha-vantage.SMA({
    "symbol": "000001",
    "interval": "daily",
    "time_period": 5
})

# 回测执行
playwright → 模拟交易执行
excel → 生成收益曲线
mcp-server-chart-private → 可视化回撤分析
```

### 5.4 场景四：跨境并购尽调

#### 目标公司：美股上市科技公司
```markdown
**数据收集矩阵**：

A. 财务健康度
   - alpha-vantage.BALANCE_SHEET → 资产负债表
   - alpha-vantage.CASH_FLOW → 现金流分析
   - wolfram-llm-mcp → 偿债能力模型

B. 技术资产评估
   - github → 开源项目活跃度/代码质量
   - alpha-vantage.INSIDER_TRANSACTIONS → 高管交易行为

C. 法律风险
   - chrome-mcp-server → SEC文件爬取
   - pdf-reader-mcp → 诉讼档案解析

D. 市场地位
   - alpha-vantage.NEWS_SENTIMENT → 媒体情绪分析
   - aigroup-market-mcp.finance_news → 行业新闻聚合

E. 估值谈判
   - alpha-vantage.COMPANY_OVERVIEW → 可比公司PE/PB
   - mcp-pandoc-omni → 多语言报告转换
```

---

## 六、风险控制体系

### 6.1 三层风控架构

#### 第一层：数据质量监控
```python
数据校验规则 = {
    "时效性检查": {
        "规则": "数据延迟<24小时",
        "工具": "aigroup-market-mcp.current_timestamp"
    },
    "完整性检查": {
        "规则": "关键字段非空率>95%",
        "示例": "财报三表数据完整性"
    },
    "一致性检查": {
        "规则": "多源数据交叉验证",
        "示例": "akshare vs alpha-vantage股价对比"
    }
}
```

#### 第二层：模型风险管理
```markdown
**防范措施**：
1. 多模型交叉验证（DCF + 相对估值 + 市场法）
2. 敏感性分析（wolfram-llm-mcp实现）
3. 历史回测（playwright自动化）
4. 极端情景压力测试
```

#### 第三层：交易风险控制
| 风险类型 | 监控指标 | 预警阈值 | 执行动作 |
|---------|---------|---------|---------|
| 单票集中度 | 个股仓位 | >30% | 强制减仓 |
| 行业集中度 | 行业仓位 | >50% | 禁止加仓 |
| 流动性风险 | 日均成交额 | <1000万 | 限制仓位 |
| 回撤风险 | 最大回撤 | >15% | 止损离场 |

### 6.2 智能预警系统

#### 配置示例
```json
{
  "预警规则": {
    "持仓异动": {
      "触发条件": "单日跌幅>7%",
      "数据源": "aigroup-market-mcp.stock_data",
      "执行": [
        "chrome-mcp-server发送邮件",
        "playwright截图盘面",
        "aigroup-openai-mcp分析原因"
      ]
    },
    "黑天鹅事件": {
      "监控源": [
        "aigroup-market-mcp.hot_news_7x24",
        "chrome-mcp-server舆情爬虫"
      ],
      "关键词": ["暴雷", "退市", "ST", "立案调查"],
      "执行": "立即清仓"
    },
    "财务造假信号": {
      "指标": [
        "应收账款/营收>30%",
        "经营现金流/净利润<0.5",
        "存货周转天数突增"
      ],
      "数据源": "PrimeMatrixData.finance_info",
      "执行": "列入观察池"
    }
  }
}
```

---

## 七、最佳实践建议

### 7.1 工作流标准化

#### 每日晨会流程（30分钟）
```markdown
**07:00-07:10** 宏观数据速览
- akshare_macro_china_gdp → 隔夜宏观数据
- alpha-vantage.TREASURY_YIELD → 美债收益率
- aigroup-market-mcp.finance_news → 重大新闻筛选

**07:10-07:20** 持仓诊断
- aigroup-market-mcp.money_flow → 主力资金动向
- chrome-mcp-server → 公告爬取
- mcp-server-chart-private → 技术形态分析

**07:20-07:30** 交易计划
- aigroup-openai-mcp.FinWise Sprite → AI投资建议
- markmap → 生成当日策略导图
- windows-mcp → 同步至交易终端
```

#### 周度深度研究（周末4小时）
```markdown
**阶段一：行业轮动分析**（1小时）
- akshare全行业涨跌幅排行
- PrimeMatrixData.statistic_info → 行业企业数量变化
- mcp-server-chart-private → 行业轮动热力图

**阶段二：个股深度挖掘**（2小时）
- 从300+候选池筛选5个深度研究标的
- 使用"四分析决策流程"完整执行
- 输出标准投资备忘录

**阶段三：组合再平衡**（1小时）
- excel → 组合收益归因分析
- wolfram-llm-mcp → 风险暴露测算
- 调整仓位配置
```

### 7.2 工具使用优先级

#### 高频使用（每日）
1. **aigroup-market-mcp**（实时行情+资讯）
2. **mcp-server-chart-private**（快速可视化）
3. **chrome-mcp-server**（信息采集）

#### 中频使用（每周）
4. **PrimeMatrixData**（企业深度调研）
5. **akshare**（周度数据更新）
6. **aigroup-openai-mcp**（AI分析报告）

#### 低频使用（按需）
7. **alpha-vantage**（全球市场对比）
8. **Tianyancha**（风险事件触发时）
9. **wolfram-llm-mcp**（复杂建模）

### 7.3 数据成本优化

#### API调用策略
```python
# 分级缓存机制
缓存策略 = {
    "静态数据": {
        "类型": ["公司基本信息", "行业分类"],
        "更新频率": "季度",
        "存储": "本地数据库"
    },
    "准静态数据": {
        "类型": ["财报数据", "股东信息"],
        "更新频率": "月度",
        "存储": "云端缓存"
    },
    "动态数据": {
        "类型": ["实时行情", "分钟K线"],
        "更新频率": "实时",
        "策略": "仅获取持仓+观察池标的"
    }
}

# 成本控制示例
每月API预算 = {
    "alpha-vantage": "免费版500次/天",
    "akshare": "无限制（开源）",
    "PrimeMatrixData": "1000次/月",
    "Tianyancha": "按需购买"
}
```

### 7.4 安全与合规

#### 数据安全
```markdown
**三不原则**：
1. 不存储敏感个人信息
2. 不分享API密钥
3. 不使用未授权数据源

**四必须**：
1. 必须加密存储本地数据
2. 必须定期备份研究成果
3. 必须遵守数据源使用条款
4. 必须标注数据来源
```

#### 交易合规
- 禁止内幕交易信号监控（chrome-mcp-server关键词过滤）
- 遵守持股比例信披要求
- 记录完整决策链路（审计追溯）

---

## 八、进阶优化方向

### 8.1 机器学习增强

```python
# 未来可集成模块
ML增强方案 = {
    "Alpha因子挖掘": {
        "数据源": "akshare + alpha-vantage",
        "算法": "LSTM时间序列预测",
        "工具": "wolfram-llm-mcp"
    },
    "财报异常检测": {
        "输入": "PrimeMatrixData.finance_info",
        "模型": "Isolation Forest",
        "输出": "造假概率评分"
    },
    "舆情情绪量化": {
        "数据": "aigroup-market-mcp.hot_news_7x24",
        "NLP模型": "情感分析+实体识别",
        "应用": "事件驱动策略"
    }
}
```

### 8.2 知识图谱构建

```markdown
**企业关系网络**：
- 使用neo4j-memory存储企业实体关系
- 节点类型：公司/高管/股东/供应商/客户
- 关系类型：控股/任职/交易/诉讼/合作

**查询示例**：
"找出宁德时代的三级上游供应商中，
与特斯拉有直接合作关系且未上市的企业"
```

### 8.3 自动化交易接口

```python
# 模拟交易示例（需券商API支持）
交易信号 = {
    "条件": "5日线上穿20日线 AND 主力净流入>5000万",
    "执行": {
        "工具": "windows-mcp",
        "操作": "打开交易终端 → 输入代码 → 市价买入"
    },
    "风控": {
        "最大单笔": "总资产的10%",
        "止损位": "-8%"
    }
}
```

---

## 九、常见问题排查

### Q1: 数据获取失败
```markdown
**排查步骤**：
1. 检查网络连接（chrome-mcp-server测试）
2. 验证API密钥有效性
3. 确认请求频率未超限
4. 查看timeout配置（建议120秒）
5. 尝试更换数据源（akshare ↔ alpha-vantage）
```

### Q2: 图表生成错误
```markdown
**常见原因**：
- 数据格式不符合要求 → 使用excel预处理
- 时间序列缺失 → 补全缺失值
- 数值范围过大 → 对数坐标轴
```

### Q3: AI分析结果不准确
```markdown
**改进措施**：
1. 提供更详细的上下文信息
2. 使用多个AI工具交叉验证
3. 人工审核关键结论
4. 建立反馈机制优化提示词
```

---

## 十、附录

### A. 快速启动检查清单
- [ ] 安装uv包管理器
- [ ] 配置mcp_settings.json
- [ ] 获取必要API密钥（Alpha Vantage/天眼查等）
- [ ] 测试chrome-mcp-server连接
- [ ] 运行akshare测试脚本
- [ ] 创建本地数据存储目录

### B. 推荐学习资源
- **量化投资**：《量化投资：策略与技术》
- **财务分析**：《财务报表分析与股票估值》
- **Python金融**：《Python金融大数据分析》
- **MCP协议**：官方文档 modelcontextprotocol.io

### C. 社区与支持
- GitHub Issues：各MCP服务器问题反馈
- Discord频道：MCP开发者社区
- 知乎专栏：量化投资实战案例

---

## 结语

AI投资经理系统的核心价值在于：

1. **信息优势**：突破人类信息处理带宽限制
2. **效率提升**：从7天研究周期压缩到7小时
3. **纪律执行**：消除情绪化决策
4. **持续进化**：知识图谱不断累积

**但请记住**：
> 工具再强大，也只是人类智慧的延伸。
> 最终的投资决策权，永远属于你自己。

**风险提示**：本指南仅供学习参考，不构成投资建议。市场有风险，投资需谨慎。

---

文档版本：v1.0
最后更新：2025年10月
维护者：aigroup研究团队
适用对象: 金融类分析师、交易员