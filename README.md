# pyagent-runbook-gen

> Operational runbook generator from monitoring rules, incident patterns, and deployment configurations

## Installation

```bash
pip install pyagent-runbook-gen
```

Or run directly:

```bash
python -m runbook_gen.cli target/
```

## Quick Start

```python
from runbook_gen import RunbookGen

tool = RunbookGen()
result = tool.analyze("path/to/target")
print(tool.report())
```

## CLI Usage

```bash
# Basic analysis
runbook-gen ./src/

# JSON output
runbook-gen ./src/ --format json

# Verbose mode with output file
runbook-gen ./src/ --verbose --output report.md --format markdown

# Limit findings
runbook-gen ./src/ --max-items 50
```

## Features

- **AI-Powered Analysis**: Uses intelligent pattern recognition to detect issues
- **Multiple Output Formats**: Text, JSON, and Markdown reporting
- **CLI & Library**: Use as command-line tool or import as Python library
- **Configurable**: Customize behavior through config dict or CLI args
- **Extensible**: Override `_process` and `_analyze_file` for custom logic

## API Reference

### `RunbookGen(config=None)`

Main class for runbook-gen operations.

**Parameters:**
- `config` (dict, optional): Configuration options
  - `verbose` (bool): Enable verbose logging
  - `output_format` (str): Default output format (text|json|markdown)
  - `max_items` (int): Maximum findings to collect
  - `timeout` (int): Operation timeout in seconds

### `analyze(target, **kwargs)`

Run analysis on target file or directory.

**Returns:** `Dict[str, Any]` with findings, summary, and metadata.

### `report(output_format=None)`

Generate report from collected results.

## License

MIT License - Part of [PyAgent](https://github.com/everything-is-oke/pyagent-runbook-gen)

## Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request
