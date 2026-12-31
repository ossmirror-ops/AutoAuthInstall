<div align="center">

# AutoAuthInstall

<p>Lightweight macOS installation assistant with a clean PyQt GUI for streamlined app authorization.</p>

<p>
<img src="https://img.shields.io/badge/Platform-macOS-000000?style=flat-square" alt="macOS"> <img src="https://img.shields.io/badge/UI-PyQt-3776ab?style=flat-square" alt="PyQt">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="License"></a>
</p>

<p><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a></p>

</div>

---

## Overview

AutoAuthInstall wraps routine macOS quarantine attribute cleanup, permission checks, and local package installation steps into a clean, guided desktop interface.

## Key Features

| Capability | Description |
|---|---|
| **Guided GUI** | Drag-and-drop PyQt interface designed for quick local application onboarding. |
| **Quarantine Handling** | Simplifies standard Gatekeeper authorization steps for trusted local packages. |
| **Release Binaries** | Prebuilt macOS packages available directly from GitHub Releases. |

## Quick Start

```bash
git clone https://github.com/ossmirror-ops/AutoAuthInstall.git
cd AutoAuthInstall
pip install -r requirements.txt
python main.py
```

## Security

Please review [SECURITY.md](SECURITY.md) or email `security@ossmirror.org` for responsible disclosure.

## License

Distributed under the [MIT License](LICENSE). Copyright &copy; 2026 [David Martinez (`@ossmirror-ops`)](https://github.com/ossmirror-ops) · [ossmirror.org](https://ossmirror.org).
