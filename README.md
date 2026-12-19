# jxl-photo-exe — jxl-photo as a Windows program

[jxl-photo](https://github.com/rsilvabr/jxl-photo) packaged as `jxl-photo.exe`:
no Python to install, and the tools it calls (cjxl/djxl, ExifTool,
ImageMagick, jxl-thumb) come in the same folder. Unzip and run.

> This is the ready-to-run package. The main project and its full
> documentation are at [jxl-photo](https://github.com/rsilvabr/jxl-photo).

**Current version: v2.31.2-exe1** (2026-12-20) · packages jxl-photo
[v2.31.2](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.31.2) ·
libjxl 0.13.0 · ExifTool 13.59 · ImageMagick 7.1.2-27 (Q16-HDRI) ·
jxl-thumb 0.2.3 ·
[All releases](docs/version_history.md) · [How it works](docs/how_it_works.md) ·
[Bug tracking](docs/bug_tracking.md)

---

## What it does

jxl-photo converts photo archives between TIFF/JPEG/PNG and JPEG XL, keeping
colour profiles and metadata, with checks before anything is deleted:

- 16-bit TIFF exports become JXL masters a fraction of the size, and come
  back as TIFFs in their original profile.
- JPEGs become smaller JXLs that give the original JPEG back bit for bit.
- Copies for sharing (a lighter JXL, JPEG or PNG, another profile, resized)
  are made from the masters.
- Explorer shows thumbnails of the JXLs, in the right colours.

## This program or the Python scripts?

Both run the same code. The scripts inside the program are byte for byte
those of the jxl-photo release named above: no feature is added or removed,
and a conversion gives the same files. The Python version is the one the
author runs every day. Take this program if you would rather not install
Python and the tools yourself; take the scripts if you already use Python or
want to read the code.

## Download and first run

1. Download `jxl-photo-<version>-x64.zip` from
   [Releases](https://github.com/rsilvabr/jxl-photo-exe/releases).
2. Unzip it to a folder of your own, for example `D:\Programs\jxl-photo`.
   Avoid `C:\Program Files` (the folder must stay writable) and do not run it
   from inside the zip.
3. Double-click **`jxl-photo.exe`**. The interactive wizard opens in a console
   window and asks, step by step, what to convert and how.

**If Windows says "Windows protected your PC":** that is SmartScreen. The
program is not code-signed, so Windows does not recognise it. Choose
**More info → Run anyway**. To check that the
file is the one GitHub built, see [Verifying a download](#verifying-a-download).

### Your first conversion

In the wizard, pick **1 New job**, then the task (for example *Archive TIFFs
as JXL masters*), the folder and the mode. Enter takes the value shown in
brackets. The last screen, the review, lists every option with its value:
**`[d]`** runs the job as a dry run (it shows what would happen and writes
nothing) and comes back to the review, **`[r]`** runs it. Nothing is deleted
unless you choose **`[D]`** (convert, then delete the originals) in the mode
step and confirm it with the current time.

## Documentation

What jxl-photo does and how to use it is in jxl-photo's documentation. The
pages most people need:

- [The wizard, screen by screen](https://github.com/rsilvabr/jxl-photo/blob/main/docs/README_jxl_tools.md)
- [Archive TIFFs as JXL masters, and get them back](https://github.com/rsilvabr/jxl-photo/blob/main/docs/guide_archive_tiffs.md)
- [Archive JPEGs without loss](https://github.com/rsilvabr/jxl-photo/blob/main/docs/guide_jpeg_archive.md)
- [Copies for sharing: JXL, JPEG, PNG](https://github.com/rsilvabr/jxl-photo/blob/main/docs/guide_copies.md)
- [Delete the originals safely](https://github.com/rsilvabr/jxl-photo/blob/main/docs/guide_delete_safely.md)
- [Common problems and viewers](https://github.com/rsilvabr/jxl-photo/blob/main/docs/troubleshooting.md)

Those pages follow jxl-photo's newest code. What changed since the version
in your package: [jxl-photo's release notes](https://github.com/rsilvabr/jxl-photo/blob/main/docs/whats_new.md).

## Verifying a download

Releases since v2.16.2-exe1 are built by GitHub Actions from the tagged code
([workflow](https://github.com/rsilvabr/jxl-photo-exe/blob/main/.github/workflows/release.yml)),
not on the author's PC, and GitHub records a build attestation for the zip
and `jxl-photo.exe`. With the [GitHub CLI](https://cli.github.com/):

```
gh attestation verify jxl-photo-2.31.2-exe1-x64.zip --repo rsilvabr/jxl-photo-exe
```

It names the commit and the workflow run the file came from, and fails for a
file that was not built there. The bundled `tools\jxl-thumb\jxl_thumb.dll`
carries its own attestation (`--repo rsilvabr/jxl-thumb`), and every other
tool is downloaded by `build.py` from its official release with a SHA-256
check (ExifTool 13.59 from the Internet Archive's copy of exiftool.org, as
SourceForge keeps only newer versions: the same file).

## Command line

From a terminal (`cmd` or PowerShell) in the program's folder:

```
jxl-photo.exe                                the interactive wizard
jxl-photo.exe --run-preset "MY PRESET"       a preset saved in the wizard, unattended
jxl-photo.exe --list-presets
jxl-photo.exe encode     "F:\Photos" --mode 6     TIFF -> JXL       (jxl_tiff_encoder.py)
jxl-photo.exe decode     "F:\Photos" --mode 1     JXL -> TIFF       (jxl_tiff_decoder.py)
jxl-photo.exe recompress "F:\Photos" --mode 1     JXL -> JXL        (jxl_recompressor.py)
jxl-photo.exe transcode  "F:\Photos" --mode 1     JPEG/PNG <-> JXL  (jxl_jpeg_transcoder.py)
```

`jxl-photo.exe encode --help` (and so on) prints every option of that script.
Each `encode`/`decode`/`recompress`/`transcode` line takes exactly what the
matching Python script takes, so jxl-photo's per-script pages apply word for
word — replace `py jxl_tiff_encoder.py` with `jxl-photo.exe encode`, and so
on: [encoder](https://github.com/rsilvabr/jxl-photo/blob/main/docs/README_jxl_tiff_encoder.md),
[decoder](https://github.com/rsilvabr/jxl-photo/blob/main/docs/README_jxl_tiff_decoder.md),
[recompressor](https://github.com/rsilvabr/jxl-photo/blob/main/docs/README_jxl_recompressor.md),
[transcoder](https://github.com/rsilvabr/jxl-photo/blob/main/docs/README_jxl_jpeg_transcoder.md).
Every setting and flag with its default:
[settings](https://github.com/rsilvabr/jxl-photo/blob/main/docs/settings.md).

A preset can be run from a scheduled task or a shortcut:

```
"D:\Programs\jxl-photo\jxl-photo.exe" --run-preset "NIGHTLY SYNC"
```

## Thumbnails in Explorer

Windows Explorer shows no thumbnails for JXL files unless something adds them.
The package comes with [jxl-thumb](https://github.com/rsilvabr/jxl-thumb),
which shows them quickly and with correct colours, also for wide-gamut
profiles such as ProPhoto and Adobe RGB.

The first double-click on `jxl-photo.exe` offers to install it, once
(`y`/`N`; the answer is remembered), when Explorer has no JXL thumbnail
handler at all or only Microsoft's JPEG XL extension (slow on large photos
and not colour-managed). A handler you installed on purpose is left alone.
When the installed jxl-thumb is older than the one in the package, it offers
the update, once per version. The same from a terminal:

```
jxl-photo.exe thumbnails status       which handler Explorer uses for JXL
jxl-photo.exe thumbnails install      install jxl-thumb (or update it)
jxl-photo.exe thumbnails uninstall    remove it
```

The install is for the current Windows user only and needs no admin rights:
the DLL is copied to `%LOCALAPPDATA%\jxl-thumb` (moving or deleting the
program folder does not break it) and registered under
`HKEY_CURRENT_USER\Software\Classes`, exactly as jxl-thumb's own
`install.cmd` does. Old thumbnails Windows cached stay until the cache is
cleared: `tools\jxl-thumb\clear_thumbnail_cache.cmd`. No camera, lens or ISO
in Explorer's details for a `.jxl`: see
[jxl-thumb's page](https://github.com/rsilvabr/jxl-thumb#photo-details-in-explorer)
(`tools\jxl-thumb\enable_explorer_details.cmd`).

## Where settings, presets and logs go

| What | Where |
|---|---|
| Settings and presets | `%USERPROFILE%\.jxl_tools_config.json` — the same file the Python version uses, so both see the same presets |
| Manifests the wizard creates | `scripts\manifests\` inside the program folder (where jxl-photo keeps them next to its scripts). A manifest you wrote yourself can live anywhere |
| Logs | `%LOCALAPPDATA%\jxl-photo\Logs` (set the `JXLPHOTO_LOG_DIR` environment variable to change it) |
| ICC profile cache | `%APPDATA%\jxl-photo\icc-cache` |
| A copy of ExifTool | `%LOCALAPPDATA%\jxl-photo\exiftool-13.59`, only when the program folder's name is outside the Windows ANSI code page (Japanese, Cyrillic, ...) on a drive without 8.3 short names: ExifTool cannot start from such a folder ([#1](docs/bug_tracking.md)) |
| Temporary files | `%TEMP%`, or the staging folder you choose in the wizard |

The wizard also records in the settings file the tool paths it found at
start. With both versions in use they show whichever ran last; they are
informational only, every start looks the tools up again.

Nothing goes to the Windows registry, except the thumbnail handler when you
install it ([Thumbnails in Explorer](#thumbnails-in-explorer)). The answer to
the thumbnail offer is kept in `%LOCALAPPDATA%\jxl-photo\exe.json`.

## Updating and removing

- **Update:** unzip the new version over the old folder. Settings, presets
  and the manifests in `scripts\manifests\` are kept. If you unzip to a new
  folder instead, copy `scripts\manifests\` across (presets point at those
  files).
- **Remove:** run `jxl-photo.exe thumbnails uninstall` if you installed the
  thumbnails, then delete the folder (with any manifests in it). Settings,
  logs and the ICC cache stay in the places above until you delete them too.

## What is in the folder

| Path | What |
|---|---|
| `jxl-photo.exe`, `_internal\` | Python 3.12 and the libraries the scripts use (numpy, tifffile, imagecodecs, Pillow, rich) |
| `scripts\` | The jxl-photo scripts, unchanged: the five and `jxl_photo_common.py`, the code they share |
| `tools\libjxl\` | `cjxl.exe`, `djxl.exe`, `jxlinfo.exe` — official libjxl 0.13.0 static build |
| `tools\exiftool\` | ExifTool 13.59 (Windows build) |
| `tools\imagemagick\` | `magick.exe` 7.1.2-27 portable (Q16-HDRI) and its configuration |
| `tools\jxl-thumb\` | jxl-thumb 0.2.3 (Explorer thumbnails), with its own install/uninstall scripts |
| `licenses\` | The licenses of everything above, Python's included |

The program always uses its own tools, even when other versions are
installed on the PC: jxl-photo was tested with exactly these.

## Good to know

- **Antivirus:** some engines flag unsigned programs built with PyInstaller.
  This package uses the one-folder layout, the one they object to least; if
  yours quarantines a file, restore it and add the folder as an exception.
- **Size:** about 200 MB unzipped (85 MB zipped), mostly Python with numpy,
  ImageMagick and ExifTool.
- **Speed:** the conversions run as fast as with Python (the same cjxl/djxl
  do the work). Each script start costs a little more, so a run of many
  small batches is slightly slower.
- **Paths:** folders with Japanese or other non-Latin names, brackets,
  spaces, `%`, `&` and paths longer than 260 characters are supported and
  tested, for the photos and for the program's own folder.
- **Bugs:** a problem with what jxl-photo *does* (a conversion, a colour, a
  metadata field) belongs in [jxl-photo's issues](https://github.com/rsilvabr/jxl-photo/issues);
  a problem with the program itself (it does not start, a tool is missing)
  belongs [here](https://github.com/rsilvabr/jxl-photo-exe/issues).

## Testing

Before each release is published, `python tests/battery_on_exe.py` runs
jxl-photo's real-photo battery against the zip GitHub built: real camera
exports, film scans and JPEGs through all four scripts, every run through
`jxl-photo.exe` started from a folder whose name has Japanese characters,
brackets, a space, `%` and `&`, and the files on disk checked (profiles, pixels, metadata, the delete gates).
The release notes give the result; details in
[How it works](docs/how_it_works.md).

## Building from source

Needs Python 3.12 on `PATH` and an internet connection:

```
python build.py
```

It creates a virtual environment in `.venv` (pinned packages and
PyInstaller), downloads the jxl-photo tag and the tools (each SHA-256
checked), and writes `dist\jxl-photo-<version>-x64\` plus its zip. Releases
run the same `build.py` on GitHub Actions when a `v*-exe*` tag is pushed.

## License

MIT for this packaging (see
[LICENSE](https://github.com/rsilvabr/jxl-photo-exe/blob/main/LICENSE)). The
package also contains jxl-photo (MIT), libjxl (BSD-3-Clause), ExifTool (the
same terms as Perl: GPL or Artistic License), ImageMagick (its own
Apache-2.0-style license), jxl-thumb (MIT) and Python with its libraries
(PSF and their own licenses). They are listed in `licenses\` and in the
PyInstaller-collected notices under `_internal\`.

## Acknowledgments

- [libjxl](https://github.com/libjxl/libjxl), [ExifTool](https://exiftool.org)
  (Phil Harvey) and [ImageMagick](https://imagemagick.org), which do the real
  work
- [PyInstaller](https://pyinstaller.org), which makes the Python program a
  Windows one
- [Claude](https://www.anthropic.com/claude) (Anthropic), among other AI tools,
  for code assistance, reviews and technical discussion
