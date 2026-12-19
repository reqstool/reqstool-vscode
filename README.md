[![Marketplace](https://img.shields.io/visual-studio-marketplace/v/reqstool.reqstool?style=for-the-badge&logo=visualstudiocode)](https://marketplace.visualstudio.com/items?itemName=reqstool.reqstool)
[![Commit Activity](https://img.shields.io/github/commit-activity/m/reqstool/reqstool-vscode?label=commits&style=for-the-badge)](https://github.com/reqstool/reqstool-vscode/pulse)
[![GitHub Issues](https://img.shields.io/github/issues/reqstool/reqstool-vscode?style=for-the-badge&logo=github)](https://github.com/reqstool/reqstool-vscode/issues)
[![License](https://img.shields.io/github/license/reqstool/reqstool-vscode?style=for-the-badge&logo=opensourceinitiative)](https://opensource.org/license/mit/)

# reqstool for VS Code

Requirements traceability for developers and AI agents, from requirement to code to passing test, inside VS Code.

The extension connects VS Code to the [reqstool](https://reqstool.github.io) language server. Hover an annotated identifier to see its requirement, jump to definitions, read diagnostics and browse the requirements outline.

## Install

Install **reqstool Support** from the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=reqstool.reqstool) or [Open VSX](https://open-vsx.org/extension/reqstool/reqstool), or run:

```bash
code --install-extension reqstool.reqstool
```

You can also install the `.vsix` from the [latest release](https://github.com/reqstool/reqstool-vscode/releases/latest).

The extension needs reqstool. It uses the one on your `PATH`, or installs its own copy if Python 3 is available. To install reqstool yourself:

```bash
pipx install reqstool
```

## Use

1. Open a folder that contains a `requirements.yml`.
2. Pick a server source when the extension asks. Run **reqstool: Select Server Source** to change it later.
3. Hover an identifier annotated with `@Requirements` or `@SVCs`, or open the reqstool view in the activity bar.

To run a specific reqstool, set the server command in `settings.json`:

```json
{
  "reqstool.serverCommand": ["reqstool", "--log", "DEBUG", "lsp"]
}
```

Commands: **reqstool: Refresh** and **reqstool: Select Server Source**.

Supported languages: Python, Java, JavaScript, TypeScript, JSX, TSX and YAML. Requires VS Code 1.150.0 or later.

## Documentation

Settings, server commands and troubleshooting are on the [VS Code extension page](https://reqstool.github.io/reqstool-vscode/).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
