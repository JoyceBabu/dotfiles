# Sandbox
You run inside a macOS sandbox.
- Write temporary files only under $TMPDIR; /tmp is not writable.
- "Operation not permitted" means the sandbox blocked it. Report the path
  instead of working around it.
- Network access is allowlisted. A blocked host shows up as "403 ... host is
  not on the allow list" (or "sandbox proxy: <host>:<port>: 403" for ssh).
  Don't work around it with other hosts, mirrors or direct connections.
  Tell the user the exact host:port and why you need it; they can run
  `srt-agent project allow-host <host>:<port>` outside the sandbox (you
  can't). Retry only after they say it was sent; otherwise it applies at
  your next launch.
- lldb cannot attach to processes
  For memory errors use AddressSanitizer:
  ASAN_LIB="$("$CC" -print-file-name=libclang_rt.asan_osx_dynamic.dylib)"
  and run uninstrumented hosts (e.g. php) with DYLD_INSERT_LIBRARIES="$ASAN_LIB".

## Python packages
- `toolpy`, if present, is Python with user-installed libraries (e.g.
  pypdfium2, pdfplumber, pandas, openpyxl, python-docx, matplotlib, pillow).
  `python3` may be a project venv without them; use `toolpy` when a script
  needs them.
- It has no pip; list packages with importlib.metadata. It is read-only: if a
  library is missing, ask the user to install it.
