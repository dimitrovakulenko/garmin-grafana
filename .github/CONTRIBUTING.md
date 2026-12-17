# Contributing to Pulseboard

Thank you for considering contributing to **Pulseboard**! Your support helps enhance this open-source project.

> [!IMPORTANT]
This project is carefully built and maintained by humans, and builds on Garmin-Grafana by [@arpanghosh8453](https://github.com/arpanghosh8453). While you are welcome to use AI tools for convenience, please ensure you fully understand change and its impact before you submit. Because all pull requests are manually vetted, we kindly ask that you thoroughly test your build before opening a PR. Reviewing broken or poorly understood AI-generated code takes significant time, so your effort in providing high-quality, tested contributions is deeply appreciated!

## Table of Contents

* [Getting Started](#getting-started)
* [How to Contribute](#how-to-contribute)
  * [Reporting Bugs](#reporting-bugs)
  * [Suggesting Enhancements](#suggesting-enhancements)
  * [Submitting Pull Requests](#submitting-pull-requests)
* [Code Style Guidelines](#code-style-guidelines)
* [Project Structure](#project-structure)
* [Community and Support](#community-and-support)
* [License](#license)

## Getting Started

Clone Pulseboard and use the [setup and validation guide](../docs/pulseboard.md).

```sh
git clone https://github.com/dimitrovakulenko/oura-garmin-grafana-mcp.git
cd oura-garmin-grafana-mcp
```

## How to Contribute

### Reporting Bugs

If you encounter any bugs or issues:

* **Search existing issues:** Before creating a new issue, check if it has already been reported.
* **Create a detailed issue:** If it's a new bug, open an issue with the following details:

  * **Title:** Brief and descriptive.
  * **Description:** Detailed explanation of the bug.
  * **Steps to Reproduce:** How can we replicate the issue?
  * **Expected Behavior:** What did you expect to happen?
  * **Screenshots:** If applicable.
  * **Environment:** OS, Python version, Docker version, etc.

### Suggesting Enhancements

We welcome suggestions to improve the project:

* **Check existing feature requests:** Ensure your idea hasn't been proposed already.
* **Open a new issue:** Provide a clear and concise description of the enhancement, its benefits, and any potential drawbacks.

### Submitting Pull Requests

We appreciate your efforts to improve the project. Contributions are always apprciated but if you are planning to develop a new feature that does not exist or improve one that you find useful, please open an issue first to make sure we are on the same page before you start investing your time. This way, the communication stays clear and the feature would integrate to the codebase smoother.

Please test the code execution before opening an PR request and include a message in the PR request description that you have tested the new code. It saves the review time.

[!IMPORTANT]
For significant changes, it's always advised to discuss them via an issue before starting work.

## Code Style Guidelines

Please maintain the existing code flow and check examples when implementing a similar one. It will preserve consistancy and readablity.

## Project Structure

Understanding the repository layout:

```
oura-garmin-grafana-mcp/
├── .github/               # GitHub-specific files (e.g., issue templates)
├── Extra/                 # Additional scripts and resources
├── Grafana_Dashboard/     # Pre-configured Grafana dashboards
├── Grafana_Datasource/    # Grafana data source configurations
├── src/garmin_grafana/    # Main application source code
├── .gitignore             # Git ignore rules
├── Dockerfile             # Docker configuration
├── README.md              # Project overview and instructions
├── compose-example.yml    # Docker Compose example
├── easy-install.sh        # Installation script
├── pyproject.toml         # Project metadata and dependencies
└── uv.lock                # Locked dependencies
```

## Community and Support

Join our community to collaborate and seek assistance:

* **Pulseboard:** Find the project on [GitHub](https://github.com/dimitrovakulenko/oura-garmin-grafana-mcp).
* **Reddit:** Participate in conversations on [r/Garmin](https://www.reddit.com/r/Garmin)

## License

This project is licensed under the [BSD-3-Clause License](../LICENSE). By contributing, you agree that your contributions will be licensed under this license. You will be attributed for your contribution.

---

We appreciate your interest in contributing to Pulseboard. Your efforts help make this project better for everyone!

---

