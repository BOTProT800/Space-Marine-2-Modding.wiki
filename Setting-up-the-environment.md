# Setting up the environment

Installing the official tools and getting the game sources ready to edit.

Time: about 20 minutes, most of it waiting for 534 MB to decompress.

## What you need

| | |
|---|---|
| The game | Warhammer 40,000: Space Marine 2 (Steam app `2183900`) |
| The tools | Warhammer 40,000: Space Marine 2 - Mod Tools (Steam app `3856330`) |
| An extractor | 7-Zip or equivalent |

The Mod Tools are **free** and show up in your Steam library as a separate product. If you don't see them, search the store and install them.

> ⚠️ Install both at the **same version**. Saber does not guarantee backward compatibility. When Steam updates the game, update the Mod Tools too and redo Step 2.

## The two folders you'll be working with

Steam installs them separately:

```
...\steamapps\common\
    ├── Space Marine 2\                                       <- the game
    └── Warhammer 40,000 Space Marine 2 - Mod Tools\           <- the tools
            ├── ModEditor\
            ├── ModelConverter\
            └── SteamWSModUploader\
```

The tools **do not work from where Steam put them**. They have to be transplanted into the game. That's Step 1.

## Step 1 — Copy the Mod Editor into the game

✅ Verified

Copy **the contents of `ModEditor\`** (not the folder itself, its contents) into:

```
...\steamapps\common\Space Marine 2\client_pc\root\
```

When you're done, `client_pc\root\` should contain these new folders alongside the ones already there (`bin`, `paks`, `prebuild`...):

```
client_pc\root\
    ├── documentation\      <- Saber's official PDFs
    ├── mods_source\        <- nearly empty for now; filled in Step 2
    ├── preload\
    ├── prjenv\
    ├── tools\              <- IntegrationStudio.exe lives here
    └── .project
```

## Step 2 — Extract the game sources

✅ Verified — **the step most people get wrong**

The sources have to be pulled out of two `.pak` files. They're ordinary ZIP archives inside (they start with `PK\x03\x04`), so 7-Zip opens them without complaint.

| | Source file | Size |
|---|---|---|
| Client | `Space Marine 2\client_pc\root\paks\client\default\default_other.pak` | 460 MB |
| Server | `Space Marine 2\server_pc\root\paks\server\default\default_other.pak` | 74 MB |

Both go to the **same destination**, where they merge:

```
Space Marine 2\client_pc\root\mods_source\default_other\
```

> ### 🛑 Mind that trailing `default_other\`
>
> The official PDF just says "extract to `mods_source\`". Taken literally, that drops the contents loose inside `mods_source\`, mixed in with the files the editor placed there in Step 1 — and the PDF itself warns that *any alterations to this procedure may break resource generation*.
>
> What's correct: both paks extract into a subfolder named `default_other`. With 7-Zip this happens automatically if you use **"Extract to `default_other\`"**, since it takes the name from the archive.

If 7-Zip asks about duplicate files while extracting the second pak, replace or skip — it makes no difference. Both archives carry the same top-level paths and the content they share is identical.

> ⚠️ **Do not skip the server pak.** Without it, IntegrationStudio generates invalid `.resource` files and the game crashes on launch with your mod installed. It's the number one cause of crashes for newcomers, and it's hard to track down because the symptom shows up much later, when you test the mod.

## Step 3 — Verify it worked

✅ Verified

When you're done, `mods_source\` holds exactly three folders:

| Folder | Size | Where it came from |
|---|---|---|
| `default_other\` | ~522 MB | The two paks from Step 2 |
| `ssl\` | ~1.2 MB | The Mod Editor from Step 1 |
| `sdr_platforms\` | ~8 KB | The Mod Editor from Step 1 |

And `default_other\` should contain these six:

```
fga_meta   mml_cfg   mtl_mutators   ssl   ui   xscenes
```

To check at a glance:

```powershell
$root = "C:\Program Files (x86)\Steam\steamapps\common\Space Marine 2\client_pc\root"
Get-ChildItem "$root\mods_source" | ForEach-Object {
  $mb = [math]::Round((Get-ChildItem $_.FullName -Recurse -File | Measure-Object Length -Sum).Sum/1MB,1)
  "{0,-16} {1,8} MB" -f $_.Name, $mb
}
```

If `default_other\` doesn't exist and instead you see `ssl`, `ui`, `xscenes` sitting loose inside `mods_source\`, you extracted at the wrong level. Delete what you extracted and redo Step 2.

## Step 4 — First launch of the editor

✅ Verified

The editor is `IntegrationStudio.exe` and it lives at:

```
Space Marine 2\client_pc\root\tools\ModEditor\IntegrationStudio.exe
```

> ### 🛑 It takes ~100 seconds, and Windows lies to you
>
> Partway through loading, IntegrationStudio stops servicing its window for about 20 seconds. Windows greys it out, labels it **"(Not Responding)"**, and if you click, offers to close the program.
>
> **It is not hung. Do not close it.** If Windows offers to close it, pick *"Wait for the program to respond"*.

Real measurements from one launch, taken from outside the process:

```
18:25:10   CPU= 11s   RAM=0.5 GB   Responding=YES
18:25:40   CPU= 67s   RAM=2.8 GB   Responding=NO    <- Windows greys it out here
18:25:50   CPU= 86s   RAM=3.6 GB   Responding=NO
18:26:00   CPU=103s   RAM=3.6 GB   Responding=YES   <- recovers on its own
18:26:40   CPU=134s   RAM=4.3 GB   Responding=YES   <- loaded and ready
```

If you'd rather see for yourself that it's working instead of guessing, run this in PowerShell while it loads. As long as the CPU column keeps climbing, it's alive:

```powershell
while ($true) {
  $p = Get-Process IntegrationStudio -ErrorAction SilentlyContinue
  if (-not $p) { "closed"; break }
  $p.Refresh()
  "{0}  CPU={1}s  RAM={2}MB  Responding={3}" -f (Get-Date -Format HH:mm:ss),
    [math]::Round($p.CPU,1), [math]::Round($p.WorkingSet64/1MB,0), $p.Responding
  Start-Sleep 10
}
```

And to find out whether you killed it by accident on earlier attempts:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Application'; StartTime=(Get-Date).AddDays(-1)} |
  Where-Object { $_.Message -match 'IntegrationStudio' } |
  Select-Object TimeCreated, ProviderName
```

An `Application Hang` entry there means the program was closed for "not responding", not that it failed.

### Memory budget

Once loaded, the editor holds **~4.3 GB of RAM** and doesn't give it back. On a 16 GB machine it's worth closing your browser before opening it, and closing the editor before launching the game.

## Where the official docs are wrong

📄 Saber's PDF tells you to copy `Toolset\CrashReporter\` into `client_pc\root\bin\pc` for detailed crash reports.

In the current Mod Tools build (`25986312`) there is **no** `Toolset` folder and no `CrashReporter` anywhere. The only subfolders are `ModEditor`, `ModelConverter` and `SteamWSModUploader`. Skip that step; the PDF lags behind the build.

## Next

With the environment in place, move on to [How the files are organized](How-the-files-are-organized) to understand what you're about to touch before you touch it.
