# AutoRepo-Doc-Agent 🤖📝

AutoRepo-Doc-Agent is an open-source, multi-agent AI system designed to automatically analyze codebases, trace logic flows, and generate comprehensive, high-quality documentation.

## 🚀 Features
* **Multi-Agent Architecture:** Utilizes Reader, Writer, and Reviewer agents to ensure documentation accuracy and prevent LLM hallucinations.
* **Long-Chain Reasoning:** Cross-file execution path tracing to understand complex architectures, not just isolated functions.
* **Automated PR Generation:** Automatically pushes generated `README.md` and API docs directly to your repository via Pull Requests.

## 🧠 Core Logic Flow
1. **Repository Parsing:** The Reader Agent ingests the AST and traces function calls across multiple directories.
2. **Context Synthesis:** Complex dependency graphs are summarized and passed to the Writer Agent.
3. **Verification:** The Reviewer Agent cross-checks the generated Markdown against the original code to ensure 100% fidelity.

## 🛠️ Quick Start
*(Coming soon: Full installation instructions and local deployment scripts)*

## 📄 License
MIT License