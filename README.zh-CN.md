<div align="center">

# AutoAuthInstall

<p>基于 Python 与 PyQt 构建的轻量级 macOS 应用安装与授权图形化助手。</p>

<p>
<img src="https://img.shields.io/badge/Platform-macOS-000000?style=flat-square" alt="macOS"> <img src="https://img.shields.io/badge/UI-PyQt-3776ab?style=flat-square" alt="PyQt">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="License"></a>
</p>

<p><a href="README.md">English</a> · <strong>简体中文</strong></p>

</div>

---

## 项目简介

AutoAuthInstall 将 macOS 本地软件安装过程中常见的隔离属性清理、权限校验与安装流程封装为简洁直观的图形界面，免去繁琐终端命令。

## 核心特性

| 模块 / 能力 | 说明 |
|---|---|
| **图形化引导** | 基于 PyQt 打造的极简拖拽与向导界面，上手零门槛。 |
| **一键授权处理** | 自动化处理受信任本地软件的 macOS 隔离属性与安装检查。 |
| **成品直装包** | 支持直接从 GitHub Releases 下载免配置 macOS 可执行包。 |

## 快速开始

```bash
git clone https://github.com/ossmirror-ops/AutoAuthInstall.git
cd AutoAuthInstall
pip install -r requirements.txt
python main.py
```

## 安全披露

如发现安全漏洞，请参阅 [SECURITY.md](SECURITY.md) 或发邮件至 `security@ossmirror.org`。

## 开源协议

本项目基于 [MIT 许可证](LICENSE) 发布。Copyright &copy; 2026 [David Martinez (`@ossmirror-ops`)](https://github.com/ossmirror-ops) · [ossmirror.org](https://ossmirror.org)。
