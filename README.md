# 🎬 Ani-Plex (Smart Edition)
> **Automated Anime Downloader & Librarian for LuckyXP**

Ani-Plex is a "Smart Wrapper" for `ani-cli` designed to automate the downloading, renaming, and organizing of anime into a Plex-ready file structure.

## 🚀 Features
* **🧠 Smart Metadata:** Queries the **Jikan (MyAnimeList) API** to instantly fetch episode counts and status.
* **📅 Auto-Season Detection:** Uses Regex to detect "Season X" in titles (e.g., "Spy x Family Season 2"), strips the suffix, and sets the correct `s02` tag automatically.
* **🗣️ Dub/Sub Fallback:** Prioritizes Dubs (optional); automatically falls back to Subtitles if the Dub fails.
* **🏷️ Plex-Standard Renaming:** Renames files from generic `Episode 1.mp4` to `Show Title - s01e01.mp4`.
* **📂 Archive Integration:** Moves completed seasons directly to `/mnt/archive_big` and triggers a Plex Library Scan.

## 🛠️ Prerequisites
Ensure these are installed on your system (Alpine/Manjaro):
* `bash` 5.0+
* `ani-cli` (The core downloader)
* `jq` (Required for API parsing)
* `curl`

## 📦 Installation

### On Manjaro / Arch (Server)
```bash
# 1. Clone the repo
git clone [http://git.lucky.lan/Lagoon/ani-plex.git](http://git.lucky.lan/Lagoon/ani-plex.git)
cd ani-plex

# 2. Install to system path
sudo cp ani-plex /usr/local/bin/
sudo chmod +x /usr/local/bin/ani-plex
On Alpine (Laptop)
Bash
apk add bash curl jq
# (Then follow the steps above)
🎮 Usage
Simply run the command:

Bash
ani-plex
Workflow
Query: Enter the anime name (e.g., Attack on Titan Season 3).

Verify: The script identifies the show, detects "Season 03", and shows total episodes.

Select: Enter the range (e.g., 1-12 or just 1 for the first episode).

Relax: The script downloads, renames, moves, and refreshes Plex automatically.

⚙️ Configuration
Edit the variables at the top of the script to match your storage paths:

Bash
ARCHIVE_DIR="/mnt/archive_big/Videos/Videos/TV"
TEMP_DIR="$HOME/Downloads/anime_temp"
🛡️ Troubleshooting
"jq not found": Install jq (sudo pacman -S jq or apk add jq).

Download Fails: The script attempts Dub first. If a specific Dub is missing, it will retry as Sub. Check ani-cli updates if both fail.


---
