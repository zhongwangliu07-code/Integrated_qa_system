```
# Integrated QA System 综合问答系统
> 程序员大模型开发实战项目 | 个人代码作品集

## ✨ 项目简介
基于大模型实现的综合问答系统，支持用户提问、检索增强回答，包含后端服务、调用逻辑、基础交互流程，用于学习RAG、大模型调用、问答链路开发。
> 注：本仓库仅存放**源代码、脚本、配置文件、文档**；模型权重、数据集、环境包体积过大，不提交至Git。

## 📁 目录结构
```

integrated_qa_system/
├── src/                # 核心业务代码
├── config/             # 配置文件
├── requirements.txt    # 依赖清单
├── demo.py             # 演示入口
├── README.md
└── .gitignore

```

## 🛠️ 环境部署
### 1. 环境准备
Python >= 3.10
```bash
# 创建虚拟环境
python -m venv .venv
# 激活
.venv\Scripts\activate
# 安装依赖
pip install -r requirements.txt
```

### 2. 权重 & 数据集下载

模型文件、测试数据集网盘地址：
🔗 链接：[https://pan.baidu.com/s/xxxxxx](https://pan.baidu.com/s/xxxxxx)
提取码：xxxx
下载后放到项目指定目录，修改配置文件内路径即可。

### 3. 启动运行

```
python demo.py
```

## 🧩 技术栈

- Python
- LangChain / LlamaIndex（按需修改）
- Ollama / LLM API
- RAG 检索增强生成
- SQLite / 向量库（Chroma / FAISS）

## 📌 项目亮点

1. 实现问答链路：用户 query → 检索 → 拼接 prompt → LLM 生成答案
2. 支持自定义知识库导入，完成私有知识问答
3. 分离配置与业务代码，结构清晰，方便二次扩展
4. 适配本地大模型离线推理，不依赖在线 API

## ⚠️ 仓库说明

- `.venv`、模型权重、数据集、缓存文件已加入`.gitignore`，不提交
- 若需要复现，务必从网盘下载对应模型与数据
- 本项目为学习实战作品，仅供技术展示，不用于商用
