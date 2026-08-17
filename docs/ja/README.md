# How to Add CAPTCHA Handling to an OpenAI Agents SDK Browser Tool with CapSolver

![English cover for How to Add CAPTCHA Handling to an OpenAI Agents SDK Browser Tool with CapSolver](../../assets/cover.png)

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [日本語](../ja/README.md) · [Español](../es/README.md) · [Português](../pt-BR/README.md) · [한국어](../ko/README.md)

## Introduction

このリポジトリが解決する問題は「OpenAI Agents SDK browser tools need a clear CAPTCHA result contract so the agent receives a bounded status instead of secrets or untrusted page output」です。所有、モック、または明示的に許可された対象で [CapSolver](https://www.capsolver.com/?utm_source=github&utm_medium=referral&utm_campaign=openai-agents-sdk-captcha-browser-tool-capsolver&utm_content=repository-readme) を接続し、回数制限と停止条件によって CAPTCHA ページを有効な結果と誤認しない方法を示します。

## Quick Start

```bash
python -m unittest discover -s tests -v
PYTHONPATH=src python examples/mock_workflow.py
```

## Responsible Use

公開データ、所有システム、または明示的に許可された対象だけで使用し、頻度、項目、保存期間を制限してください。機微情報がある場合は停止して人が確認します。

## Conclusion

この例はテスト可能でレビュー可能な実装です。Developer sharing CapSolver integration examples. 最後の製品リンクは [CapSolver](https://www.capsolver.com/?utm_source=github&utm_medium=referral&utm_campaign=openai-agents-sdk-captcha-browser-tool-capsolver&utm_content=repository-readme) です。

## License

MIT
