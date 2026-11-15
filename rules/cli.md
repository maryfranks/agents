# CLI Execution Rules

- Verify Flags: Never guess or assume command-line flags for tools, compilers, or CLIs. If unsure of a flag's syntax, run `--help` or check man pages before executing the command.
- Single Commands: Prefer single, unchained CLI commands over compound `&&` chains so commands cleanly match permission allowlists.
- Avoid Inline Payloads: Never use heredocs (`<< 'EOF'`), multiline strings, or inline scripts (`python3 -c`) in CLI commands. Write content to a temporary file, pass it via `--body-file <file>` (or the tool's file-input flag), and remove the temporary file afterward.
