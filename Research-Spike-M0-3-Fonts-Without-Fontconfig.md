# Research: Spike M0.3, fonts without fontconfig

- **Status:** research
- **Date:** 2026-12-10
- **Related:** [Plan-Headless-MVP](Plan-Headless-MVP) (task M0.3), [Research-Spike-M0-2-Blitz-And-CPU-Rasterizers](Research-Spike-M0-2-Blitz-And-CPU-Rasterizers), [ADR-0007](ADR-0007-Engine-Assembly-Blitz), [ADR-0006](ADR-0006-HATOS-Is-The-First-Class-Platform)

This page gives the result of spike M0.3. The spike selects a font set for the binary and checks the license of each font. It also loads fonts with `fontique` without fontconfig, in two modes: fonts in the binary, and a scan of a font folder.

## 1. Result

- `fontique` loads fonts with no fontconfig in the two modes. All code is Rust.
- With Liberation fonts and CSS name aliases, `Arial`, `Times New Roman` and `Courier New` show with the same metrics as the original fonts.
- The proposed font set has 14 files: 5.83 MB as TrueType files, approximately 3.1 MB with deflate compression.
- CJK, Arabic and emoji fonts are too large for the binary. A later option can load them from a font folder.

## 2. Proposed font set

| Family | Styles | Size | Use | License |
|---|---|---|---|---|
| Liberation Sans 2.1.5 | Regular, Bold, Italic, Bold Italic | 1.65 MB | `sans-serif`, `system-ui`, `Arial`, `Helvetica`, `Helvetica Neue`, `Arimo` | SIL OFL 1.1 |
| Liberation Serif 2.1.5 | Regular, Bold, Italic, Bold Italic | 1.52 MB | `serif`, the default font, `Times New Roman`, `Times`, `Tinos` | SIL OFL 1.1 |
| Liberation Mono 2.1.5 | Regular, Bold, Italic, Bold Italic | 1.19 MB | `monospace`, `Courier New`, `Courier`, `Cousine` | SIL OFL 1.1 |
| DejaVu Sans 2.37 | Book, Bold | 1.47 MB | Fallback for symbols, arrows, mathematics and more scripts | Bitstream Vera license, with DejaVu changes in the public domain |

Liberation Sans, Serif and Mono have the same metrics as Arial, Times New Roman and Courier New. Many web pages name these fonts. With the aliases, line breaks and text widths are the same as on a system that has the original fonts. On Linux, fontconfig maps these names to Liberation. Thus Chrome on Linux uses the same fonts, and our screenshots are near to its screenshots.

Each Liberation file has approximately 2 380 code points: Latin, Greek, Cyrillic and Hebrew. DejaVu Sans has 5 918 code points.

HATOS uses the same two families in its own user interface. `hatos-ui` puts DejaVu Sans and Liberation Mono in its binary, with the license files next to them in `crates/hatos-ui/assets/`.

## 3. License check

| Font | License | What we must do | What we must not do |
|---|---|---|---|
| Liberation | SIL Open Font License 1.1. Reserved Font Names: "Liberation", "Arimo", "Tinos" and "Cousine" | Include the copyright notice and the license text with each binary. | Do not sell the fonts by themselves. Do not change the font files and keep a Reserved Font Name. A subset is a change, so do not make a subset. |
| DejaVu | Bitstream Vera license. DejaVu changes are in the public domain. | Include the copyright notice, the trademark notice and the permission notice with each binary. | Do not sell the fonts by themselves. If the fonts change, rename them without "Bitstream" or "Vera". |

The two licenses let us distribute the unchanged fonts in a program that has the MIT OR Apache-2.0 license. The fonts keep their own licenses. Deflate compression of the files is not a change to the fonts, because the decompressed bytes are the same.

The fonts are not Cargo packages, so `cargo deny` does not check them. Task M5.7 adds the font licenses to the license file of the release.

## 4. Method

1. Use the spike crate of M0.2. Add a second binary and the `miniz_oxide` crate, which is already in the tree.
2. Write a test page. It has text in generic families, in named families (`Arial`, `Helvetica`, `Times New Roman`, `Courier New`), in an unknown family, and in these scripts: Latin, Greek, Cyrillic, Hebrew, Arabic, Chinese, Japanese and Korean. It also has symbols and emoji.
3. **Mode 1, fonts in the binary.** Put the 12 Liberation files in the binary with `include_bytes!`. Register each file with `Collection::register_fonts`. Register each file again for each alias, with `FontInfoOverride { family_name }`. Set the generic families.
4. Compress each file with deflate at level 10, and decompress it again. Record the sizes and the times.
5. **Mode 2, folder scan.** Call `Collection::load_fonts_from_paths` on `/usr/share/fonts`. Add the aliases. Set a fallback list for each script with `Collection::set_fallbacks`. Set the `emoji` generic family.
6. Render the page with Blitz and `vello_cpu` at 900 × 560 pixels. Write a PNG file.
7. Build in release mode for `x86_64-unknown-linux-musl`. The host is the same as in spike M0.2.

