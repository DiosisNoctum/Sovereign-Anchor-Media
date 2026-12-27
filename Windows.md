# Windows guide

Start Docker Desktop in Linux containers mode. In File Explorer, open the extracted folder with **Start-Here.cmd** in it. Type **powershell** in the address bar and press Enter. Copy one command at a time. Keep keys, passphrases and customer information out of the terminal.

If Docker Desktop is already installed, verify the engine first. [Docker’s Windows requirements](https://docs.docker.com/desktop/setup/install/windows-install/) list specific Windows 10 editions and servicing conditions. Windows 10 Home is outside the listed Windows 10 editions. A working install on another machine does not certify this laptop. Use a supported, serviced host for long-term use. The offline storyboard file opens without Docker.

## First visit

1. Extract the whole ZIP. Keep the folders together. Open **Start-Here.cmd**. First launch may need internet to download both Docker images.
2. Wait for the studio to open at [127.0.0.1 on port 15891](http://127.0.0.1:15891/). The n8n editor stays private. If blocked, check the local Docker context and port conflicts below.
3. Start in rehearsal. Try **Storyboard ideas**, choose a shot and select **Run sample**. Approve the sample and simulate the result. No account is required.
4. Open **Settings → Finish setup** when ready. Refer to [Connections](Connections.md) for the optional account-specific steps.

## Back up and restore

Pause work, finish active requests and lock Settings. With the console running, use **Back-Up.cmd**. A successful backup appears as a dated .sam file under **Local-backups**. Copy it to a protected location outside the project. A .partial file is incomplete. The backup includes the saved projects, working copy, usage counters, media and encrypted setup. Its other contents are readable. Keep your passphrase separately.

The offline storyboard and optional engineering lab have separate storage. Export offline projects as JSON from the studio. Save checklist notes and clip scorecards separately. The supplied n8n definitions are rebuilt from the package. The backup does not include a separately edited n8n database or provider accounts.

On a fresh machine, extract the same release and open Docker Desktop. Before the first launch, create a folder named **Local-backups** beside **Start-Here.cmd**. Put one trusted backup in that folder and name the file **Restore.sam**. Run **Restore.cmd** and then **Start-Here.cmd**. Reopen the saved run and compare its receipt to the source. Existing data blocks restore. Keep the original installation intact until verified.

## If the browser does not open

The launcher expects a local Docker Desktop Windows named pipe, the Linux engine and Docker Compose. Verify the intended context with `docker context show` and inspect running services with `docker compose -f compose.pilot.yaml ps -a`. Check local ports with `Get-NetTCPConnection -LocalPort 15891,15892 -ErrorAction SilentlyContinue`. Leave any unfamiliar process running until you know who owns it. Avoid volume removal or factory reset. If Docker is unavailable, open **Sovereign-Anchor-Demo.html** in Edge or Chrome.

## PowerShell commands

These commands match the in-app guide. Opening a provider page does not generate content. The test command creates fictional local runs. Backup, restore and stop act on this installation.

### Get started

**Find an extracted download**

This lists matching project folders under Downloads. If nothing appears, extract the ZIP first.

```powershell
Get-ChildItem -LiteralPath (Join-Path $HOME 'Downloads') -File -Filter 'Start-Here.cmd' -Depth 3 | Select-Object -ExpandProperty DirectoryName
```

**Open PowerShell in the right folder**

In File Explorer, open the folder with Start-Here.cmd. Click the address bar, type powershell and press Enter. This command checks the location.

```powershell
Test-Path -LiteralPath '.\Start-Here.cmd'
```

**Check Windows and memory**

The console uses the Docker Linux engine. Cloud providers handle image and video work.

```powershell
Get-CimInstance -ClassName Win32_OperatingSystem | Select-Object Caption,Version,BuildNumber,OSArchitecture,TotalVisibleMemorySize
```

**Check WSL**

Use this if Docker Desktop reports a Linux subsystem problem.

```powershell
wsl.exe --status
```

**Start Docker Desktop**

Wait until Docker Desktop reports that the engine is running.

```powershell
Start-Process -FilePath (Join-Path $env:ProgramFiles 'Docker\Docker\Docker Desktop.exe')
```

**Check the Docker engine**

Look for linux and a version number. A connection error means the engine has not started.

```powershell
docker version --format '{{.Server.Os}} {{.Server.Version}}'
```

**Check Compose**

Docker Compose starts the app and its private copy of n8n.

```powershell
docker compose version
```

**Open the studio**

Run this from the extracted project folder. The first launch downloads the required containers.

```powershell
.\Start-Here.cmd
```

**Open Settings and finish setup**

This starts the console if needed and opens the setup form.

```powershell
.\Finish-Setup.cmd
```

**Check service health**

The setup service should exit with code 0. The engine and gateway should report healthy.

```powershell
docker compose -f compose.pilot.yaml ps -a
```

### OpenRouter

**Open the API keys page**

Use a dedicated key with a spending limit. Paste the key only into the masked field in Settings.

```powershell
Start-Process 'https://openrouter.ai/settings/keys'
```

**Check credits and billing**

Check available credit before any paid run. Opening the page does not buy credits.

```powershell
Start-Process 'https://openrouter.ai/settings/credits'
```

**Find a writing model**

Use a model that supports structured outputs. The default is already filled in.

```powershell
Start-Process 'https://openrouter.ai/openai/gpt-4.1-mini'
```

**Check the default image model**

Use a character reference or create a still from your prompt.

```powershell
Start-Process 'https://openrouter.ai/microsoft/mai-image-2.7'
```

**Check Seedance 2.6**

This opens the model page. The studio uses a five-second shot with an approved first frame.

```powershell
Start-Process 'https://openrouter.ai/bytedance/seedance-2.6'
```

**Check account activity**

Look here before repeating a request if a response was lost. Never paste an account key into the terminal.

```powershell
Start-Process 'https://openrouter.ai/activity'
```

### Story and media

**Open Novelcrafter**

Extract a Codex export. Under Story continuity, load selected text files once or follow local file updates.

```powershell
Start-Process 'https://app.novelcrafter.com/'
```

**Find story files**

Look for extracted Codex files and studio exports under Downloads.

```powershell
Get-ChildItem -LiteralPath (Join-Path $HOME 'Downloads') -File -Depth 3 | Where-Object { $_.Extension -in '.md','.txt' -or $_.Name -in 'project.json','n8n-request.json' } | Select-Object -ExpandProperty FullName
```

**Find images and clips**

Select a JPEG or PNG under 4 MiB for a reference. You can also choose an approved image from the studio.

```powershell
Get-ChildItem -LiteralPath (Join-Path $HOME 'Downloads') -File -Depth 2 | Where-Object { $_.Extension -in '.png','.jpg','.jpeg','.mp4','.webm' } | Select-Object FullName,Length
```

**Find saved runs**

Reopen a run to download its media and receipt. This opens the running console.

```powershell
Start-Process 'http://127.0.0.1:15891/#history'
```

### GoHighLevel

**Open the test sub-account**

Select the correct sub-account. Read the Location ID in Settings under Business Profile.

```powershell
Start-Process 'https://app.gohighlevel.com/'
```

**Find Private Integrations**

Use a sub-account token with opportunities.readonly for lookups. Add opportunities.write only for an approved stage test.

```powershell
Start-Process 'https://marketplace.gohighlevel.com/docs/Authorization/PrivateIntegrationsToken/'
```

**Find pipeline and stage IDs**

After saving your private integration token, select List pipelines in Settings. This read-only command opens that section.

```powershell
Start-Process 'http://127.0.0.1:15891/#settings/crm'
```

**Find one test opportunity ID**

Use an isolated opportunity. The guide explains where to find its ID in an export.

```powershell
Start-Process 'https://help.gohighlevel.com/support/solutions/articles/48001160284'
```

**Inspect a downloaded opportunity export**

This reads the headers of the newest CSV in Downloads. It does not print any customer rows.

```powershell
$csv = Get-ChildItem -LiteralPath (Join-Path $HOME 'Downloads') -Filter '*.csv' -File | Sort-Object LastWriteTime -Descending | Select-Object -First 1
if ($csv) { Get-Content -LiteralPath $csv.FullName -TotalCount 1 }
```

**Check the local event listener**

This checks the local port only. A public HTTPS route and a Marketplace subscription are separate steps.

```powershell
Test-NetConnection -ComputerName 127.0.0.1 -Port 15892 -InformationLevel Quiet
```

### Local tools

**Run the fictional workflow**

The check saves fictional runs and tests approval, review and rejection. It does not use your provider accounts.

```powershell
.\Check-Here.cmd
```

**Back up this console**

Pause work first. The backup includes private projects and the encrypted setup. Store it outside this folder before upgrading.

```powershell
.\Back-Up.cmd
```

**Restore to an empty installation**

Put the trusted backup at Local-backups\Restore.sam. Run this before the first start on a fresh Docker installation. Existing data blocks restore.

```powershell
.\Restore.cmd
```

**Stop the console**

This keeps the Docker volumes and stops webhook intake. Finish active jobs first.

```powershell
.\Stop-Here.cmd
```
