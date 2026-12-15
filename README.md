# 📥 Easy YouTube Downloader

A lightweight, interactive command-line Python script for downloading YouTube videos in high or low resolution and extracting audio tracks using `pytube`.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![pytube](https://img.shields.io/badge/Library-pytube-red)
![colorama](https://img.shields.io/badge/CLI-colorama-green)

## 📸 Screenshots

### Main Menu
![Main Menu](./readme/main.png)

### Download Screen
![Download Screen](./readme/video.png)

## ✨ Features

- **Video Downloads**: Choose between highest resolution (`get_highest_resolution()`) or lowest resolution (`get_lowest_resolution()`), saved to the `Video/` directory.
- **Audio Downloads**: Extract audio-only streams (`get_audio_only()`), saved to the `Music/` directory.
- **URL Validation**: Validates `youtube.com` and `youtu.be` links via regular expression before starting a download.
- **Colorful CLI Interface**: Interactive terminal menu with randomized ANSI colors via `colorama` and animated text output.
- **Automatic Output Folders**: Automatically creates `Video/` and `Music/` directories if they do not already exist.

## 🛠️ Tech Stack

- **Language**: Python 3
- **Libraries**:
  - [`pytube`](https://pypi.org/project/pytube/) — YouTube stream fetching and downloading
  - [`colorama`](https://pypi.org/project/colorama/) — Cross-platform colored terminal output
- **Standard Library**: `os`, `re`, `random`, `time`, `datetime`

## 📁 Project Structure

```text
easy-youtube-dl-script/
├── Downloader/
│   └── Youtube.py      # Youtube class handling video/audio stream downloads
├── readme/
│   ├── main.png        # Main menu screenshot
│   └── video.png       # Download screen screenshot
├── main.py             # CLI entrypoint, menus, and URL validation
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Python 3.x
- `pip`

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Arbabpouri/easy-youtube-dl-script.git
   cd easy-youtube-dl-script
   ```

2. Install the required dependencies:
   ```bash
   pip install pytube colorama
   ```

## 💻 Usage

Run the script from the project root:

```bash
python main.py
```

Follow the interactive menu prompts:

1. **Main Menu**:
   - `1 ) Downlaod Video` — Opens the quality selection menu:
     - `1) High Quality` — Downloads the highest available resolution to `Video/`
     - `2) Low Quality` — Downloads the lowest available resolution to `Video/`
     - `3) Back` — Returns to the main menu
     - `4 ) Exit` — Exits the script
   - `2 ) Download Music` — Prompts for a YouTube URL and downloads the audio-only stream to `Music/`
   - `3 ) Exit` — Exits the script

2. Paste a valid YouTube URL (`youtube.com` or `youtu.be`) when prompted with `Give Link :`.