## 5. Measurements

| Item | Value |
|---|---|
| 12 Liberation files, TrueType | 4.36 MB |
| 12 Liberation files, deflate level 10 | 2.39 MB (55%) |
| Decompress the 12 files | 34 ms |
| Compress the 12 files (one time, at build) | 372 ms |
| 2 DejaVu Sans files, TrueType | 1.47 MB |
| 2 DejaVu Sans files, deflate level 9 | 0.73 MB (50%) |
| Register 12 files and 40 alias entries | 0.7 ms to 1.0 ms |
| Scan of `/usr/share/fonts` (933 files, 183 MB), first run | 3 417 ms |
| Scan of `/usr/share/fonts`, next runs | 52 ms to 81 ms |
| Families from the scan | 231 |
| Maximum resident memory, fonts in the binary | 21 MB |
| Maximum resident memory, folder scan | 29 MB |

The first scan reads all files from the disk. The next scans read the files from the cache of the operating system. `fontique` maps each font file into memory with `memmap2` and reads only the tables that it needs. Thus the memory stays small, also with 183 MB of fonts.

## 6. Results for each script

![Mode 1, fonts in the binary](spikes/M0-3-embedded.png)

![Mode 2, folder scan with fallback](spikes/M0-3-scan.png)

| Text | Mode 1, Liberation only | Mode 2, folder scan |
|---|---|---|
| Generic families and bold, italic, bold italic | Correct | Correct |
| `Arial` and `Liberation Sans` | The same width | The same width |
| `Times New Roman`, `Courier New`, `Helvetica` | Correct, through the aliases | Correct, through the aliases |
| Unknown family | Default font (serif) | Default font (serif) |
| Latin-1, Greek, Cyrillic, Hebrew | Correct | Correct |
| Symbols `✓` and `★` | Not shown | Correct (DejaVu Sans) |
| Arabic | Not shown | Correct, with right-to-left shaping |
| Chinese, Japanese, Korean | Not shown | Correct (Noto Sans CJK) |
| Color emoji | Not shown | Correct (Noto Color Emoji, CBDT bitmaps) |

A character that has no font is not shown. The renderer does not draw a box for it.

## 7. Findings

1. **No aliases without fontconfig.** fontconfig maps `Arial` to Liberation Sans. Without fontconfig, `fontique` has no alias table. Before the change, `Arial` showed in the default serif font. The fix is to register each font file again with a `FontInfoOverride` that gives the alias name. The cost is less than 1 ms.
2. **Fallback is for each script.** A fallback font in a generic family has no effect. `Collection::set_fallbacks` with a `FallbackKey` for each script is necessary. Symbols use the key `Zyyy` (Common).
3. **Emoji use a generic family.** Parley asks for the `emoji` generic family for emoji clusters. A fallback key for `Zsye` has no effect. `set_generic_families(GenericFamily::Emoji, ...)` is necessary.
4. **The scan has no fontconfig code.** `load_fonts_from_paths` uses the scanner of `fontique`. This is Rust code. The memory map uses `libc`, which is a `platform-api` entry. The `unsafe` block is in `fontique`, not in our crates.
5. **The default font is serif.** Text with no `font-family`, and text with an unknown family, shows in the `serif` generic family. Other browsers do the same.
6. **Privacy.** A scan of the system fonts gives pages a larger fingerprint, because the list of fonts is different on each host. Fonts in the binary give the same result on each host.

## 8. Effect on the plan

- Task M1.4 puts the font set of section 2 in `echeeweb-fonts`, with the aliases and the generic families of section 7.
- A build script compresses the font files with deflate, and the crate decompresses each file at its first use. This saves approximately 2.7 MB in the binary. The build script is tooling, so it is out of the scope of the pure-Rust rule.
- The MVP does not scan system fonts. A later option, off by default, can scan a font folder for CJK, Arabic and emoji. It must be a user-visible setting, because of the fingerprint in section 7.
- Task M1.7 makes the reference images with the font set of section 2 only. Then the images are the same on each host.
- Task M5.7 adds the font license texts to the release.

## 9. Spike code

The spike code is in the local scratch repository of spikes M0.1 and M0.2. It is not published. The font files come from the Ubuntu packages `fonts-liberation` 2.1.5, `fonts-dejavu-core` 2.37, `fonts-noto-core`, `fonts-noto-cjk` and `fonts-noto-color-emoji` 2.051.
