# wdarc 1.1 - word dictionary archiver

wdarc is a free command-line archiver for 64-bit Windows and Linux. It knows the words of 21 languages: instead of
letters it stores the number of a word in a built-in dictionary (1 to 3 bytes per word) and then compresses
the result once more. Documents, photos, programs and other binary files are handled by models of their own.

Copyright (C) 2026 Murat M. Freeware, free for private and commercial use: see [LICENSE.txt](LICENSE.txt).

## Download

| system | file |
|---|---|
| Windows, 64-bit | [wdarc-1.1-windows-x64.zip](https://github.com/murat-m/wdarc/releases/download/v1.1/wdarc-1.1-windows-x64.zip) (17 MB) |
| Linux, x86-64 | [wdarc-1.1-linux-x64.tar.gz](https://github.com/murat-m/wdarc/releases/download/v1.1/wdarc-1.1-linux-x64.tar.gz) (17 MB) |

No installation is needed: wdarc is a single file.

- Windows: unpack the zip and run `wdarc.exe` from Command Prompt or PowerShell. The program is not digitally
  signed, so Windows may show "Windows protected your PC" when you start it for the first time. Compare the SHA-256
  checksum of the zip with the one on the release page, then choose *More info*, *Run anyway*.
- Linux: `tar -xzf wdarc-1.1-linux-x64.tar.gz`, then run `./wdarc` in the unpacked folder, or copy the file to a
  folder on your `PATH`, for example `sudo cp wdarc /usr/local/bin/`. The program needs no libraries.

Both versions create the same archives, and each unpacks the archives of the other.

wdarc is freeware, not open source: this repository contains the documentation, and the program is on the
[releases page](https://github.com/murat-m/wdarc/releases).

## Usage

    wdarc c  <file|folder> <archive>   compress (recommended)
    wdarc cx <file|folder> <archive>   compress as small as possible, slower
    wdarc cf <file|folder> <archive>   compress as fast as possible, larger archive
    wdarc d  <archive> <file|folder>   decompress
    wdarc l  <archive>                 list the files in a folder archive
    wdarc t  <file> [file...]          test all modes on files: ratio, speed, lossless check
    wdarc s  <file> [file...]          same as t, and show where the bytes went
    wdarc -v                           program and archive format version

Examples:

    wdarc c  report.docx report.wda
    wdarc d  report.wda  report.docx
    wdarc cx D:\Documents documents.wda
    wdarc l  documents.wda
    wdarc d  documents.wda D:\Restored

On Linux the commands are the same, with Linux paths: `./wdarc c ~/Documents documents.wda`.

Good to know:

- **Existing files are overwritten without asking**, both when compressing and when decompressing.
- An archive of a single file does not store the file name; you give the name when decompressing.
- A folder archive stores paths, empty folders and modification times, but not file attributes, owners or
  permissions. The one exception: on Linux the right to run a file (`chmod +x`) is kept.
- Symbolic links and special files are skipped with a warning.
- Linux allows file names that Windows does not (with `:` or `?`, for example). wdarc for Linux warns about them:
  a folder archive with such names can be unpacked only on Linux.
- The archive extension can be anything; `.wda` is used here as an example.
- Every archive contains a checksum (CRC32), which is verified when decompressing.

## What is compressed and how

| data | method |
|---|---|
| text in 21 languages | word dictionary + second stage (`c`: PPMd, `cx`: context mixing) |
| text in other languages | second stage only; non-Latin characters are first recoded to 1-2 bytes |
| docx, xlsx, pptx, odt, epub, zip, PNG, gzip, PDF | the Deflate streams inside are unpacked, compressed better, and restored bit for bit |
| JPEG, also inside PDF and docx | recompressed without any loss of quality; the restored file is identical |
| programs (exe, dll) | x86 filter + model for binary data |
| fonts, databases, other binary files | model for binary data |
| data that is already compressed (mp3, video, 7z) | stored as is |

The method is chosen by content, not by file extension. Files in a folder are grouped by type and language
and compressed together. In the fast mode `cf` only the word dictionary is used.

Languages with a built-in dictionary: English, German, French, Spanish, Italian, Portuguese, Dutch, Czech,
Polish, Slovak, Swedish, Danish, Norwegian, Hungarian, Romanian, Russian, Bulgarian, Greek, Indonesian,
Vietnamese, Hindi. The language is detected automatically, and one text may mix several of them.
Text is expected in UTF-8; files in other encodings are compressed correctly but less tightly.

## Comparison with 7-Zip

Archive size as a percentage of the original size; 7-Zip 26.04 with `-mx9`. 111 test files and folders:

| group | wdarc c | wdarc cx | 7-Zip PPMd | 7-Zip LZMA2 | cx vs. best 7-Zip |
|---|---:|---:|---:|---:|---:|
| Texts en/de/ru (books, Wikipedia) | 20.60% | 20.35% | 22.22% | 26.84% | -8.4% |
| Texts in 28 other languages, ~500 KB | 21.95% | 21.36% | 23.22% | 27.15% | -8.0% |
| Texts in 28 other languages, 32 KB | 24.78% | 24.20% | 30.06% | 33.16% | -19.5% |
| PDF | 56.09% | 55.85% | 77.85% | 77.74% | -28.2% |
| docx, xlsx, rtf | 58.02% | 57.48% | 99.43% | 97.52% | -41.1% |
| JPEG (baseline, progressive, CMYK, grayscale...) | 67.62% | 67.62% | 93.22% | 94.91% | -27.5% |
| Programs and a font (exe, ttf) | 29.49% | 28.56% | 33.83% | 31.74% | -10.0% |
| Folders | 8.24% | 8.07% | 10.12% | 10.92% | -20.3% |
| **total** | 14.82% | 14.57% | 18.28% | 19.50% | -20.3% |

The last column compares the archives with each other: -8.4% means that the wdarc archive is 8.4% smaller
than the better of the two 7-Zip archives. The results for every file are in [COMPARE.md](COMPARE.md).

## Speed and memory

Measured on the author's computer (Intel Core i9-13980HX, Windows 11):

| data | mode | compress | decompress |
|---|---|---:|---:|
| English text, 3.4 MB | `cf` | 58 MB/s | 259 MB/s |
| English text, 3.4 MB | `c` | 15 MB/s | 17 MB/s |
| English text, 3.4 MB | `cx` | 3 MB/s | 4 MB/s |
| French text, 0.5 MB | `c` | 7 MB/s | 21 MB/s |
| Chinese text, 0.5 MB | `c` | 7 MB/s | 14 MB/s |
| JPEG photo, 1 MB | `c` | 1.6 MB/s | 3.3 MB/s |
| PDF, 0.9 MB | `c` | 0.5 MB/s | 0.7 MB/s |
| program (exe), 1.3 MB | `c` | 1.1 MB/s | 1.2 MB/s |

On the same computer the Linux version is up to about 20% slower in most tests. Only decompressing `cf` archives of
text is much slower than on Windows: about 110 MB/s.

On English text `c` is about twice as fast as 7-Zip PPMd. On documents, photos, programs and source code wdarc
is several times slower than 7-Zip: the better compression costs time.

Memory use in the tests was 50-160 MB for texts of up to 3 MB and up to 300 MB for a folder of 11 MB; larger
inputs need more.

## Limitations

- 64-bit Windows and Linux (x86-64) only, on a processor with SSE4.2 (practically every PC made since about 2012).
  Tested on Windows 11 and on Ubuntu 22.04 under WSL2.
- A file is processed in memory as a whole.
- Files cannot be added to or removed from an existing archive, and a single file cannot be extracted from a
  folder archive: an archive is created and unpacked as a whole.
- No encryption, no split volumes.
- Compression is meant for storage and transfer. Keep the originals until you have checked that the archive
  unpacks correctly, and keep a backup of important files.

## Archive format

An archive starts with `WD`, the format version (`1`) and a letter for the mode. The built-in dictionaries are
part of the format, so they will not change within format version 1. An archive made with a newer format version
is not unpacked; wdarc reports that a newer version is needed. Archives made by mzip, the name of this program
before version 1.0, can still be unpacked. Versions 1.0 and 1.1 use the same format.

## Files in the packages

| file | content |
|---|---|
| wdarc.exe or wdarc | the program for Windows or Linux |
| README.md | this file |
| LICENSE.txt | freeware license |
| COMPARE.md | comparison with 7-Zip, file by file |
| NOTICES.txt | third-party components: PPMd, word lists, runtime library |
| COPYING.MinGW-w64-runtime.txt | licenses of the runtime library, Windows package |
| COPYING.musl.txt | licenses of the runtime library, Linux package |
