# 🎬 Anifin (Smart Librarian Edition)
> **Automated Anime Downloader & Manager**

Anifin is a "Smart Wrapper" for `ani-cli` designed to automate the downloading, renaming, and organizing of anime into a Plex-ready file structure.

## 🚀 Features
* **🧠 Smart Metadata:** Queries the **Jikan (MyAnimeList) API** to fetch episode counts and standardize titles.
* **⏭️ Duplicate Skipping:** Checks your Archive before downloading. If `Episode 05` exists, it skips it automatically.
* **📅 Auto-Season Detection:** Regex logic detects "Season X" in titles, strips the suffix, and sets the `sXX` tag.
* **🗣️ Dub/Sub Fallback:** Prioritizes Dubs; automatically falls back to Subtitles if the Dub fails.
* **🏷️ Plex-Standard Renaming:** Renames files to `Show Title - sXXeYY.mp4`.
* **📂 Archive Integration:** Moves files directly to your designated media library folder.

## 🛠️ Prerequisites
Ensure these are installed on your system:
* `bash` 5.0+
* `ani-cli` (Core downloader)
* `jq` (JSON parsing)
* `curl`

## 📦 Installation

### On Linux (Server / Desktop)
```Bash
# 1. Clone the repo
git clone [https://github.com/HexHillbilly/anifin.git](https://github.com/HexHillbilly/anifin.git)
cd anifin

# 2. Make executable and install to system path
chmod +x anifin
sudo cp anifin /usr/local/bin/
```
On Alpine (Laptop)
```Bash
apk add bash curl jq
# (Then follow the steps above)
```
## 🎮 Usage
Simply run the command:

```Bash
ani-plex
```
## Workflow
Query: Enter the anime name (e.g., Attack on Titan Season 3).

Verify: The script identifies the show, detects "Season 03", and shows total episodes.

Select: Enter the range (e.g., 1-12).

Process: The script loops through the range. It skips episodes you already have and downloads the missing ones.

## ⚙️ Configuration
Edit the variables at the top of the script to match your storage paths:

```Bash
ARCHIVE_DIR="/mnt/archive_big/Videos/Videos/TV"
TEMP_DIR="$HOME/Downloads/anime_temp"
```

Disclaimer: Anifin is an automation wrapper for ani-cli. The creator of this script hosts no content and is not responsible for the media accessed via third-party tools.
