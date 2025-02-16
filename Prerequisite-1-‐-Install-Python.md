# Quick Python Installation Guide 
*for Windows, Linux and macOS*

## Windows

### 1. Official Python Installer
- Visit [python.org](https://www.python.org/) and [download](https://www.python.org/downloads/) the latest Python installer
- Run installer and check "Add Python to PATH"
- Click "Install Now" for standard installation

### 2. Microsoft Store
- Open Microsoft Store
- Search for "Python"
- Click "Get" on latest version
- Handles PATH and installation automatically

## Linux

### 1. Built-in Python
- Most Linux distributions include Python pre-installed
- Check version: `python3 --version`

### 2. Package Manager
- Ubuntu/Debian: `sudo apt update && sudo apt install python3`
- Fedora: `sudo dnf install python3`
- Arch: `sudo pacman -S python`

## macOS

### 1. Homebrew (Recommended)
```bash
# Install Homebrew if needed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Python
brew install python3
```

### 2. Official Python Installer
- Visit python.org and download macOS installer
- Run the .pkg file and follow installation wizard

*Note: All methods include pip (package installer) by default.*