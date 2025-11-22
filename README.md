## `ln -s` Replacement for Git Bash on Windows

```bash
ln() {
  # If no arguments or help requested, show normal ln help
  if [[ $# -eq 0 || "$1" == "-h" || "$1" == "--help" ]]; then
    command ln "$@"
    return
  fi

  # We only override when exactly "ln -s target linkname" (or "ln -sf ..." etc.) is used
  local opts=""
  local target=""
  local linkname=""

  # Parse options that ln understands (we only care about -s and -f here)
  while [[ $# -gt 0 ]]; do
    case "$1" in
    -s | --symbolic)
      opts="$opts $1"
      shift
      ;;
    -f | --force)
      opts="$opts $1"
      shift
      ;;
    -sf | -fs | -sF | -fS | -Sf | -FS)
      opts="$opts -s -f"
      shift
      ;; # combinations
    *)
      if [[ -z "$target" ]]; then
        target="$1"
      elif [[ -z "$linkname" ]]; then
        linkname="$1"
      else
        echo "ln: too many arguments" >&2
        return 1
      fi
      shift
      ;;
    esac
  done

  # If not creating a symbolic link, fall back to normal ln
  if [[ "$opts" != *" -s"* && "$opts" != *" --symbolic"* ]]; then
    command ln "$@"
    return
  fi

  # Must have target (and optionally linkname)
  if [[ -z "$target" ]]; then
    echo "ln: missing file operand" >&2
    return 1
  fi

  # If no linkname given, use basename of target (POSIX behavior)
  if [[ -z "$linkname" ]]; then
    linkname=$(basename "$target")
  fi

  # Convert Unix paths to Windows paths that cmd.exe understands
  local win_target=$(cygpath -w "$target")
  local win_linkname=$(cygpath -w "$linkname")

  # Remove existing link/folder if -f was used
  if [[ "$opts" == *" -f"* || "$opts" == *" --force"* ]]; then
    rm -rf "$linkname" 2>/dev/null || cmd //c rmdir "$win_linkname" 2>NUL
  fi

  # Create the junction/symlink via cmd.exe
  cmd //c mklink //D "$win_linkname" "$win_target" >/dev/null

  # Show success/failure like normal ln does
  if [[ $? -eq 0 ]]; then
    echo "'$linkname' -> '$target'"
  else
    echo "ln: failed to create symbolic link '$linkname': Permission denied or path issue" >&2
    return 1
  fi
}
```
