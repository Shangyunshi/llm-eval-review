# LLM Evaluation Hub

> A comprehensive, structured, and continuously updated repository for Large Language Model (LLM) evaluation benchmarks, methodologies, and real-world application metrics.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 🎯 Mission

Systematically organize LLM evaluation resources across **academic benchmarks** and **business-oriented assessments**, covering text, multimodal, agent, and code capabilities.

## 📁 Repository Structure

```
llm-evaluation-hub/
├── README.md                          # Project overview & navigation
├── framework.md                       # Evaluation taxonomy & design principles
├── general-capabilities/              # General capability benchmarks
│   ├── knowledge.md                   # Knowledge & understanding
│   ├── reasoning.md                   # Reasoning & logic
│   ├── coding.md                      # Code generation & understanding
│   ├── multilingual.md                # Multilingual capabilities
│   ├── safety-alignment.md            # Safety & alignment
│   └── tool-use.md                    # Tool use & function calling
├── task-specific/                     # Task-oriented evaluations
│   ├── office-productivity.md         # PPT, document, Excel generation
│   ├── customer-service.md            # Customer service & support
│   ├── creative-writing.md            # Creative writing & content
│   ├── search-qa.md                   # Search & question answering
│   └── agent-tasks.md                 # Agent task completion
├── domain-specific/                   # Vertical domain evaluations
│   ├── healthcare.md                  # Medical & healthcare
│   ├── legal.md                       # Legal & compliance
│   ├── finance.md                     # Finance & economics
│   ├── education.md                   # Education & tutoring
│   └── scientific-research.md         # Scientific research
├── methodology/                       # Evaluation methodologies
│   ├── evaluation-design.md           # How to design evaluations
│   ├── metrics-glossary.md            # Metrics & definitions
│   └── human-vs-automated.md          # Human eval vs automated eval
└── templates/                         # Templates for new entries
    ├── benchmark-template.md          # Standard benchmark entry
    └── checklist.md                   # Contribution checklist
```

## 🏗️ Framework Overview

Our evaluation taxonomy uses **three orthogonal dimensions**:

| Dimension | Description | Examples |
|-----------|-------------|----------|
| **Capability Type** | What the model can do | Knowledge, reasoning, coding, multimodal |
| **Application Scenario** | Where it's applied | Customer service, PPT generation, medical diagnosis |
| **Evaluation Nature** | How it's measured | Academic benchmark, product test, user study |

Each evaluation entry contains standardized fields:
- **Method**: How the evaluation is conducted
- **Dimensions**: What aspects are measured
- **Rationale**: Why this design was chosen
- **Source Team**: Who created and maintains it
- **Accessibility**: Public dataset / Application required / Internal only
- **Status**: Active / Stalled / Deprecated

## 🚀 Quick Start

### For Researchers
Browse [`general-capabilities/`](./general-capabilities/) for the latest academic benchmarks with paper references and reproducible datasets.

### For Practitioners
Browse [`task-specific/`](./task-specific/) and [`domain-specific/`](./domain-specific/) for business-oriented evaluation frameworks and industry case studies.

### For Contributors
See [`templates/benchmark-template.md`](./templates/benchmark-template.md) and [`CONTRIBUTING.md`](./CONTRIBUTING.md) for contribution guidelines.

## 📊 Current Statistics

| Category | Count | Last Updated |
|----------|-------|--------------|
| General Capabilities | 6 subcategories | 2026-06 |
| Task-Specific | 5 subcategories | 2026-06 |
| Domain-Specific | 5 subcategories | 2026-06 |

## 📜 License

MIT License - see [LICENSE](./LICENSE) for details.

## 🤝 Contributing

We welcome contributions! Please read our [Contributing Guide](./CONTRIBUTING.md) before submitting pull requests.

---

**Maintained by**: [Your Name/Organization]  
**Last Updated**: 2026-06-03
