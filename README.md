# RAG QA System (LangChain + Chroma)
RAG QA 系统（LangChain + Chroma）

## 简介
基于 **LangChain** 与 **Chroma** 向量数据库构建的 RAG（Retrieval-Augmented Generation）智能问答系统，支持上传 **PDF 文档**并进行精准问答，提供 **Streamlit Web 界面**。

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

## 项目亮点
- 优化 Prompt 模板与文本分割策略
- 在测试集上准确率达到 **82%**
- 支持文档问答的可视化交互体验

## 快速开始

### 1. 克隆项目
```bash
git clone https://github.com/111d21321/rag-qa-langchain-chroma.git
cd rag-qa-langchain-chroma
```

### 2. 安装依赖
```bash
pip install -r requirements.txt
```

### 3. 配置环境变量（按需）
如果你使用 OpenAI / 其他平台模型，请在本地设置 API Key（根据你实际情况修改变量名）：

```bash
# Windows PowerShell
$env:OPENAI_API_KEY="你的key"

# macOS / Linux
export OPENAI_API_KEY="你的key"
```

### 4. 运行
> 如果你的入口文件不是 app.py，请把下面命令里的 app.py 改成你的实际入口文件名。

```bash
streamlit run app.py
```

## 目录结构（示例）
> 你后续可以按你的真实目录结构更新这里。

```text
.
├─ app.py
├─ requirements.txt
├─ data/
└─ assets/
   └─ ui.png
```

## 截图
把截图放到 `assets/ui.png`，然后 README 会自动显示：

![demo](assets/ui.png)

## 备注
- 如涉及数据或 API Key，请使用环境变量或配置文件注入，避免上传敏感信息。
- 如数据集/文档不便公开，可在 README 说明“数据不便公开，但可提供演示”。
