# Bash Scripting

- Start scripts with `set -euo pipefail` to fail fast on errors.
- Quote variables: `"$var"` prevents word-splitting surprises.
- Use `mktemp` for temporary files and clean up with `trap`.
- Check required commands exist with `command -v` before using them.
- Run ShellCheck on scripts that matter.
