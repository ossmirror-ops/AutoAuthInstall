# AutoAuthInstall

[![Platform](https://img.shields.io/badge/Platform-macOS-000000?style=flat-square)](https://github.com/ossmirror-ops/AutoAuthInstall)
[![Python](https://img.shields.io/badge/Python-PyQt-3776ab?style=flat-square)](https://www.python.org/)
[![Maintainer](https://img.shields.io/badge/Maintainer-%40ossmirror--ops-10b981?style=flat-square)](https://github.com/ossmirror-ops)

Lightweight macOS installation assistant featuring a clean PyQt GUI for streamlined application authorization and deployment.

## Overview

AutoAuthInstall provides a visual desktop interface on macOS to simplify quarantine removal, permission verification, and local application installation steps without requiring repetitive terminal commands.

## Key Features

- **Visual Workflow**: Drag-and-drop and guided GUI actions built with Python and PyQt.
- **Streamlined Authorization**: Automates standard macOS Gatekeeper / quarantine attribute checks for trusted local packages.
- **Standalone Distribution**: Available as a packaged macOS binary via [GitHub Releases](https://github.com/ossmirror-ops/AutoAuthInstall/releases).

## Quick Start

```bash
git clone https://github.com/ossmirror-ops/AutoAuthInstall.git
cd AutoAuthInstall
pip install -r requirements.txt
python main.py
```

## Maintainer

Maintained by [David Martinez (`@ossmirror-ops`)](https://github.com/ossmirror-ops) · [ossmirror.org](https://ossmirror.org)
