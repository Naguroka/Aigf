# Aigf (OVA: Outrageous Voice Assistant)

A customizable AI voice assistant with a web based interface and profile management system. Features a local web UI for interaction and supports multiple user profiles with unique personality configurations.

## Features

- Interactive web based UI for voice assistant conversations
- Multiple user profile support with independent settings
- Configurable assistant personality and behavior
- Local deployment with no external API dependencies for the core engine
- Cross platform support (Windows and Linux)

## Tech Stack

- Python
- uv (package manager)
- HTML/CSS/JavaScript (web interface)

## Prerequisites

- Python 3.10 or higher
- [uv](https://docs.astral.sh/uv/) package manager

## Installation

1. Clone this repository:
```bash
git clone https://github.com/Naguroka/Aigf.git
cd Aigf/ova
```

2. Install dependencies using uv:
```bash
uv sync
```

## Usage

**On Windows:**
```bash
start.bat
```

Or use the full launcher:
```bash
ova.bat
```

**On Linux:**
```bash
./ova.sh
```

The web interface will open in your browser for interaction.

## Project Structure

```
Aigf/
  ova/
    ova/            # Core assistant engine
    profiles/       # User profile configurations
    index.html      # Web interface
    pyproject.toml  # Dependencies
    ova.bat         # Windows launcher
    ova.sh          # Linux launcher
```
