# minamilist

a small, quiet, native code editor in Rust. GPU text rendering, no web view, no fuss

**[writeup](https://sheheryar.xyz/minamilist/)** · [status](docs/STATUS.md) · [design decisions](docs/adr/) · [all my projects](https://sheheryar.xyz/projects)

## What is it?

most editors these days are a browser in a trench coat. minamilist is a native window ([winit](https://github.com/rust-windowing/winit)) with text drawn on the GPU ([wgpu](https://wgpu.rs/) + [glyphon](https://github.com/grovesNL/glyphon)), and a writing surface that stays out of ur way.

u get the essentials, locally: fast Unicode editing, syntax highlighting, project search, a command palette, running Python with one key, and a real terminal. version 1.0.5 is the current stable release.

## Features

**in the editor right now:**

- rope-backed, Unicode-safe editing ([ropey](https://github.com/cessen/ropey)) with multi-cursor operations and bounded undo history
- incremental [Tree-sitter](https://tree-sitter.github.io/) highlighting for Rust, Python, JavaScript, TypeScript, Go, C and C++
- find a project file, command palette, find in file
- native file dialogs, clipboard, mouse and keyboard selection, and a prompt before u lose unsaved changes
- **F5 runs ur Python file**: it saves, runs it with `python3`, and shows stdout, errors, time and exit code in an output panel without freezing the editor
- an integrated shell in the project folder (a real pseudo-terminal), with streaming output
- file name, unsaved state and cursor position in the window title

**built and tested as libraries, but no panel in the editor yet:**

- [LSP](https://microsoft.github.io/language-server-protocol/) and [DAP](https://microsoft.github.io/debug-adapter-protocol/) clients (language servers and debuggers)
- argument-safe Git operations
- settings that are only written after u explicitly apply them, with a change journal
- provider-neutral code assistance: repository retrieval and multi-file proposals that u review before anything is applied

## Running it

u need Rust 1.88 or newer and what [winit](https://github.com/rust-windowing/winit) and [wgpu](https://wgpu.rs/) need. on Linux thats the Wayland or X11 dev libraries and a Vulkan-capable graphics stack.

```sh
cargo run --release -p apex-cli -- [FILE | DIRECTORY]
```

open a folder and u get an untitled buffer with that folder as the project root. open a file and its folder is the root. with nothing, it uses the current folder. new files dont have to exist yet:

```sh
cargo run --release -p apex-cli -- hello.py
```

type ur program, press `F5`, and it saves and runs it. or try the example:

```sh
target/release/minamilist examples/hello.py
```

press ``Ctrl/Cmd+` `` for the shell. Escape gives focus back to the editor without closing it.

```text
the minamilist IDE

Usage: minamilist [OPTIONS] [FILE | DIRECTORY]

Options:
  -h, --help       Print help
  -V, --version    Print version
```

## Keys

| Key | Action |
| --- | --- |
| `Ctrl/Cmd+P` | Find a project file |
| `Ctrl/Cmd+Shift+P` | Open the command palette |
| `Ctrl/Cmd+O` | Open a file with the native dialog |
| `Ctrl/Cmd+S` | Save the active file |
| `Ctrl/Cmd+Shift+S` | Save As with the native dialog |
| `Ctrl/Cmd+F` | Find text in the active file |
| `Ctrl/Cmd+A/C/X/V` | Select all, copy, cut, or paste |
| `Ctrl/Cmd+Z` | Undo |
| `Ctrl/Cmd+Shift+Z` or `Ctrl+Y` | Redo |
| `Ctrl/Cmd+Left/Right` | Move by word |
| `Ctrl/Cmd+Home/End` | Move to document edge |
| `F5` or `Ctrl/Cmd+R` | Save and run the active Python file |
| `Shift+F5` | Stop the active Python process |
| `Ctrl/Cmd+J` | Toggle the output panel |
| ``Ctrl/Cmd+` `` | Toggle and focus the integrated terminal |
| `Escape` in terminal | Return focus to the editor |
| `Ctrl+C` in terminal | Interrupt the foreground command |
| `Ctrl/Cmd+Shift+C` in terminal | Copy the terminal transcript |
| `Escape` | Close a palette |

untitled buffers open a native Save As dialog the first time u save. closing or replacing a modified file asks if u want to save, discard, or cancel.

## How its built

the crates are split by job, so the editor core can be tested without a window. the `apex-*` names are old internal names, the app and the binary are called `minamilist`.

```mermaid
flowchart TD
  CLI["apex-cli<br/>(the minamilist binary)"] --> UI["apex-ui<br/>winit + wgpu + glyphon"]
  CLI --> CORE["apex-core<br/>rope buffers, commands, project, workspace"]
  UI --> CORE
  UI --> SYN["apex-syntax<br/>incremental Tree-sitter"]
  UI --> TERM["apex-term<br/>pseudo-terminal"]
  LSP["apex-lsp"]:::lib
  DAP["apex-dap"]:::lib
  GIT["apex-git"]:::lib
  SET["apex-settings"]:::lib
  AI["apex-ai<br/>retrieval + reviewed edits"]:::lib
  classDef lib stroke-dasharray: 4 4
```

*dashed = tested library, not wired into the UI yet*

the reasons behind the big choices are written up as ADRs in [`docs/adr/`](docs/adr/): [native Rust workspace](docs/adr/0001-native-rust-workspace.md), [wgpu + glyphon renderer](docs/adr/0002-wgpu-glyphon-renderer.md), [incremental Tree-sitter](docs/adr/0003-incremental-tree-sitter.md), [LSP client](docs/adr/0004-lsp-subprocess-client.md), [DAP client](docs/adr/0005-dap-client.md), [terminal and Git](docs/adr/0006-terminal-and-git.md), [AI provider and review loop](docs/adr/0007-ai-provider-and-review-loop.md) and [settings consent](docs/adr/0008-settings-consent.md).

## Verify

```sh
cargo fmt --all -- --check
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
cargo build --release --workspace
```

the core tests include a roughly 4.8 MB rope buffer.

## To be implemented

- panels for Git, the debugger, language tooling and reviewed edits (the libraries are done)
- tabs and split panes
- packaged release binaries. for now, build it with Cargo

## License

[MIT](LICENSE). for distribution and support, see the [production handoff](docs/PRODUCTION.md).

## Contact

if u have any questions [email me](mailto:hello@sheheryar.xyz) or open an issue :)

---

[home](https://sheheryar.xyz) · [all projects](https://sheheryar.xyz/projects) · [repository](https://github.com/hexa3/minamilist)
