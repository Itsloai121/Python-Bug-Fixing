# Open-Source Debugging & Problem Solving Portfolio

## About This Repository

This repository is a collection of **real-world debugging and problem-solving work** completed on open-source projects.

Each project starts with an existing bug, issue, or technical problem reported by an open-source project. I investigate the problem, reproduce the behavior, identify the root cause, implement a solution, and verify the result with appropriate tests.

The purpose of this repository is to document the **complete debugging process**, rather than simply showing the final code.

## What Each Project Contains

Each case study is organized around the same workflow:

```text
Reported Issue
      ↓
Problem Reproduction
      ↓
Root Cause Analysis
      ↓
Implementation / Fix
      ↓
Regression Testing
      ↓
Verification
      ↓
Pull Request / Contribution
```

A typical project contains:

```text
project/
├── README.md
├── before/
│   └── original_project.py
├── after/
│   └── fixed_project.py
└── tests/
    └── test_bug.py
```

### `before/`

Contains the original version of the code and documents the behavior before the fix.

### `after/`

Contains my modified version with the implemented solution.

### `tests/`

Contains regression tests or reproduction tests used to verify that the reported problem is actually resolved.

### `README.md`

Documents the issue, investigation, root cause, solution, testing process, and final result.

## My Goal

The goal of this repository is to build a **verifiable portfolio of real debugging and software problem-solving experience**.

Rather than creating artificial projects specifically for a portfolio, I want to work with real open-source codebases and real problems reported by their maintainers and contributors.

I am particularly interested in:

* Bug fixing
* Debugging
* Root-cause analysis
* Python and C/C++ development
* Runtime and logic errors
* Memory and resource problems
* Performance issues
* Testing and regression prevention
* Code quality and optimization
* Open-source contributions

## Why This Repository Exists

A portfolio should demonstrate more than the ability to write code.

It should demonstrate the ability to:

> **Understand an existing codebase → identify a real problem → reproduce it → determine why it happens → implement a reliable fix → prove that the fix works.**

Whenever possible, each project will include a link to the **original GitHub issue and my resulting pull request**, providing an independent way to verify the work.

## Transparency

All work in this repository is based on existing open-source projects and their respective issues.

The original project and its maintainers retain ownership of their code. My contribution is documented separately so that the difference between the original implementation and my changes is clear.

This repository is intended as a **technical portfolio and learning record**, while also demonstrating practical debugging and problem-solving ability.
