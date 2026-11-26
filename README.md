# jq-on-Windows

Here are the steps. Easiest first.

**Option A — winget (built into Windows 10/11, nothing to set up):**

1. Open PowerShell.
2. Run:
   ```powershell
   winget install jqlang.jq
   ```
3. If it asks you to accept source agreements, type `Y`.
4. **Close and reopen PowerShell** so the updated PATH takes effect.
5. Verify:
   ```powershell
   jq --version
   ```
   You should see something like `jq-1.7.1`.

**Option B — Scoop (nice if you install CLI tools often):**

```powershell
# one-time: install Scoop itself
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
irm get.scoop.sh | iex
# then
scoop install jq
```

**Option C — Chocolatey (if you already have choco):**

```powershell
choco install jq -y
```

**Option D — Manual (no package manager, or winget is blocked on the corporate network):**

1. Go to the jq releases page: `https://github.com/jqlang/jq/releases/latest`
2. Download `jq-windows-amd64.exe`.
3. Make a folder like `C:\Users\iodhiambo1\bin`, move the file there, and rename it to `jq.exe`.
4. Add that folder to your PATH for this session:
   ```powershell
   $env:Path += ";C:\Users\iodhiambo1\bin"
   ```
   To make it permanent, add the folder under **Settings → Edit environment variables for your account → Path**.
5. Verify with `jq --version`.

Once it's in, test it against your endpoint:

```powershell
curl.exe -s http://172.76.234.6:8388/actuator/health | jq
```

A couple of notes:
- If `jq` isn't recognized right after installing, it's almost always the PATH not being refreshed — open a fresh PowerShell window.
- On the corporate network, if `winget` can't reach its source, fall back to the manual download (Option D).

Want me to add jq (install + the readable-output pipe) to the doc?
