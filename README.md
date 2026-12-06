# Touhou-MIDI-Collection-Reissued
A collection of 東方 Project Official & Fanmade MIDIs

This project is based on [Ezequiel-TM's MIDI Collection on GameBanana](https://gamebanana.com/projects/35179).

It is also an unofficial follow-up of [AyHa1810's repository](https://github.com/AyHa1810/touhou-midi-collection).

## Folder Structure

| Folder | Contents |
| --- | --- |
| `1 - Shooter Games` | Touhou Project Main-series shooting games |
| `2 - Spin-offs` | Touhou Project Spin-off shooting games |
| `3 - Fighting Games` | Touhou Project fighting games |
| `4 - Music CDs` | Music albums released by ZUN and the bonus CDs included in official books |
| `5 - Other-Misc` | Original songs from ZUN's Strange Works and songs submitted to other events |
| `6 - Arranges` | Famous arrangements and Touhou-style original songs |
| `7 - Fan and Related Games` | Various fan games and Seihou Project games that ZUN participated |

## File Naming

Files are named according to the following format:

**AA. BB (CC - DD EE)**

| Field | Meaning |
| --- | --- |
| `AA` | Track number |
| `BB` | Song title (English) |
| `CC` | MIDI creator |
| `DD` | MIDI standard (GM, GS, XG, GM2, etc.) |
| `EE` | Reference sound module (88Pro, 8850, SD90, MU2000EX, etc.) |

The MIDI standard and the reference sound module are omitted when they are uncertain.

Examples:

- `13. Entrusting this World to Idols ~ Idolatrize World (KR.Palto47 - GS 88Pro).mid`: creator `KR.Palto47`, standard `GS`, module `88Pro`
- `13. Sleeping Terror ~ Sleeping Terror (icebhm23230 - XG)`: creator `icebhm23230`, standard `XG` (module not stated)
- `26. Diao Ye Zong (covel123).mid`: creator `covel123` (standard and module not stated)

A few folders contain files that do not carry a track number, such as songs that do not belong to a specific work. Files whose creator could not be identified are labeled `Unknown`.

## How to Download

### Option 1: Download as a ZIP file

1. Open the repository page on GitHub.
2. Click the **Code** button.
3. Click **Download ZIP**.
4. Extract the downloaded ZIP file.

On Windows, extract to a short path such as `D:\MIDI\`. Some file names are long, and deeply nested paths can exceed the Windows path length limit.

### Option 2: Clone with Git

Install [Git](https://git-scm.com/downloads), then run:

```bash
git clone https://github.com/<username>/Touhou-MIDI-Collection-Reissued.git
```

Replace `<username>` with the account name that hosts the repository. To get later updates, run the following inside the cloned folder:

```bash
git pull
```

On Windows, enable long paths before cloning to avoid path length errors:

```bash
git config --global core.longpaths true
```

### Notes

- Some folder and file names contain non-ASCII characters (for example `東方福楽園 ~ Forsaken Knowledge` and `동방지하전`). Use an archive tool and a file system that support Unicode (UTF-8) file names.
- The files are standard MIDI files (`.mid`) and can be opened with any MIDI player or DAW. Playback sounds different depending on the sound module or soundfont you use, so the MIDI standard and module in the file name are a guide to which setup a file was made for.

## Usage Policy

Policies on commercial and non-commercial use, modification, and redistribution of these MIDI files depend on each creator. Please contact the relevant contributor and ask for permission before using a file.

## Useful Links

- [Original project on GameBanana](https://gamebanana.com/projects/35179)
- [ZUN's Strange Works original page](https://www16.big.or.jp/~zun/html/music_old.html)
- [Spreadsheet of the hardware and software instruments used in Touhou Project music](https://docs.google.com/spreadsheets/u/0/d/1S6LNDa2HR0OioQpbNQ6yR28Nl-d9WbSNaWq7mSRI_1g/htmlview#gid=829106666)
- [미딕스(midiex), South Korean MIDI Community](https://midiex.net/bbs/board.php?bo_table=midi&sfl=wr_subject%7C%7Cwr_content&stx=%EB%8F%99%EB%B0%A9&sop=and&page=2)

## Contributors

The full list of contributors is in `CONTRIBUTOR.txt` in the root folder.
