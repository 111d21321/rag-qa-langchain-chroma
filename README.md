# RAG QA System (LangChain + Chroma)

## 简介
基于 LangChain 与 Chroma 向量数据库构建的 RAG（Retrieval-Augmented Generation）智能问答系统，支持上传 PDF 文档并进行精准问答，提供 Streamlit Web 界面。

## 功能
- PDF 文档上传与解析
- 文本分割与向量化入库（Chroma）
- 基于相似度检索 + 大模型生成回答（RAG）
- Streamlit 简易 Web 界面交互

## 技术栈
- Python
- LangChain
- Chroma
- Streamlit
## 快速开始

### 1. 安装依赖
```bash
pip install -r requirements.txt
```

### 2. 配置环境变量（示例）
如果你使用 OpenAI / 其他平台的模型，请在本地设置 API Key（按你的实际情况改变量名）：

```bash
# Windows PowerShell
$env:OPENAI_API_KEY="你的key"

# macOS / Linux
export OPENAI_API_KEY="你的key"
```

### 3. 运行
```bash
streamlit run app.py
```

## 截图
你可以把截图放到 assets/ 目录，然后在这里展示：

![demo](assets/ui.png)
## 项目亮点
- 优化 Prompt 模板和文本分割策略
- 在测试集上准确率达到 82%
- 支持文档问答的可视化交互体验

## 快速开始
### 1. 安装依赖
```bash
pip install -r requirements.txt
```

### 2. 运行项目
```bash
streamlit run app.py
```

## 目录结构（示例）
```text
.
├─ app.py
├─ requirements.txt
├─ data/
└─ assets/
```

## 截图
你可以在这里放项目运行截图，方便面试官快速了解效果。

## 备注
如涉及数据或 API Key，请通过环境变量或配置文件注入，避免上传敏感信息。
