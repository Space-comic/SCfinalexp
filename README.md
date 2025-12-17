# US-China Tech War Analysis Code
# 社会计算视角下中美核心科技领域对抗态势研究 - 源码库

本仓库包含了论文《社会计算视角下中美核心科技领域对抗态势实证研究》的数据采集与分析代码。项目主要通过挖掘美方智库（CNAS, CSET, CSIS）与主流媒体（Politico, VOA）的公开文本，分析其对华科技对抗的战略逻辑与舆论演化。

## 📂 文件说明

### 1. `scraper.py` (数据采集)
**功能**：多源异构网络爬虫。
- 支持从 `data_urls.txt` 读取链接列表。
- 针对不同来源（智库 vs 媒体）适配了不同的解析逻辑。
- 集成了 `curl_cffi` 库以模拟真实浏览器环境，突破 Politico 等网站的反爬限制。
- **输出**：生成 `us_think_tank_data.csv` 和 `us_mainstream_media_data.csv`。

### 2. `analysis.py` (数据分析与可视化)
**功能**：文本挖掘与社会网络分析（SNA）。
- **NLP处理**：包含文本清洗、停用词过滤、TF-IDF 关键词提取。
- **情感计算**：基于 TextBlob 的时间序列情感演化分析。
- **网络分析**：构建语义共现网络，计算节点中心性与社区划分。
- **可视化**：生成论文所需的高清 PDF 图表（情感趋势图、专家情感分布直方图、语义网络拓扑图）。

### 3. `data_urls.txt` (数据源)
**功能**：原始数据链接列表。
- 包含了 2025 年以来涉及中美芯片、AI、出口管制等议题的智库报告与新闻报道链接（约 100+ 条）。

## 🚀 快速开始

### 依赖安装
```bash
pip install pandas requests beautifulsoup4 curl_cffi networkx matplotlib seaborn textblob scikit-learn