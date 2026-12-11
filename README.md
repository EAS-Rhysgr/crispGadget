# crispGadget

![CI](https://img.shields.io/github/actions/workflow/status/EAS-Rhysgr/crispGadget/ci.yml?branch=main&label=CI) ![Python](https://img.shields.io/badge/python-3.9+-blue) ![License](https://img.shields.io/github/license/EAS-Rhysgr/crispGadget?color=blue) ![Version](https://img.shields.io/badge/version-0.9.4-green)

A fast, type-annotated CLI utility built with Click and Rich. crispGadget automates repetitive text-processing workflows -- read a file, apply transformations (trim, uppercase, enumerate lines), and write results. Configurable via YAML config files with a plugin-ready architecture.

## Features

- Cross-platform: tested on Linux, macOS, and Windows
- YAML configuration file support for reusable processing pipelines
- Pytest test suite with coverage for core processing logic
- Click-based CLI with --input, --output, --config, and --verbose options
- Stdin support for piping: `cat data.txt | crispGadget --output -`
- Full type annotations with mypy/pyright compatibility

## Prerequisites

- Python 3.9 or higher
- pip or pipx for installation

## Installation

```bash
pip install crispGadget
# or
pipx install crispGadget
# or from source
git clone https://github.com/EAS-Rhysgr/crispGadget.git
cd crispGadget && pip install -e .
```

## Usage

```bash
# Process a file with default settings
crispGadget --input data.txt --output result.txt

# Use a YAML config file and verbose logging
crispGadget --config config.yaml --verbose

# Pipe from stdin
cat data.txt | crispGadget --output -

# Show help and version
crispGadget --help
crispGadget --version
```

The processing pipeline reads each line, trims whitespace, optionally uppercases, and adds line numbers:
```
0001 | Hello World
0002 | Foo Bar
```

## Project Structure

```
crispGadget/
├── src/crispGadget/
│   ├── __init__.py
│   └── cli.py
├── tests/
│   └── test_cli.py
├── pyproject.toml
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
pytest
# with coverage report
pytest --cov=src --cov-report=term-missing
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the GPL-3.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 yuki silva.
