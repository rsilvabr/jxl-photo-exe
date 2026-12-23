# Version history

A package version names the jxl-photo release it carries: `v2.15.2-exe1` is
the first package of jxl-photo v2.15.2. What changed in jxl-photo itself is
in [its version history](https://github.com/rsilvabr/jxl-photo/blob/main/docs/version_history.md).

| Version | Date | jxl-photo | Highlights |
|---------|------|-----------|------------|
| **[v2.31.3-exe1](#v2313-exe1)** | 2026-12-23 | v2.31.3 | jxl-photo v2.31.3: a smaller copy never replaces its master, and a second photo of the same name is refused; `setup` lets another libjxl, ExifTool or ImageMagick than the bundled one run; a closer look at the pixels before a TIFF is deleted |
| [v2.31.2-exe1](#v2312-exe1) | 2026-12-20 | v2.31.2 | jxl-photo v2.31.2: the same files from the same command lines; every photo that did not become a perfect JXL is named, with its reason; on request its original is copied (or, TIFFs in a run that deletes, moved) beside its JXL; the transcoder checks the pixels of every lossy JXL it writes; a layered TIFF with private data converts again |
| [v2.31.1-exe1](#v2311-exe1) | 2026-12-11 | v2.31.1 | jxl-photo v2.31.1: damaged TIFFs, JPEGs and PNGs are errors, never converted nor deleted; an integrity record in every master; every output read back and its metadata compared with its source's, what it cannot hold keeps the source; EXIF and XMP carried as stored; deletes compare pixels first |
| [v2.31.0-exe1](#v2310-exe1) | 2026-11-23 | v2.31.0 | jxl-photo v2.31.0: archiving, decoding and deleting about a fifth faster with the same files, sRGB copies 8–38 % faster, safer deletes, VueScan RGB + infrared scans fixed, exact EXIF values; the launcher checks the temp folder before the thumbnail offer |
| [v2.30.2-exe1](#v2302-exe1) | 2026-11-15 | v2.30.2 | jxl-photo v2.30.2: copies and decodes take between half and a third of the time for a 45 MP photo; far less written to the disk (archiving a 45 MP photo: 79 MB instead of 520 MB); the same files byte for byte |
| [v2.30.2-rc2-exe1](#v2302-rc2-exe1) | 2026-11-14 | v2.30.2-rc2 | Pre-release. jxl-photo v2.30.2-rc2: copies, decoded TIFFs and the check before a delete without a full-size temporary image; each master written once; planning reads a few KB per JXL; the same files byte for byte |
| [v2.30.2-rc1-exe1](#v2302-rc1-exe1) | 2026-11-14 | v2.30.2-rc1 | Pre-release. jxl-photo v2.30.2-rc1: Explorer thumbnails no longer write the whole photo to the temp folder (the same thumbnails, much faster on a slow temp disk) |
| [v2.30.1-exe1](#v2301-exe1) | 2026-11-14 | v2.30.1 | **libjxl 0.13.0** and jxl-thumb 0.2.3 (security fixes); jxl-photo v2.30.1: libjxl 0.13 supported (JPEG archives every libjxl rebuilds bit for bit, alpha kept), the wizard's checks read every option the run gets |
| [v2.30.1-rc2-exe2](#v2301-rc2-exe2) | 2026-11-14 | v2.30.1-rc2 | Pre-release. jxl-thumb 0.2.3, built with libjxl 0.13.0 (security fixes); the same thumbnails |
| [v2.30.1-rc2-exe1](#v2301-rc2-exe1) | 2026-11-14 | v2.30.1-rc2 | Pre-release. **libjxl 0.13.0** (security fixes); jxl-photo v2.30.1-rc2: with it, a JPEG archive is still rebuilt bit for bit by every libjxl since 0.11, and a lossy encode keeps an all-opaque alpha |
| [v2.30.1-rc1-exe1](#v2301-rc1-exe1) | 2026-11-13 | v2.30.1-rc1 | Pre-release (test releases are now named `-rcN`). jxl-photo v2.30.1-rc1: the wizard's manifest check and delete preview read every option the run gets; a file row in mode 2 with an empty Destination runs; the count and the check as fast as before v2.30.0 |
| [v2.30.0-exe1](#v2300-exe1) | 2026-11-13 | v2.30.0 | jxl-photo v2.30.0: faster metadata writing (one ExifTool process per file); flags must be written in full; each output's history names the libjxl version; modes 6/7 of the decoder and the transcoder with an output folder land next to the library's own export folder |
| [v2.30.0_beta1-exe1](#v2300_beta1-exe1) | 2026-11-13 | v2.30.0_beta1 | Pre-release. jxl-photo v2.30.0_beta1: faster metadata writing (one ExifTool process per file); flags must be written in full; each output's history names the libjxl version; a PNG named `.jpg` is refused by the lossless JPEG transcode |
| [v2.29.1-exe1](#v2291-exe1) | 2026-11-13 | v2.29.1 | jxl-photo v2.29.1: the first stable release with the code the scripts share in one file (`scripts\jxl_photo_common.py`); yes/no answers read the same way on both wizard screens; the scripts' detail lines reach the log file |
| [v2.29.0_beta1-exe1](#v2290_beta1-exe1) | 2026-11-12 | v2.29.0_beta1 | Pre-release. jxl-photo v2.29.0_beta1: the code the scripts share ships as a sixth file, `scripts\jxl_photo_common.py`; nothing changes in what the program does |
| [v2.28.0-exe1](#v2280-exe1) | 2026-11-11 | v2.28.0 | jxl-photo v2.28.0: a TIFF's small Photoshop resource block comes back in the decoded TIFF; JPEG/PNG copies drop the TIFF-tag markers; no copy of a camera TIFF's thumbnail page; resized copies work in a folder named like `100%off` |
| [v2.27.1-exe1](#v2271-exe1) | 2026-11-11 | v2.27.1 | jxl-photo v2.27.1: a lossy JPEG → JXL keeps a JPEG whose HDR gain map (Ultra HDR phone photos) the JXL does not hold |
| [v2.27.0-exe1](#v2270-exe1) | 2026-11-11 | v2.27.0 | jxl-photo v2.27.0: a TIFF's IPTC data reaches the master and comes back in the decoded TIFF; the encoder's sync skips a TIFF with a newer date and the same content |
| [v2.26.1-exe1](#v2261-exe1) | 2026-11-10 | v2.26.1 | jxl-photo v2.26.1: PNGs and turned-back JPEGs keep the camera's `InteropIndex`; one exiftool run less per JXL → JPEG |
| [v2.26.0-exe1](#v2260-exe1) | 2026-11-10 | v2.26.0 | jxl-photo v2.26.0: the JPEG of a rotated JPEG's archive comes back as the camera wrote it; JXL → PNG of camera JPEGs and resizing sources with the standard sRGB profile work |
| [v2.25.3-exe1](#v2253-exe1) | 2026-11-10 | v2.25.3 | jxl-photo v2.25.3: a rotated JPEG's archive decodes upright; `--delete-source` keeps layered TIFFs and float/animated JXLs; a failed move out of staging is an error |
| [v2.25.2-exe1](#v2252-exe1) | 2026-11-10 | v2.25.2 | jxl-photo v2.25.2: two runs at once never write over each other's output; a lossy decode with `--sync` leaves the camera's JPEG alone; flush to disk before every delete |
| [v2.25.1-exe1](#v2251-exe1) | 2026-11-08 | v2.25.1 | jxl-photo v2.25.1: the new-release notice shown on the next start, `D` checks for a new package, a missing `TEMP_DIR` created by the JPEG transcoder too |
| [v2.25.0-exe1](#v2250-exe1) | 2026-11-06 | v2.25.0 | jxl-photo v2.25.0: the TIFF's byte order kept in masters, copies and decoded TIFFs; a new JPEG quality redoes the JPEG copies |
| [v2.24.0-exe2](#v2240-exe2) | 2026-11-06 | v2.24.0 | jxl-thumb 0.2.2: `tools\jxl-thumb\enable_explorer_details.cmd` shows the photo details of .jxl files in Explorer |
| [v2.24.0-exe1](#v2240-exe1) | 2026-11-06 | v2.24.0 | jxl-photo v2.24.0: the encode record leaves the Title, 8-bit TIFFs lossless at low distances, typical file sizes in the wizard |
| [v2.23.0-exe1](#v2230-exe1) | 2026-11-05 | v2.23.0 | jxl-photo v2.23.0: faster derivatives, `--export-jpeg-folder`, the wizard in tables |
| [v2.22.5-exe1](#v2225-exe1) | 2026-11-04 | v2.22.5 | jxl-photo v2.22.5: distances up to 25 (cjxl's own limit) |
| [v2.22.4-exe1](#v2224-exe1) | 2026-11-04 | v2.22.4 | jxl-photo v2.22.4: named distances for smaller JXL copies too |
| [v2.22.3-exe1](#v2223-exe1) | 2026-11-04 | v2.22.3 | jxl-photo v2.22.3: each distance named in the wizard; the film-scan distance on the review |
| [v2.22.1-exe1](#v2221-exe1) | 2026-11-04 | v2.22.1 | jxl-photo v2.22.1: every wizard question on one question layer; same questions and command lines |
| [v2.22.0-exe1](#v2220-exe1) | 2026-11-04 | v2.22.0 | jxl-photo v2.22.0: the wizard by task, one review screen with every option; the program says when a newer package is out |
| [v2.21.0-exe1](#v2210-exe1) | 2026-11-04 | v2.21.0 | jxl-photo v2.21.0: JPEG/PNG from cautious-strategy masters carry their real profile; less memory per worker |
| [v2.20.0-exe1](#v2200-exe1) | 2026-11-04 | v2.20.0 | jxl-photo v2.20.0: hardening from a full read of the scripts; modes 6/7 skip the other scripts' folders |
| [v2.19.2-exe1](#v2192-exe1) | 2026-11-03 | v2.19.2 | jxl-photo v2.19.2: IrfanView shows the EXIF of JPEG → JXL files; older ones repaired in place |
| [v2.19.1-exe1](#v2191-exe1) | 2026-11-02 | v2.19.1 | jxl-photo v2.19.1: IrfanView shows the EXIF of new JXLs again; older files repaired in place |
| [v2.19.0-exe1](#v2190-exe1) | 2026-11-02 | v2.19.0 | jxl-photo v2.19.0: the ICC profile's copy moves out of "creator software" into a jxl-photo marker |
| [v2.18.1-exe1](#v2181-exe1) | 2026-11-01 | v2.18.1 | jxl-photo v2.18.1: a recompressor sync plans only what it will process |
| [v2.18.0-exe1](#v2180-exe1) | 2026-10-29 | v2.18.0 | jxl-photo v2.18.0: runs that delete TIFFs check every JXL's pixels first; hardening |
| [v2.17.0-exe1](#v2170-exe1) | 2026-10-24 | v2.17.0 | jxl-photo v2.17.0: film scans archived lossless and kept the way their scanner software expects them |
| [v2.16.2-exe1](#v2162-exe1) | 2026-10-23 | v2.16.2 | Built by GitHub Actions with a build attestation; jxl-photo v2.16.2 and jxl-thumb 0.2.1 |
| [v2.16.0-exe2](#v2160-exe2) | 2026-10-22 | v2.16.0 | First regular release (no longer a pre-release); Python's license in the package |
| [v2.16.0-exe1](#v2160-exe1) | 2026-10-22 | v2.16.0 | jxl-photo v2.16.0 (Explorer thumbnails for lossless files) and jxl-thumb 0.2.0; offers the jxl-thumb update |
| [v2.15.2-exe3](#v2152-exe3) | 2026-10-22 | v2.15.2 | The thumbnail offer also replaces Microsoft's slow handler |
| [v2.15.2-exe2](#v2152-exe2) | 2026-10-22 | v2.15.2 | Explorer thumbnails: jxl-thumb included; ExifTool in a non-ANSI program folder |
| [v2.15.2-exe1](#v2152-exe1) | 2026-10-22 | v2.15.2 | First package (experimental) |

---

## v2.31.3-exe1

*2026-12-23.* The stable package after v2.31.2-exe1.

- jxl-photo [v2.31.3](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.31.3):
  a smaller copy of a JXL (a `--depth 8` or `--none` decode, a resized export)
  is no longer encoded over its master, and another photo under the name of an
  existing JXL is refused: both files stay, and the run ends with exit code 1;
  scans without a capture time are compared too in a run that deletes;
  SilverFast scans with a camera's name decode without an extra flag; up to
  distance 0.25 the check before a TIFF is deleted looks at the worst part of
  the picture. See jxl-photo's
  [upgrading notes](https://github.com/rsilvabr/jxl-photo/blob/v2.31.3/docs/upgrading.md);
  otherwise unzip over the old folder as usual.
- `jxl-photo.exe setup` can choose another libjxl, ExifTool or ImageMagick than
  the ones in the package. Without a choice, the ones in the package run, as
  before.
- Same tools as v2.31.2-exe1 (libjxl 0.13.0, ExifTool 13.59, ImageMagick
  7.1.2-27, jxl-thumb 0.2.3). ExifTool 13.59 is above the 12.71 that
  jxl-photo v2.31.3 asks for.

## v2.31.2-exe1

*2026-12-20.* The stable package after v2.31.1-exe1.

- jxl-photo [v2.31.2](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.31.2):
  the same command lines make the same files; every photo that did not become
  a perfect JXL is named, with its reason (at the end of the run, in
  `--summary-json`, in the wizard's summary, in `jxlphoto_not_perfect.txt` and
  in a mark inside the JXL); on request its original is copied beside its JXL
  (`--on-imperfect complete|all`, the wizard's *Imperfect photos* row) or, for
  TIFFs in a run that deletes, moved there (`--move-originals`); the
  transcoder checks the pixels of every lossy JXL it writes; `--strip` with
  `--delete-source` is refused; `--run-preset` exits 2 for a preset it
  refuses; a layered TIFF with private data converts again; the encode record
  names the distance cjxl really encoded at. See jxl-photo's
  [upgrading notes](https://github.com/rsilvabr/jxl-photo/blob/v2.31.2/docs/upgrading.md);
  otherwise unzip over the old folder as usual.
- Same tools as v2.31.1-exe1 (libjxl 0.13.0, ExifTool 13.59, ImageMagick
  7.1.2-27, jxl-thumb 0.2.3). ExifTool 13.59 is above the 12.71 that
  jxl-photo v2.31.2 asks for.

## v2.31.1-exe1

*2026-12-11.* The stable package after v2.31.0-exe1.

- jxl-photo [v2.31.1](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.31.1):
  a damaged or cut-short TIFF, JPEG or PNG is an error, never converted nor
  deleted; every master carries an integrity record of its picture data;
  every output is read back and its metadata compared with its source's, and
  what an output cannot hold is said per file and keeps the source; EXIF and
  XMP are carried as stored (maker notes whole, no tag added); a JPEG, PNG or
  JXL is deleted only after its pixels are compared. Do not recompress with an
  older version what this one wrote, and a few command lines behave
  differently — see jxl-photo's
  [upgrading notes](https://github.com/rsilvabr/jxl-photo/blob/v2.31.1/docs/upgrading.md);
  otherwise unzip over the old folder as usual.
- Same tools as v2.31.0-exe1 (libjxl 0.13.0, ExifTool 13.59, ImageMagick
  7.1.2-27, jxl-thumb 0.2.3). ExifTool 13.59 is above the 12.71 that
  jxl-photo v2.31.1 asks for.

## v2.31.0-exe1

*2026-11-23.* The stable package after v2.30.2-exe1 (the eight test releases of
jxl-photo v2.31.0 had no Windows build).

- jxl-photo [v2.31.0](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.31.0):
  archiving, decoding and deleting runs about a fifth faster with the same
  files (ExifTool stays open, each decoded TIFF's metadata written once); sRGB
  copies 8–38 % faster; many edge cases closed in what a run that deletes
  keeps; VueScan RGB + infrared scans no longer get their infrared taken for
  transparency; EXIF values copied exactly. A few command lines behave
  differently — see jxl-photo's
  [upgrading notes](https://github.com/rsilvabr/jxl-photo/blob/v2.31.0/docs/upgrading.md);
  otherwise unzip over the old folder as usual.
- The launcher checks the temp folder before it offers or installs the
  Explorer thumbnails: with a TMP of 261 characters or more, Windows hangs any
  program a process starts (regsvr32 included), so the offer is skipped and
  `thumbnails install` says why (the scripts refuse such a TMP since jxl-photo
  v2.31.0, jxl-photo #689).
- Same tools as v2.30.2-exe1 (libjxl 0.13.0, ExifTool 13.59, ImageMagick
  7.1.2-27, jxl-thumb 0.2.3).

## v2.30.2-exe1

*2026-11-15.* Supersedes the two v2.30.2 pre-releases (rc1-exe1, rc2-exe1); the
stable package before it is v2.30.1-exe1.

- jxl-photo [v2.30.2](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.30.2):
  copies of a master (a resized JPEG or JXL, an sRGB JXL), decoding back to
  TIFF and the check before a TIFF is deleted take between half and a third of
  the time for a 45 MP photo, and far less is written to the disk while they
  work (archiving a 45 MP photo: 79 MB instead of 520 MB; decoding it back to
  TIFF: 1.2 GB instead of 2.4 GB). The files come out byte for byte the same,
  except a resized grey JPEG copy, now marked as a copy (a fix). Nothing to
  do: unzip over the old folder as usual.
- Same tools as v2.30.1-exe1 (libjxl 0.13.0, jxl-thumb 0.2.3).

## v2.30.2-rc2-exe1

*2026-11-14.* Pre-release: the second test release of jxl-photo v2.30.2,
superseded by v2.30.2-exe1. The last stable package before it is v2.30.1-exe1.

- jxl-photo [v2.30.2-rc2](https://github.com/rsilvabr/jxl-photo/commit/dacc939786148f97faf23b0dc43e135f423127cf):
  resized copies, sRGB JXL copies, decoded TIFFs and the check before a
  delete no longer write a full-size temporary image (about 230 MB for a
  45 MP photo); each master is written once instead of seven times; planning
  reads a few KB of each JXL instead of the whole file. The files come out
  byte for byte the same, except a resized grey JPEG copy, now marked as a
  copy (a fix). Nothing to do: unzip over the old folder as usual.
- Same tools as v2.30.1-exe1 (libjxl 0.13.0, jxl-thumb 0.2.3).

## v2.30.2-rc1-exe1

*2026-11-14.* Pre-release: a test release of jxl-photo v2.30.2. The last
stable package is v2.30.1-exe1.

- jxl-photo [v2.30.2-rc1](https://github.com/rsilvabr/jxl-photo/commit/85a357cfac958eaa5031d73294a26f65f45e428d):
  the full-size image an Explorer thumbnail is made from stays in memory; it
  used to be a temporary file of about 270 MB for a 45 MP photo, once per
  output. The thumbnails come out byte for byte the same, much faster when
  the temp folder sits on a slow disk. Nothing to do: unzip over the old
  folder as usual.
- Same tools as v2.30.1-exe1 (libjxl 0.13.0, jxl-thumb 0.2.3).

## v2.30.1-exe1

*2026-11-14.* Supersedes the three v2.30.1 pre-releases (rc1-exe1, rc2-exe1,
rc2-exe2); the stable package before it is v2.30.0-exe1.

- **libjxl 0.13.0** (cjxl, djxl, jxlinfo) instead of 0.12.0, with its security
  fixes (among them Brotli 1.2.1, CVE-2026-111497). Masters, copies, sizes and
  quality come out the same as with 0.12.0; effort 9 is about a quarter faster.
- **jxl-thumb [0.2.3](https://github.com/rsilvabr/jxl-thumb/releases/tag/v0.2.3)**,
  built with libjxl 0.13.0: the same thumbnails, pixel for pixel. A PC with an
  older jxl-thumb installed is offered the update once.
- jxl-photo [v2.30.1](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.30.1):
  with libjxl 0.13 a lossless JPEG archive is still rebuilt bit for bit by every
  libjxl since 0.11 and a lossy encode keeps an all-opaque alpha channel; the
  wizard's manifest check and delete preview read every option the run gets.
  Nothing to do: unzip over the old folder as usual.
- Same ExifTool and ImageMagick as v2.30.0-exe1.

## v2.30.1-rc2-exe2

*2026-11-14.* Pre-release, like v2.30.1-rc2-exe1. The last stable package is
v2.30.0-exe1.

- jxl-thumb [0.2.3](https://github.com/rsilvabr/jxl-thumb/releases/tag/v0.2.3):
  built with libjxl 0.13.0, so the Explorer thumbnails get its security fixes
  too; the thumbnails are the same as 0.2.2's, pixel for pixel. A PC with an
  older jxl-thumb installed is offered the update once, as before.
- Same jxl-photo (v2.30.1-rc2) and other tools as v2.30.1-rc2-exe1.

## v2.30.1-rc2-exe1

*2026-11-14.* Pre-release: the second test release of jxl-photo v2.30.1. The
last stable package is v2.30.0-exe1.

- **libjxl 0.13.0** (cjxl, djxl, jxlinfo) instead of 0.12.0: the official static
  build, its GitHub build attestation checked. It carries security fixes,
  among them a bumped Brotli (CVE-2026-111497). Masters, copies, sizes and
  quality come out the same as with 0.12.0 (measured on nine photos and scans).
- jxl-photo [v2.30.1-rc2](https://github.com/rsilvabr/jxl-photo/commit/899f7bc4bc07e75f47fb733b1ca6dec218fc04b4):
  with libjxl 0.13, a lossless JPEG → JXL archive is still rebuilt bit for bit
  by every libjxl since 0.11 (0.13 would otherwise mark 4:4:4 and gray JPEGs in
  a way older versions rebuild wrong), and a lossy encode keeps an all-opaque
  alpha channel (0.13 would drop it). Nothing to do: unzip over the old folder
  as usual.
- Same ExifTool, ImageMagick and jxl-thumb as v2.30.1-rc1-exe1.

## v2.30.1-rc1-exe1

*2026-11-13.* Pre-release: a test release of jxl-photo v2.30.1. The last
stable package is v2.30.0-exe1. Test releases are now named `-rcN` (release
candidate) instead of `_betaN`: the name is what each file converted with the
program records in its history.

- jxl-photo [v2.30.1-rc1](https://github.com/rsilvabr/jxl-photo/commit/e61356432e664a412b8bce145d87fab01a10c7ee):
  the wizard's manifest check and delete preview read every option the run
  gets (a resize, the output folder name, the expert flags); a manifest row
  whose Source is a single file runs in mode 2 with an empty Destination; the
  file count and the manifest check of a JPEG ↔ JXL run are as fast as before
  v2.30.0. A copy on a test release is told when its final release is out.
  Nothing to do: unzip over the old folder as usual.
- Same tools as v2.30.0-exe1 (jxl-thumb 0.2.2).

## v2.30.0-exe1

*2026-11-13.* Supersedes v2.30.0_beta1-exe1.

- jxl-photo [v2.30.0](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.30.0):
  everything in the pre-release (one ExifTool process per file, flags written
  in full, the libjxl version in each output's history, a PNG named `.jpg`
  refused by the lossless JPEG transcode), plus: the decoder and the JPEG
  transcoder, in modes 6/7 with an output folder, put their outputs next to
  the library's own export folder even when a folder like `Lightroom_Export`
  sits above it; the wizard's delete preview and manifest check ask the
  scripts where each file goes; `--help` written to a file no longer fails on
  a Japanese folder name. Nothing to do: unzip over the old folder as usual.
- Same tools as v2.30.0_beta1-exe1 (jxl-thumb 0.2.2).

## v2.30.0_beta1-exe1

*2026-11-13, pre-release. Superseded by v2.30.0-exe1. The last stable package before it is v2.29.1-exe1.*

- jxl-photo [v2.30.0_beta1](https://github.com/rsilvabr/jxl-photo/commit/f7ee16bec6b6ebdbe007e38fe5ae8c570d5998ad):
  each file's metadata is written by one ExifTool process instead of several
  (archiving a TIFF takes about half the time); a shortened flag such as
  `--work 4` is refused (the program's own commands are written in full);
  each output's history names the libjxl version that made it (here the
  bundled 0.12.0); a PNG saved with a `.jpg` name is refused by the lossless
  JPEG transcode instead of becoming a lossy JXL. Nothing to do: unzip over
  the old folder as usual.
- Same tools as v2.29.1-exe1 (jxl-thumb 0.2.2).

## v2.29.1-exe1

*2026-11-13.* Supersedes v2.29.0_beta1-exe1.

- jxl-photo [v2.29.1](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.29.1): the first
  stable release with the code the scripts share in one file
  (`scripts\jxl_photo_common.py`, as in the pre-release); yes/no questions read
  the answer the same way on both wizard screens (`y`/`yes`/`s`/`sim`,
  `n`/`no`/`nao`/`não`); the scripts' detail lines reach the log file; the
  delete gates' code reorganized and tested directly. Nothing to do: unzip
  over the old folder as usual.
- Same tools as v2.29.0_beta1-exe1 (jxl-thumb 0.2.2).

## v2.29.0_beta1-exe1

*2026-11-12, pre-release. The last stable package is v2.28.0-exe1.*

- jxl-photo [v2.29.0_beta1](https://github.com/rsilvabr/jxl-photo/commit/f31f5caa18ab1425c4e5f95a065b54f3b9482caa):
  the code its five scripts share now lives in one file,
  `jxl_photo_common.py`, which ships next to them in `scripts\`. Nothing
  changes in what the program does with your photos, and there is nothing to
  do: unzip over the old folder as usual.
- The build takes that sixth file from the jxl-photo tag and checks its
  version like the others; the test battery checks that the program runs the
  copy in `scripts\` (with the file moved aside, it refuses to start).
- The build accepts a pre-release version name (the `.exe`'s numeric version
  is 2.29.0.0; its version text says `2.29.0_beta1`).
- Same tools as v2.28.0-exe1 (jxl-thumb 0.2.2).

## v2.28.0-exe1

*2026-11-11*

- jxl-photo [v2.28.0](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.28.0):
  a TIFF's small Photoshop resource block rides in the master and comes back
  in the decoded TIFF, like the IPTC block; JPEG and PNG copies no longer
  carry the `jxlphoto-tifftag` markers; a resize, sharpening or colour run
  makes no copy of a camera TIFF's own 160 px thumbnail page; resized copies
  work in a folder named like `100%off`. See its
  [upgrading notes](https://github.com/rsilvabr/jxl-photo/blob/v2.28.0/docs/upgrading.md).
- Same tools as v2.27.1-exe1 (jxl-thumb 0.2.2).

## v2.27.1-exe1

*2026-11-11*

- jxl-photo [v2.27.1](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.27.1):
  a lossy JPEG → JXL (`--force-convert --from-jpeg`) names each JPEG that
  carries an HDR gain map (Ultra HDR photos from recent phones) and no longer
  deletes it with `--delete-source`, since the lossy JXL holds the standard
  picture only; the lossless transcode keeps the whole file. A JPEG whose
  maker notes exiftool cannot rewrite names the way out for more of
  exiftool's wordings. See its
  [upgrading notes](https://github.com/rsilvabr/jxl-photo/blob/v2.27.1/docs/upgrading.md).
- Same tools as v2.27.0-exe1 (jxl-thumb 0.2.2).

## v2.27.0-exe1

*2026-11-11*

- jxl-photo [v2.27.0](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.27.0):
  a TIFF's IPTC data is copied into the master's XMP where the XMP lacks it,
  and the decoder writes the IPTC block back byte for byte; the encoder's
  sync skips a TIFF whose date is newer but whose content is unchanged
  (`--overwrite` remakes a master on purpose); a lossy JPEG → JXL of a JPEG
  with a broken thumbnail IFD converts instead of ending in an error. See its
  [upgrading notes](https://github.com/rsilvabr/jxl-photo/blob/v2.27.0/docs/upgrading.md).
- Same tools as v2.26.1-exe1 (jxl-thumb 0.2.2).

## v2.26.1-exe1

*2026-11-10*

- jxl-photo [v2.26.1](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.26.1):
  PNGs and JPEGs turned back to their original orientation keep the camera's
  `InteropIndex`; the transcoder runs exiftool once less per JXL → JPEG. Its
  other fix (a rotated JPEG's archive shown the right way up without
  `jxlinfo`) does not change the program, which always ships `jxlinfo`.
- Same tools as v2.26.0-exe1 (jxl-thumb 0.2.2).

## v2.26.0-exe1

*2026-11-10*

- jxl-photo [v2.26.0](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.26.0):
  a JPEG decoded from the JXL of a rotated JPEG comes back with the stored
  pixels and the original EXIF Orientation (`--jpeg-orientation upright`
  keeps the old upright JPEG; the bundled ImageMagick does the turn); JXL →
  PNG of camera JPEGs, and resize/colour conversion of sources with the
  standard sRGB profile, work instead of ending in an error; the decoder's
  opt-in `--exiftool-ignore-minor`. See its
  [upgrading notes](https://github.com/rsilvabr/jxl-photo/blob/v2.26.0/docs/upgrading.md).
- The package test checks that the bundled `jxlinfo` is the one used (the
  real-photo battery now requires it).
- Same tools as v2.25.3-exe1 (jxl-thumb 0.2.2).

## v2.25.3-exe1

*2026-11-10*

- jxl-photo [v2.25.3](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.25.3):
  a JXL made from a rotated JPEG decodes upright (the bundled `jxlinfo`
  reads the orientation); `--delete-source` keeps a TIFF with Photoshop
  layers and a float or animated JXL decoded to TIFF/PNG; a 10/12-bit TIFF
  is refused; a move out of staging that fails is an error (exit code 1).
  See its [upgrading notes](https://github.com/rsilvabr/jxl-photo/blob/v2.25.3/docs/upgrading.md).
- Same tools as v2.25.2-exe1 (jxl-thumb 0.2.2).

## v2.25.2-exe1

*2026-11-10*

- jxl-photo [v2.25.2](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.25.2):
  two runs started at the same time never write over each other's output;
  a lossy JXL → JPEG/PNG run with `--sync` leaves a same-named camera
  JPEG/PNG alone (`--overwrite` replaces it); every script flushes each
  output to the disk before deleting its source.
- Same tools as v2.25.1-exe1 (jxl-thumb 0.2.2).

## v2.25.1-exe1

*2026-11-08*

- jxl-photo [v2.25.1](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.25.1):
  the "new package is out" line reaches you even when the window is closed
  right after a job (the next start shows it, with the day it was checked);
  `D` in the main menu also checks for a new package; a `TEMP_DIR` that does
  not exist yet is created by the JPEG transcoder too. Nothing to do when
  upgrading.
- Same tools as v2.25.0-exe1 (jxl-thumb 0.2.2).

## v2.25.0-exe1

*2026-11-06*

- jxl-photo [v2.25.0](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.25.0):
  a big-endian TIFF (SilverFast scans, some Mac programs) gives a big-endian
  master and decodes back to a big-endian TIFF, and every copy keeps its
  master's byte order; a resized or sharpened JPEG records its quality, so a
  new quality redoes it on the next sync. See its
  [Upgrading](https://github.com/rsilvabr/jxl-photo/blob/v2.25.0/docs/upgrading.md) notes.
- Same tools as v2.24.0-exe2 (jxl-thumb 0.2.2).

## v2.24.0-exe2

*2026-11-06*

- jxl-thumb [0.2.2](https://github.com/rsilvabr/jxl-thumb/releases/tag/v0.2.2):
  the same thumbnails, plus `tools\jxl-thumb\enable_explorer_details.cmd`
  (and `disable_explorer_details.cmd`), which make Explorer show a `.jxl`
  file's camera, lens, ISO and date taken on Windows 11 builds that do not.
- Same jxl-photo (v2.24.0) and other tools as v2.24.0-exe1.

## v2.24.0-exe1

*2026-11-06*

- jxl-photo [v2.24.0](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.24.0):
  the cjxl record no longer shows as the photo's Title in Explorer (it is
  kept in the XMP History; `--encode-tag comment` or `title` show it), 8-bit
  TIFFs are archived lossless at `d=0.1` and below, the wizard shows the
  typical file size next to every distance, and the menu says when
  jxl-thumb has a newer release. See its
  [Upgrading](https://github.com/rsilvabr/jxl-photo/blob/v2.24.0/docs/upgrading.md) notes.
- Same tools as v2.23.0-exe1.

## v2.23.0-exe1

*2026-11-05*

- jxl-photo [v2.23.0](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.23.0):
  sRGB/resized derivatives about 35-40% faster, `--export-jpeg-folder` for
  the JPEG/PNG folder of modes 6/7, the wizard's screens in tables, an update
  check that never makes the menu wait. Nothing to do.
- Same tools as v2.22.5-exe1.

## v2.22.5-exe1

*2026-11-04*

- jxl-photo [v2.22.5](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.22.5):
  distances up to 25, cjxl's own limit (the toolkit stopped at 15). Nothing
  to do.
- Same tools as v2.22.4-exe1.

## v2.22.4-exe1

*2026-11-04*

- jxl-photo [v2.22.4](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.22.4):
  "Make smaller or resized JXL copies" offers named distances in cjxl's
  recommended range (0.5 to 3). Nothing to do.
- Same tools as v2.22.3-exe1.

## v2.22.3-exe1

*2026-11-04*

- jxl-photo [v2.22.3](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.22.3)
  (with [v2.22.2](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.22.2)):
  the wizard names each distance it offers and the review shows the
  film-scan distance. Nothing to do. (v2.22.2-exe1 was built but never
  published.)
- Rebuilt the same day after jxl-photo's v2.22.3 tag moved to a one-line
  wording fix ("finest lossy" names what cjxl rounds).
- Same tools as v2.22.1-exe1 (libjxl, ExifTool, ImageMagick, jxl-thumb 0.2.1).

## v2.22.1-exe1

*2026-11-04*

- jxl-photo [v2.22.1](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.22.1):
  every wizard question goes through the same question layer as the New job;
  same questions, same order, same command lines. Nothing to do.
- Same tools as v2.22.0-exe1 (libjxl, ExifTool, ImageMagick, jxl-thumb 0.2.1).

## v2.22.0-exe1

*2026-11-04*

- jxl-photo [v2.22.0](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.22.0):
  the wizard is organised by task (a New job asks what to do, where and how,
  then shows one review screen with every option) and the menu numbers
  changed; presets carry over by themselves. New menus for renamed folders,
  the ICC test cache and the scripts' own settings; a JXL → JPEG never
  deletes the JXL. See its
  [upgrading notes](https://github.com/rsilvabr/jxl-photo/blob/main/docs/upgrading.md#v2220-a-jxl--jpeg-never-deletes-the-jxl-modes-67-anchor-below-the-input-and-leave-derivatives-out).
- The menu says when a newer **package** is out (this repository's latest
  release, checked at most once a day; nothing is downloaded).
- Same tools as v2.21.0-exe1 (libjxl, ExifTool, ImageMagick, jxl-thumb 0.2.1).

## v2.21.0-exe1

*2026-11-04*

- jxl-photo [v2.21.0](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.21.0):
  the rest of the 2026-11-03 audit. A JXL → JPEG/PNG conversion of a master
  that keeps its profile only in XMP (scanner and table-curve profiles)
  carries that profile instead of an sRGB label; less memory per worker in
  the encoder and the decoder; a failed metadata copy in a lossy conversion
  keeps the source. See its
  [upgrading notes](https://github.com/rsilvabr/jxl-photo/blob/main/docs/upgrading.md#v2210-lossy-jxl--jpegpng-keeps-the-masters-profile-metadata-failures-keep-the-source).
- Same tools as v2.20.0-exe1 (libjxl, ExifTool, ImageMagick, jxl-thumb 0.2.1).

## v2.20.0-exe1

*2026-11-04*

- jxl-photo [v2.20.0](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.20.0):
  hardening from a full read of the five scripts. An output whose provenance
  record cannot be read is refused instead of overwritten; modes 6/7 of the
  decoder and the recompressor skip the other scripts' output folders; the
  planning phase reports progress. See its
  [upgrading notes](https://github.com/rsilvabr/jxl-photo/blob/main/docs/upgrading.md#v2200-unreadable-provenance-records-are-refused-modes-67-skip-other-scripts-folders).
- Same tools as v2.19.2-exe1 (libjxl, ExifTool, ImageMagick, jxl-thumb 0.2.1).

## v2.19.2-exe1

*2026-11-03*

- jxl-photo [v2.19.2](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.19.2):
  IrfanView shows the EXIF of JPEG → JXL files (cjxl stored it compressed,
  which IrfanView cannot read; it is now stored uncompressed, about 2 KB per
  photo). Menu option 8 repairs older files in place; the rebuilt JPEG stays
  byte-identical. See its
  [upgrading notes](https://github.com/rsilvabr/jxl-photo/blob/main/docs/upgrading.md#v2192-irfanview-shows-the-exif-of-jpeg--jxl-files-repair-older-ones-in-place).
- Same tools as v2.19.1-exe1 (libjxl, ExifTool, ImageMagick, jxl-thumb 0.2.1).

## v2.19.1-exe1

*2026-11-02*

- jxl-photo [v2.19.1](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.19.1):
  IrfanView shows the EXIF of new JXLs again (files written by v2.17.0 to
  v2.19.0 had it after the XMP, where IrfanView does not look). Menu option 9
  repairs older files in place without re-encoding. See its
  [upgrading notes](https://github.com/rsilvabr/jxl-photo/blob/main/docs/upgrading.md#v2191-irfanview-shows-the-exif-again-repair-older-files-in-place).
- Same tools as v2.19.0-exe1 (libjxl, ExifTool, ImageMagick, jxl-thumb 0.2.1).

## v2.19.0-exe1

*2026-11-02*

- jxl-photo [v2.19.0](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.19.0):
  the copy of the original ICC profile moves out of XMP `CreatorTool`
  ("creator software") into a `jxlphoto-iccprofile` marker. Older files are
  still read; older versions cannot read the new marker, so update every
  copy together. See its
  [upgrading notes](https://github.com/rsilvabr/jxl-photo/blob/main/docs/upgrading.md#v2190-the-icc-copy-moves-to-a-jxlphoto-iccprofile-marker).
- Same tools as v2.18.1-exe1 (libjxl, ExifTool, ImageMagick, jxl-thumb 0.2.1).

## v2.18.1-exe1

*2026-11-01*

- jxl-photo [v2.18.1](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.18.1):
  a recompressor sync skips files whose output is already up to date
  without reading them first, so a scheduled sync starts converting sooner.
- Same tools as v2.18.0-exe1 (libjxl, ExifTool, ImageMagick, jxl-thumb 0.2.1).

## v2.18.0-exe1

*2026-10-29*

- jxl-photo [v2.18.0](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.18.0):
  runs that delete TIFFs check every JXL's pixels first (`VERIFY_ROUNDTRIP`
  is on by default), plus hardening around lossless JPEG archives, thumbnail
  pages and in-place edits. See its
  [upgrading notes](https://github.com/rsilvabr/jxl-photo/blob/main/docs/upgrading.md#v2180-deleting-tiffs-checks-pixels-old-thumbnail-pages-are-removed-derivatives-skip-them).
- Same tools as v2.17.0-exe1 (libjxl, ExifTool, ImageMagick, jxl-thumb 0.2.1).

## v2.17.0-exe1

*2026-10-24*

- jxl-photo [v2.17.0](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.17.0):
  film scans are archived lossless by default and the recompressor no longer
  re-encodes them lossy unless asked; a SilverFast scan comes back with its
  IR channel, dust removal and browser icon; thumbnail pages are kept by
  default (except Capture One's); file names with a `%` keep their metadata.
  Two defaults change: see its
  [upgrading notes](https://github.com/rsilvabr/jxl-photo/blob/main/docs/upgrading.md#v2170-thumbnail-pages-are-kept-by-default-film-scans-are-lossless).
- Same tools as v2.16.2-exe1 (libjxl, ExifTool, ImageMagick, jxl-thumb 0.2.1).

## v2.16.2-exe1

*2026-10-23*

- **Built by GitHub Actions** from the tagged code
  ([workflow](../.github/workflows/release.yml)), with the same `build.py`,
  instead of on the author's PC; GitHub records a build attestation for the
  zip and `jxl-photo.exe` (README, "Verifying a download"). The real-photo
  battery ran against that zip before the release was published.
- jxl-photo [v2.16.2](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.16.2):
  a run killed at an unlucky moment no longer leaves a temp file beside an
  output (v2.16.1), and a deleting JPEG → JXL run no longer keeps a JPEG
  because two workers finished at once. This package's battery runs found
  both: a v2.16.0-exe3 and a v2.16.1-exe1 were built, failed one check each,
  and were never released.
- jxl-thumb [0.2.1](https://github.com/rsilvabr/jxl-thumb/releases/tag/v0.2.1):
  the same code as 0.2.0, built by GitHub Actions with its own attestation.
  With 0.2.0 installed, the first start offers the update once; thumbnails
  stay the same either way.

## v2.16.0-exe2

*2026-10-22* — the first regular release; the earlier packages were
pre-releases.

- Same program as exe1 (jxl-photo v2.16.0, jxl-thumb 0.2.0, the same tools).
- `licenses\` now also holds Python's own license (PSF): PyInstaller bundles
  the runtime without it.

## v2.16.0-exe1

*2026-10-22* — pre-release.

- jxl-photo [v2.16.0](https://github.com/rsilvabr/jxl-photo/releases/tag/v2.16.0):
  lossless outputs carry a small thumbnail that jxl-thumb shows in Explorer
  in milliseconds; menu option 9 adds it to existing files.
- jxl-thumb [0.2.0](https://github.com/rsilvabr/jxl-thumb/releases/tag/v0.2.0),
  which reads that thumbnail.
- When an older jxl-thumb is installed (from exe2/exe3), the first start
  offers the update, once per version.

## v2.15.2-exe3

*2026-10-22* — pre-release.

- The thumbnail offer also appears when Explorer uses Microsoft's JPEG XL
  extension, which many Windows 11 installs have out of the box: exe2
  offered jxl-thumb only on PCs with no JXL thumbnails at all, so most
  people never saw it. Once, as before; `thumbnails uninstall` brings
  Windows' own handler back. A handler installed on purpose is still left
  alone.
- Everything else is unchanged from exe2.

## v2.15.2-exe2

*2026-10-22* — pre-release.

- [jxl-thumb](https://github.com/rsilvabr/jxl-thumb) 0.1.1 is included, for
  JXL thumbnails in Windows Explorer. `jxl-photo.exe thumbnails
  status|install|uninstall` manages it (current Windows user only, no admin
  rights).
- When Explorer has no JXL thumbnail handler at all, the first start of the
  wizard offers to install it, once. An existing handler, such as
  Microsoft's JPEG XL extension, is left alone.
- **Fix:** ExifTool did not start when the program folder had a name
  outside the Windows ANSI code page (Japanese, Cyrillic, ...); the status
  bar showed `[✗] exiftool`. The launcher now uses the folder's short
  name, or a one-time copy in `%LOCALAPPDATA%\jxl-photo` ([#1](bug_tracking.md)).
- **Fix:** the package no longer carries read-only folders ([#2](bug_tracking.md)).
- jxl-photo and the other tools are unchanged from exe1. Two display
  issues of jxl-photo's wizard found during this testing (jxl-photo
  #544, #545) are fixed there and arrive with its next release.
- The real-photo battery now runs the program from a hostile folder too:
  110/110.

## v2.15.2-exe1

*2026-10-22* — pre-release.

First package of jxl-photo as a Windows program.

- jxl-photo v2.15.2, its five scripts unchanged.
- libjxl 0.12.0 (cjxl, djxl, jxlinfo), ExifTool 13.59 and ImageMagick
  7.1.2-27 portable (Q16-HDRI), always used instead of any installed copy.
- Python 3.12 with numpy 2.5.1, tifffile 2026.6.1, imagecodecs 2026.6.26,
  Pillow 12.3.0 and rich 15.0.0, built with PyInstaller 6.22.2 (one folder).
- Logs in `%LOCALAPPDATA%\jxl-photo\Logs`; settings and presets shared with
  the Python version.
- jxl-photo's real-photo battery passes against the program: 110/110 checks,
  with only the bundled tools on `PATH`.
