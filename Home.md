# Warhammer 40,000: Space Marine 2 — Modding

A guide to building Space Marine 2 mods with Saber Interactive's **official tools**.

This is not a translation of the official PDF. Every step here was carried out on a real machine, from installing the tools to watching the mod run in-game, and documents what actually happened — including the parts the PDF gets wrong.

## Pages

| Page | What it covers |
|---|---|
| [Setting up the environment](Setting-up-the-environment) | Installing the Mod Tools, extracting the game sources, first launch of the editor |
| [How the files are organized](How-the-files-are-organized) | The three folders, the file types, and how inheritance works |

Coming next: your first mod, IntegrationStudio startup in depth, packing a `.pak`, and troubleshooting.

## How to read this wiki

Every claim carries one of these tags:

- ✅ **Verified** — executed on a real machine and the result confirmed
- 📄 **Official docs** — taken from Saber's PDF, but not executed here

If something is tagged as official docs and you test it, open an issue and we'll promote it to verified.

## Reference versions

Everything documented here was verified against these versions. ⚠️ **If yours differ, expect differences.**

| Component | Version |
|---|---|
| Space Marine 2 | Steam app `2183900`, buildid `26074365` |
| Mod Tools | Steam app `3856330`, buildid `25986312` |
| IntegrationStudio | `2.3.4.0` (build 20261013204126) |

To check your own buildid:

```powershell
Get-Content "C:\Program Files (x86)\Steam\steamapps\appmanifest_2183900.acf" | Select-String '"buildid"'
```

> **Version compatibility**
> Saber does not guarantee backward compatibility. Using mod files built for one game version on another is a common cause of crashes. When Steam updates the game, update the Mod Tools too and redo the source extraction.

## Official sources

Saber's own documentation ships with the Mod Tools as PDFs:

```
...\steamapps\common\Warhammer 40,000 Space Marine 2 - Mod Tools\ModEditor\documentation\
```

- `SpaceMarine2_Modding_HowTo.pdf` — the general guide
- `CLS_File_Guide.pdf` — CLS file reference
- `Enum_Extension_Tutorial.pdf` — extending enums
- `Map_Converter_Guide.pdf` — map conversion
