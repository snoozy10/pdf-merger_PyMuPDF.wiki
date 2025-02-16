There are two broad steps to running the project "pdf‐merger_PyMuPDF":
1. Installing prerequisites- install python, install git
2. Running the program- clone repository, navigate to project directory, install dependencies, run the project
## Prerequisites Installation

### Windows
1. Install Python:
   - Download installer from python.org
   - Run installer and check "Add Python to PATH"
   - Click "Install Now"

2. Install Git:
   - Download from git-scm.com
   - Run installer with default options

### Linux (Ubuntu/Debian)
```bash
# Install Python and Git
sudo apt update
sudo apt install python3 python3-pip git
```

### macOS
```bash
# Install Homebrew if not installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Python and Git
brew install python git
```

## Running the Project

1. Clone the repository:
```bash
git clone https://github.com/your-username/your-repository
```

2. Navigate to project directory:
```bash
cd your-repository
```

3. Install dependencies:

Windows:
```bash
pip install -r requirements.txt
```
Linux/macOS:
```bash
pip3 install -r requirements.txt
```

4. Run the project:

Windows:
```bash
python main.py
```
Linux/macOS:
```bash
python3 main.py
```
***


## Troubleshooting
- If you get "command not found" for pip/python, ensure Python is in your PATH
- If you get permission errors on Linux/macOS, add `sudo` before pip commands
- If git clone fails, ensure you have the correct repository URL
***
