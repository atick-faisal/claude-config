<!-- TEMPLATE — delete this block when instantiating.

     Copy to runbooks/<YYYY-MM-DD>-<TASK-ID>-<what-runs>.md in the research repo.
     Written by /runbook. runbooks/ is git-ignored, and a runbook is never
     deleted: it is the only record of exactly what was pasted on the server.

     A runbook is PowerShell the human pastes into the Windows GPU server over
     RDP, where only text crosses (guidelines/research.md). Every log the run
     writes comes back in one paste through the Bundle section.

     STEPS — one `## <N>. <step-title>` per step, numbered from 1. Each one:

       - names its log `logs\$D-$TASK-<what-ran>.txt`. The Bundle section
         gathers exactly the `.txt` and `.csv` files in logs\ named
         `<date>-$TASK-*`, so a file named any other way never comes back;
       - wraps its commands in `& { ... } 2>&1 | Tee-Object $log`. The block
         goes in as one paste and everything it prints, errors included,
         lands in the one log;
       - starts with `Write-Provenance -Command`, a function in the server's
         PowerShell profile that every existing runbook uses, and ends with
         the FINISHED line, which gives the record its wall clock;
       - copies a results CSV it wants back into
         `logs\$D-$TASK-<what-ran>.csv`, so the Bundle section carries it;
       - sits inside the `if ($RUNBOOK -ne ...) { ... } else { ... }` guard,
         with every line in the else branch. Server windows stay open for
         days, and one that skipped this runbook's step 0 still holds an
         older $D, $TASK and run variables: on 2026-12-03 that sent a whole
         run's logs out under another task's name. The guard has to wrap the
         step: the console runs a pasted block line by line, so a `throw` on
         its first line would not stop the lines after it.

     Steps that run at once go in separate windows. Each window pastes step 0
     first, even one already open, and the step says so.

     BREVITY — the human scans for the commands, so outside the code blocks a
     step holds only, in this order:
       - its heading;
       - `**Before:** ...` — only if the human must act first (push, open a
         new window, free a GPU). Omit the line otherwise;
       - one line, `<what-it-does> · <duration>`: a single short clause and a
         time such as `~45 s`, `~2 h` or `time unknown`;
       - the code block;
       - `**Go/no-go:** ...` — only if a later step depends on this output:
         the output to check, and "if not, skip to Bundle". Omit otherwise.
     No other prose: no "what this runs" paragraph, no expected output that
     gates nothing, no warning that asks for no action.

     BUNDLE — copy the section verbatim. Its PowerShell writes the bundle
     format, and skills/log-experiment/unbundle.py reads it. That script's
     docstring is the spec, and `encode` in test_unbundle.py is the same
     writer in Python. Change all three together or none of them.

     Body placeholders after this block is deleted: <what-runs>, <TASK-ID>,
     <yyyy-mm-dd>, <server-repo-path>, <git-sha>, <order>, <total-time>,
     <run-variables>, <N>, <step-title>, <before>, <what-it-does>, <duration>,
     <go-no-go>, <what-ran>, <command>.
-->

# Runbook — <what-runs> (<TASK-ID>)

`<yyyy-mm-dd>` · server repo `<server-repo-path>` · needs `<git-sha>` or later
**Order:** <order — e.g. "one window: 0 → 1 → 2 → Bundle"; name parallel windows> · total <total-time>

---

## 0. Setup — every window, even one already open

**Before:** `git push` on the Mac.
Pulls the code and sets the run variables · a few seconds

```powershell
cd <server-repo-path>
git pull
git log -1 --oneline        # expect <git-sha> or later

$RUNBOOK = '<yyyy-mm-dd>-<TASK-ID>-<what-runs>'   # every step refuses to run without this exact value
$D    = Get-Date -Format yyyy-MM-dd
$TASK = '<TASK-ID>'
New-Item -ItemType Directory -Force logs | Out-Null
<run-variables — paths, seeds and devices the steps share. Omit the line when there are none.>
```

---

## <N>. <step-title>

<before — `**Before:** ...`, only if the human must act first; else omit the line.>
<what-it-does> · <duration>

```powershell
if ($RUNBOOK -ne '<yyyy-mm-dd>-<TASK-ID>-<what-runs>') { Write-Warning "This window's step 0 is '$RUNBOOK', not this runbook's. Paste this runbook's step 0, then this step again." } else {
    $log = "logs\$D-$TASK-<what-ran>.txt"
    & {
        Write-Provenance -Command "<command>"
        <command>
        "=== FINISHED $(Get-Date -Format 'yyyy-MM-dd HH:mm:ss zzz') ==="
    } 2>&1 | Tee-Object $log
}
```

<go-no-go — `**Go/no-go:** ...`, only if a later step depends on this output; else omit the line.>

---

## Bundle — after every step printed FINISHED

Joins every log into one block and copies it · a few seconds

```powershell
& {
    if (-not $RUNBOOK -or -not $D -or -not $TASK) { throw 'Paste step 0 into this window first: $RUNBOOK, $D and $TASK are not all set.' }
    "Bundling $TASK for runbook $RUNBOOK. If that is not the runbook you just ran, stop and paste its step 0."
    $logs  = (Get-Item logs).FullName   # .NET resolves relative paths against its own directory, not $PWD
    $files = @(Get-ChildItem $logs -File | Where-Object {
        $_.Name -like "????-??-??-$TASK-*" -and $_.Extension -in '.txt', '.csv' -and $_.Name -notlike '*-bundle.txt'
    } | Sort-Object Name)
    if (-not $files) { throw "No logs\????-??-??-$TASK-* files to bundle." }

    $token = [guid]::NewGuid().ToString('N')
    $sha   = [Security.Cryptography.SHA256]::Create()
    $out   = @("=== BUNDLE v1 $token files=$($files.Count) ===")
    foreach ($f in $files) {
        # ReadAllText honours a byte-order mark and reads UTF-8 otherwise. Get-Content on
        # PowerShell 5.1 would read a BOM-less UTF-8 CSV as ANSI, and Tee-Object there writes UTF-16.
        $text  = [IO.File]::ReadAllText($f.FullName).Replace("`r`n", "`n")
        $lines = $text.Length - $text.Replace("`n", '').Length
        $hash  = [BitConverter]::ToString($sha.ComputeHash([Text.Encoding]::UTF8.GetBytes($text))).Replace('-', '').ToLowerInvariant()
        $out  += "--- BEGIN $token lines=$lines sha256=$hash $($f.Name) ---"
        $out  += $text
        $out  += "--- END $token ---"
        '{0,8} lines  {1}' -f $lines, $f.Name
    }
    $out   += "=== END BUNDLE $token ==="
    $bundle = ($out -join "`n") + "`n"

    [IO.File]::WriteAllText("$logs\$D-$TASK-bundle.txt", $bundle, [Text.UTF8Encoding]::new($false))
    Set-Clipboard -Value $bundle
    ''
    "Copied $($files.Count) files. On the Mac, from the repo root:"
    "  pbpaste > logs/$D-$TASK-bundle.txt"
    "then in Claude Code: /log-experiment logs/$D-$TASK-bundle.txt"
}
```

**After:** on the Mac, run the two lines it printed.

If `/log-experiment` refuses the bundle, copy it again on the server, then save it again on the Mac:

```powershell
Set-Clipboard -Value ([IO.File]::ReadAllText((Get-Item "logs\$D-$TASK-bundle.txt").FullName))
```
