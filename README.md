# 🎬 Ani-Plex (Smart Librarian Edition)
> **Automated Anime Downloader & Manager for LuckyXP**

Ani-Plex is a "Smart Wrapper" for `ani-cli` designed to automate the downloading, renaming, and organizing of anime into a Plex-ready file structure.

## 🚀 Features
* **🧠 Smart Metadata:** Queries the **Jikan (MyAnimeList) API** to fetch episode counts and standardize titles.
* **⏭️ Duplicate Skipping:** Checks your Archive before downloading. If `Episode 05` exists, it skips it automatically.
* **📅 Auto-Season Detection:** Regex logic detects "Season X" in titles, strips the suffix, and sets the `sXX` tag.
* **🗣️ Dub/Sub Fallback:** Prioritizes Dubs; automatically falls back to Subtitles if the Dub fails.
* **🏷️ Plex-Standard Renaming:** Renames files to `Show Title - sXXeYY.mp4`.
* **📂 Archive Integration:** Moves files directly to `/mnt/archive_big/Videos/Videos/TV/{CleanTitle}/`.

## 🛠️ Prerequisites
Ensure these are installed on your system:
* `bash` 5.0+
* `ani-cli` (Core downloader)
* `jq` (JSON parsing)
* `curl`

## 📦 Installation

### On Manjaro / Arch (Server)
```Bash
# 1. Clone the repo
git clone [http://git.lucky.lan/Lagoon/ani-plex.git](http://git.lucky.lan/Lagoon/ani-plex.git)
cd ani-plex

# 2. Install to system path
sudo cp ani-plex /usr/local/bin/
sudo chmod +x /usr/local/bin/ani-plex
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
