# Super Robot Wars L — English & Latin American Spanish Fan Translation

**English** | [Español (Latinoamérica)](README_ES.md)

An unofficial, free fan translation of **Super Robot Wars L** for Nintendo DS, presented by **Gyasuke** (Gyasuke & Wakabayashy Workshop). A single offline patcher lets you choose the English or Latin American Spanish edition, with optional custom battle music.

**AI-assisted project:** This project makes use of artificial intelligence (AI) in translation, editorial and terminology review, ROM hacking, and tool development. The use of AI is disclosed for transparency. The translation remains under review, and community testing and feedback help identify and correct errors.

The [0.9.1 release ZIP](https://github.com/gabalva98-hub/-Super-Robot-Wars-L-Nds-English-Translation-AI-Assisted/releases/download/v0.9.1/SRWL_0.9.1_EN_ES_P55_Vocal.zip) contains **only the standalone offline HTML patcher**. Music documentation and the optional converter are separate files in this repository. No game ROM is included: you must provide your own clean Japanese game dump.

**Important — Browser compatibility:** Use an up-to-date **Google Chrome or Microsoft Edge** on PC or Android. Some browsers, including Brave, may fail during patching or MP3 decoding. Extract the release ZIP before opening the HTML patcher in your browser. Keep the tab open during processing; reduce the number or length of tracks or use a computer if your device runs out of memory.

**Current version:** 0.9.1 (English / Latin American Spanish) — [Release](https://github.com/gabalva98-hub/-Super-Robot-Wars-L-Nds-English-Translation-AI-Assisted/releases/tag/v0.9.1)  
**Internal build:** P55  
**Previous public version:** 0.9.0  
**Status:** Public beta; further gameplay and visual testing is ongoing.  
**Supported edition:** Original Japanese Nintendo DS release  
**Game translation:** English or Latin American Spanish (story and combat dialogue)  
**In-game interface:** English in both translated editions  
**Patcher interface:** English or Spanish (independent of the game language).

**Optional feature (experimental):** Custom vocal or instrumental battle music, available with either translation or the original Japanese edition. No music files are included.

## What's included

- Complete Spanish story and combat dialogue coverage according to the current script inventory. The Spanish translation was prepared from the Japanese original, with contextual and terminology review and subsequent editorial passes.
- Revised English story and combat dialogue, with restored meanings and nuances, more natural wording, consistent terminology, character voices, punctuation and improved line wrapping.
- Story script spanning **26,677 dialogue boxes in 59 internal story units** (including branches, not 59 playable stages), and combat dialogue across **182 internal battle banks**.
- Spanish support for accented letters, ñ, ü and inverted punctuation, using 16 additional glyphs and corresponding variable-width font metrics.
- Native one-byte ASCII reading in the relevant engine paths, variable-width font (VWF), improved Latin-letter spacing and dialogue rendering.
- Improved story and combat text wrapping, preserving dynamic names, dialogue controls and speaker metadata. Revised combat storage for long Spanish banks, subject to further runtime testing.
- An English SUPER ROBOT WARS title graphic preserving the original L emblem, and English menus, pilot, unit and weapon names, Spirit commands, abilities, and many terrain and location labels.
- Expanded and reviewed names and descriptions, with shorter forms retained where display space requires them.
- One offline bilingual patcher with optional custom music and independent game/patcher language selection. Files are processed locally; no upload is required.

## What's new since 0.9.0

- Added the Latin American Spanish translation of story and combat dialogue while retaining the English gameplay interface.
- Reviewed the English script directly against Japanese, including corrections to omitted information, mistranslations, speaker intent, relationships, tactical instructions, character-specific speech and terminology. Preserved dynamic controls and original dialogue structure.
- Added Spanish glyphs and corresponding font metrics without replacing existing valid glyphs.
- Corrected story line wrapping using the measured text-field limits. The previous final-line corruption was reproduced and addressed through conservative reflow rather than enlarging the underlying buffer.
- Expanded the Spanish combat-bank offset range from 32,767 to 65,535 through a localized unsigned-reading change. This affects the Spanish edition; long references still require broader combat testing. Revalidated dynamic weapon-name substitutions against the observed weapon-name inventory.
- Optional custom battle music for 20 themes, including direct MP3/WAV import, prepared KBGM/ZIP import, mono/stereo support and automatic ROM capacity handling up to 256 MiB.
- P55 adds an experimental recolor of two battle palettes in the English and Spanish editions. The intended goal is improved contrast; their association with the Critical indicator and the in-game visual result are not yet confirmed. The Japanese music-only option retains its original graphics.

### English translation improvements

Compared with the previous English development base (**0.9.0, ASCII P13**), the bilingual update modifies **3,657 distinct English dialogue entries**:

| Dialogue category | Modified entries | Inventory total | Share modified |
| --- | ---: | ---: | ---: |
| Story | 2,065 | 26,677 | 7.74% |
| Combat | 1,592 | 23,564 | 6.76% |
| **Total** | **3,657** | **50,241** | **7.28%** |

Each entry is counted once, not once per edit. The count comes from comparing the final approved English master entries with their P13 counterparts using the build's text normalization, plus the integrated P53 corrections in the four remaining banks. One story proposal that produced identical text was excluded. P54 closed the Spanish script without changing English, and P55 adds graphical changes only. The inventory denominator includes non-translatable entries; the figures are not an error rate or a count of all earlier fixes. Interface, graphics, engine changes and the new Spanish translation are excluded from these figures.

The revision restores context and meaning rather than simply replacing wording: it distinguishes intentions from completed actions in battle cries, recovers omitted subjects and instructions, improves natural speech, and retains each character's tone. Some English proposals still exceed the available text space and remain documented for future review rather than being forced into the game.

### Spanish translation coverage

All **26,677 story boxes** and the **23,564-entry combat inventory** have been accounted for. The historical insertion count is 49,668/50,241 (98.86%); the remaining 573 entries are signs, empty fields or dynamic invocations preserved without translation. Thus the current inventory has **100% textual coverage**, not 100% visual or gameplay certification. Some final lines were compacted within their original English layout limits; longer alternatives are retained in the project records.

### Improvements retained from the earlier English builds

- Expanded names for pilots, units and weapons, updated skill and Spirit descriptions, and improved consistency for Jack Smith, Taurus, Gaia Gundam, Murasame and transformable-unit variants.
- Improved Unit Stats name placement and Spirit label alignment, plus subsequent P11–P12 adjustments to name scaling. Heartbreaker Full Throttle retains its complete spelling with a less compressed display; long unit names retain a common left anchor and an appropriate right margin.
- P13 fixed the corrupted yellow **Type** header in the weapon list (above the P/Pc icons) by enabling the existing native ASCII reader. The corrected header was visually checked in melonDS 1.1.
- Earlier fixes for NUNS, VF-171 variants, Strike Freedom, Dancouga Nova MAXGOD, Talisman's Tail Kingdom Max weapon and other reported names.
- FB95 dynamic-marker fix in battle bank 176, FB96 reflow of 547 combat interventions in banks 0 and 174 (581 extra line breaks removed), and FB97's Enemy PU, All Foes and Iczer C/S labels. The Iczer Combine and Separate commands are retained.

## Installation

1. **Back up** the original Japanese `.nds` file and any existing `.sav` file.
2. Extract the patcher ZIP into a folder and open `Super_Robot_Wars_L_0.9.1_ES_EN_Vocal.html` in a compatible browser.
3. Select your **clean, unmodified Japanese Super Robot Wars L ROM** (`.nds`). Do not select a ZIP archive or a previously patched ROM.
4. Choose **English (0.9.1)** or **Español latinoamericano (0.9.1)** under **Game language**. The top language selector changes only the patcher's interface.
5. Leave the music selection empty to retain the original soundtrack, or configure custom songs as described below.
6. Press **Build patched ROM**, then **Download patched ROM** when processing finishes. Open the generated file in a compatible emulator or on your own hardware.
7. To continue an existing save, use a backup copy; match the `.nds` and `.sav` base filenames if your emulator or flashcart requires it.

**Important:** Every patcher is cumulative. Always start from the original Japanese ROM. **Never apply it over 0.9.0, P13, P54, P55, or any other patched version.** The patcher verifies the clean Japanese input and never overwrites it.

### Required ROM

| Property | Value |
| --- | --- |
| Reference | Super Robot Wars L (Japan) |
| Size | `134,217,728` bytes (128 MiB) |
| CRC32 | `82804748` |
| SHA-256 | `1bc8e2e0c3bc93eb10bcc189c829ee028590aa48b7f2e7cdb3a5723ee071f37f` |

The filename may differ, but the ROM contents must match the verified source.

### Expected 0.9.1 results (original music)

| Property | English edition | Latin American Spanish edition |
| --- | --- | --- |
| Suggested filename | `Super_Robot_Wars_L_EN_0.9.1.nds` | `Super_Robot_Wars_L_ES_0.9.1.nds` |
| Size | 128 MiB | 128 MiB |
| SHA-256 | `0a573ec6481c6f180c7ee9d7b89c0ecf6712a49d85156b16a620acf72d67e84a` | `cc034759e8bcd7fddf4dce1579f840e588aac4df1c10f156793c8450d7fc2936` |

These hashes apply only to the builds with original music. Custom music changes the output hash and may increase the ROM size. The Japanese music-only option does not include the translations or P55 palette changes.

## Optional vocal and custom music

Replace up to **20 supported themes** with your own vocal or instrumental tracks. Unselected themes remain original. The option is independent of the translation language; select the original Japanese edition if you only want custom music. No music pack is included or required. See the [20-theme BGM catalog](BGM_CATALOG.md) in this repository for song names and IDs.

### Release ZIP and optional tools

- [Download v0.9.1 ZIP](https://github.com/gabalva98-hub/-Super-Robot-Wars-L-Nds-English-Translation-AI-Assisted/releases/download/v0.9.1/SRWL_0.9.1_EN_ES_P55_Vocal.zip) — contains **only** `Super_Robot_Wars_L_0.9.1_ES_EN_Vocal.html`, the offline translation and music patcher.
- [SRWL_Music_Converter_P4.html](SRWL_Music_Converter_P4.html) — separate, optional offline converter for preparing reusable tracks or music ZIPs; **not included in the release ZIP**.
- [BGM_CATALOG.md](BGM_CATALOG.md) — list of the 20 supported themes and IDs.

Download the optional converter separately from this repository if needed. Both HTML tools process files locally, without uploading your ROM or songs.

### Method 1: add music directly in the patcher

1. Open the patcher, choose your clean Japanese ROM and game language.
2. Under **Select custom music (optional)**, use the individual file picker to add MP3, WAV or KBGM files.
3. Assign each file to one of the available themes. Do not assign two songs to the same theme. You can remove individual songs or clear the selection to restore the original themes.
4. Press **Build patched ROM**. MP3/WAV files are converted automatically; valid KBGM files are used directly. Keep the tab open and download the result.

### Alternative: prepare a reusable music ZIP

1. Download [SRWL_Music_Converter_P4.html](SRWL_Music_Converter_P4.html) separately from the repository, open it in a compatible browser and choose your MP3 or WAV files.
2. Select **KBGM** (recommended, preserves stereo), KBGM mono to save space, or WAV (larger).
3. Check each theme assignment, convert the songs and download `SRWL_Custom_Music.zip` (or individual files).
4. In the L patcher, import the converter ZIP without extracting it, confirm the assignments and build the ROM. Do not assume a music ZIP prepared for K uses the same theme IDs.

### Stereo, size and compatibility

- The converter produces music at 22,050 Hz. Stereo source tracks can retain stereo in the recommended format; mono sources do not become true stereo. Mono KBGM saves space.
- The converter supports up to 20 songs, 128 MiB per input file, 512 MiB total input and 128 MiB output ZIP. The patcher supports ROM capacity up to 256 MiB. Use fewer or shorter tracks, mono or smaller batches if memory or size limits are reached.
- **Occasional audio interruptions:** Custom music may briefly become silent for about one second during gameplay. This is an intentional recovery safeguard to prevent indefinite repetition of the last roughly two seconds of audio. Playback should resume automatically; report persistent silence, looping or freezes.
- Custom music remains experimental. If problems occur, rebuild from the original Japanese ROM with no custom songs, and keep a backup of your save.

## Compatibility and testing

**Full-playthrough tester: Harrier Du Bois.** An earlier build was completed via Rescue the Mobile Suits, Defend JUDA, Help the Minerva and Patrol Space. Harrier repeatedly tested combination attacks against the final boss and did not reproduce the previously reported incorrect Heero Yuy portrait/name issue in those tests. This does not certify every route or later revision.

- Earlier melonDS 1.1 checks covered Unit Stats, Spirit alignment, long unit names, weapon name scaling and the Type header. Spanish font glyphs and selected story dialogue layouts were tested in earlier diagnostic builds.
- P52 reached the main menu, loaded the Chapter 37 save, entered Intermission and advanced to the following scenario in melonDS.
- The project coordinator reported that custom music and the combined attack of Goh and Anna worked on P54. Other combination/support attacks and dynamic-name paths still require broader testing.
- The P55 HTML build core reproduced both expected language outputs from the clean Japanese ROM. A diagnostic custom-music build passed in both languages, with all 107 non-SDAT FAT resources unchanged relative to the corresponding P55 build without music. Previously patched P54 input was rejected.
- **0.9.1 release QA:** The published HTML's English and Spanish original-music rebuilds matched the documented SHA-256 values. A diagnostic single-track WAV rebuild in Spanish passed. The Workshop logo was repaired using the working asset from the K patcher, and the EN/ES interface rendered without JavaScript errors in Chromium.
- P55 visual confirmation of the battle recolor and runtime music playback, a full playthrough of the new bilingual edition, additional route checks and real-hardware validation remain pending. Binary verification is not a substitute for gameplay testing.

## Known limitations and bug reports

- Some short names, abilities and interface labels remain abbreviated to fit their display areas.
- Dynamic names, long combat offsets, attack-unlock events, combination/support attacks and compressed dialogue require further visual testing. The final Spanish lines remain within their English reference layout, but this does not eliminate the original rendering limitations.
- Some English improvements remain pending due to layout constraints; additional editorial and terminology reviews are welcome.
- The P55 battle palette recolor is experimental; the actual Critical graphic must still be checked during combat.
- Save states may not be compatible across builds. Keep backup copies of battery saves and do not overwrite your only working save.

When reporting an issue, include the patch/build version, emulator or console, chapter, route, relevant pilots or units, and steps to reproduce it. A screenshot, short video, relevant battery save or crash dump can help. **Do not include ROM or BIOS files in bug reports.**

## Credits

**Project presentation and coordination:** Gyasuke.

### Testers

- **Harrier Du Bois** — Completed a full playthrough of an earlier build, covering Rescue the Mobile Suits, Defend JUDA, Help the Minerva and Patrol Space; repeatedly tested combination attacks against the final boss.
- **Theoldnile** — Playtester who provided feedback for Super Robot Wars L.

A huge thank you to both testers and everyone who has provided screenshots, bug reports, save files and testing feedback. Your help has been essential to improving this translation.

## Distribution

This is an **unofficial, non-commercial fan translation**. It is not affiliated with, sponsored by or endorsed by Bandai Namco or the original rights holders. All original game content, trademarks and characters remain the property of their respective owners.

**The patch is free. It must not be sold or placed behind a paywall.** If you paid someone for this patch, that payment was not authorized by this project.

No game ROM, BIOS, save or commercial music files are distributed with the patcher. You are responsible for obtaining and using your own game files in accordance with applicable laws.

---

Thank you for playing **Super Robot Wars L** in English or Spanish!