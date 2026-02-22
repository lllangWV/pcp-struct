# PROJECT_NAME

This repository is to be used as a template for Python projects.

## Init Repository

First you must init the repository. Follow these steps.

### 1. Install Pixi Package Manager

**Linux & MacOS**

```bash
curl -fsSL https://pixi.sh/install.sh | sh
source ~/.bashrc
```

or with wget

```bash
wget -qO- https://pixi.sh/install.sh | sh
source ~/.bashrc
```

**Windows**

With powershell. Make sure you are in administrator mode.

```bash
powershell -ExecutionPolicy ByPass -c "irm -useb https://pixi.sh/install.ps1 | iex"
```

or there is an install [here](https://pixi.sh/latest/installation/#__tabbed_1_2)

### 2. Running the init task

With pixi installed you can now run the init task. This will prompt you through steps to record metadata information about the project like the `PROJECT_NAME`, `PKG_NAME`, `PROJECT_DESCRIPTION`, `AUTHORS_LIST`, and `GITHUB_OWNER`. It will then modify these throughout the repository.

```bash
pixi run init
```

## Post Init Information

### Type checking

We are using `basedpyright` to enforce type checking. It is highly recommended to set up your IDE with the basedpyright extension so you can see these errors in your IDE. Your IDE will then tell you what is the issue by highlighting it. To resolve these I would listen to their suggestion to try to solve it yourself or try AI to help you solve it. This will feel annoying at first, but it helps you write better code.

The configurations for `basedpyright` are found in `pyrightconfig.json`. For your repo, you are more than welcome to change these settings. Some issues just can't be resolved too easily (This is usually when a variable is a generic type of variable), so you can ignore them by using `# type:ignore`.

### Tasks

There are many other tasks that can be used to help with your package such as linting, tests, builds, bumping version, and releases. You can list them with `pixi task list` and execute them with `pixi run {TASK_NAME}`. These are defined in `pixi.toml`

Here are some notable ones:

| Task Name       | Description                                              | Example Usage                   |
|-----------------|----------------------------------------------------------|---------------------------------|
| init            | Initialize project with metadata prompt                  | `pixi run init`                 |
| release         | Run the project release script                           | `pixi run release`              |
| bump            | Bump patch version                                       | `pixi run bump`                 |
| build-release   | Build a release with hatch                               | `pixi run build-release`        |
| test            | Run all tests                                            | `pixi run -e dev test`          |
| test-all        | Run all tests with parallel execution                    | `pixi run -e dev test-all`      |
| test-specific   | Run a specific test with pytest                          | `pixi run -e dev test-specific` |
| test-torch-gpu  | Check PyTorch GPU environment info                       | `pixi run test-torch-gpu`       |
| lint            | Run all linters/formatters on src and tests              | `pixi run -e lint lint`         |
| lint-src        | Run linters/formatters on src/**/*.py                    | `pixi run -e lint lint-src`     |
| lint-tests      | Run linters/formatters on tests/**/*.py                  | `pixi run -e lint lint-tests`   |
| ruff-format     | Format code with ruff                                    | `pixi run -e lint ruff-format`  |
| ruff-lint       | Lint and fix Python code with ruff                       | `pixi run -e lint ruff-lint`    |
| toml-format     | Format TOML files with taplo                             | `pixi run -e lint toml-format`  |
| toml-lint       | Lint TOML files with taplo                               | `pixi run -e lint toml-lint`    |
| typecheck       | Type check Python with basedpyright (silent output)      | `pixi run -e lint typecheck`    |
| typecheck-raw   | Type check Python with basedpyright (full output)        | `pixi run -e lint typecheck-raw`|
| typos           | Check for typos in the codebase                          | `pixi run -e lint typos`        |
| dprint-fmt      | Format with dprint                                       | `pixi run -e lint dprint-fmt`   |
| dprint-check    | Check formatting with dprint                             | `pixi run -e lint dprint-check` |
| actionlint      | Lint GitHub Actions workflows                            | `pixi run -e lint actionlint`   |
| bump-changelog  | Update CHANGELOG.md with git-cliff                       | `pixi run -e docs bump-changelog`|
| git-cliff-init  | Initialize git-cliff configuration                       | `pixi run -e docs git-cliff-init`|

### Environments

We have also defined a preset of virtual environments to use. These can be used with your choice of IDE.

To use them in pixi:

```bash
# Installs the virtual environment to .pixi/envs/{ENV}
pixi install -e {ENV}

pixi run -e {ENV} python -m release.py

# Creates a terminal shell with the environment
pixi shell -e {ENV}
```

Here is the list of the virtual environments.

| Environment | Features                                    | Example Usage                                              |
|-------------|---------------------------------------------|------------------------------------------------------------|
| default     | `dev`, `pytest`                             | `pixi run {task}`, `pixi shell`                            |
| docs        | `docs`                                      | `pixi run -e docs {task}`, `pixi shell -e docs`            |
| lint        | `lint`, `pytest`, `dev`                     | `pixi run -e lint {task}`, `pixi shell -e lint`            |
| dev         | `lint`, `pytest`, `dev`, `PKG_NAME`         | `pixi run -e dev {task}`, `pixi shell -e dev`              |

### Devcontainers

If you are working with VSCode or Cursor, we have Dev containers set up with a developer environment with useful extensions and packages installed. To use it you will need Docker installed and then install the `Dev Containers` Extension. Then in the lower left corner of your IDE you can press the `open remote window` button and open the folder in the container.

## Claude Code Marketplace

This project is optimized for use with [Claude Code](https://docs.anthropic.com/en/docs/claude-code). We recommend installing plugins from the [ccmarket](https://github.com/lllangWV/ccmarket) marketplace for enhanced development workflows.

### Installing the Marketplace

Add the marketplace to Claude Code:

```bash
/plugin marketplace add lllangWV@ccmarket
```

Then explore available plugins:

```bash
/plugin
```

### Recommended Plugins

#### cc-ext (Core Extensions)

The most useful plugin providing essential slash commands and subagents:

**Slash Commands:**
- `/commit` - Create git commits with proper formatting
- `/research_codebase` - Research and understand the codebase
- `/create_plan` - Create detailed implementation plans
- `/implement_plan` - Implement plans from the plans directory
- `/describe_pr` - Generate comprehensive PR descriptions
- `/create_workspace` - Set up a new workspace
- `/create_handoff` - Create handoff documents for session transfer
- `/resume_handoff` - Resume work from a handoff document

**Subagents:**
- `codebase-analyzer` - Analyze codebase implementation details
- `codebase-locator` - Locate files and components relevant to a task
- `codebase-pattern-finder` - Find similar implementations and usage examples
- `web-search-researcher` - Research topics using web search

#### ralph (Automated Workflows)

Plugin with slash commands, hooks, and agents for running automated development loops:

- **Research to Specs**: Start from an initial prompt, research the codebase, and generate specifications
- **Spec to Implementation Plan**: Research the codebase using specs to generate an implementation plan todo list
- **Implementation Loop**: Research the codebase, pick the highest priority item, and implement it
- **Oneshot Loop**: Execute the entire workflow from research to implementation in a single loop

#### Other Useful Plugins

- **pdf** - Work with PDF documents
- **ms-office** - Handle Microsoft Office files (docx, xlsx, pptx)
- **web-dev** - Web development tools and utilities
- **manim** - Create mathematical animations
- **dev-tools** - General development utilities
- **data** - Data processing and analysis tools
- **design** - Design and visualization tools
