# Chrome/Chromium and ChromeDriver Setup Guide

This guide explains how to set up Chrome or Chromium browser and the corresponding ChromeDriver for running the Ultimate Guitar Archive Scraper.

## Which Browser Should I Use?

**Short Answer:** You can use either **Chrome** or **Chromium**. Both work fine with this project.

**Recommendation:**
- **For Windows/macOS users**: Use **Google Chrome** (easier to install and manage)
- **For Linux users**: Either works, but **Chrome for Testing** is recommended for consistency
- **Both installed?** No problem! Just make sure your ChromeDriver version matches the browser you're using

### Chrome vs Chromium - What's the Difference?

- **Google Chrome**: The official Google browser with automatic updates, proprietary codecs, and Google integration
- **Chromium**: The open-source base that Chrome is built on, without Google-specific features
- **Chrome for Testing**: A special Chrome build designed for automation and testing (recommended for this project)

## Which ChromeDriver Do I Need?

**ChromeDriver version MUST match your browser version exactly.**

### Finding Your Browser Version

**Google Chrome:**
1. Open Chrome
2. Go to `chrome://version/` in the address bar
3. Look at the first line - example: "Version 138.0.7204.157"

**Chromium:**
1. Open Chromium
2. Go to `chromium://version/` or `chrome://version/`
3. Look at the first line for the version number

### This Project Uses Version 138.0.7204.157

The setup scripts in this project (see `setup-env.sh` and `Dockerfile`) use:
- **Browser Version**: 138.0.7204.157
- **ChromeDriver Version**: 138.0.7204.157

If you use the automated setup scripts, these are installed automatically. If you're doing a manual setup, you should either:
1. Use the same versions (138.0.7204.157), OR
2. Use a different matched pair of browser + ChromeDriver versions

## Installation Instructions

### Option 1: Automated Setup (Linux - Recommended)

The easiest way on Linux is to use the provided setup script:

```bash
./setup-env.sh
```

This script will:
- Install all system dependencies
- Download Chrome for Testing (version 138.0.7204.157)
- Download matching ChromeDriver
- Set up a Python virtual environment
- Install Python dependencies

### Option 2: Manual Setup

#### Windows

**Step 1: Install Google Chrome**

Download and install from: https://www.google.com/chrome/

**Step 2: Download ChromeDriver**

1. Visit: https://googlechromelabs.github.io/chrome-for-testing/#stable
2. Find your Chrome version (check `chrome://version/`)
3. Download the Windows ChromeDriver zip file matching your version
4. Extract `chromedriver.exe` to a permanent location (e.g., `C:\chromedriver\`)

**Step 3: Add ChromeDriver to PATH**

Method A - Via System Properties (Permanent):
1. Right-click "This PC" or "My Computer" → Properties
2. Click "Advanced system settings"
3. Click "Environment Variables"
4. Under "System Variables" or "User Variables", find "Path"
5. Click "Edit" → "New"
6. Add the directory containing `chromedriver.exe` (e.g., `C:\chromedriver\`)
7. Click OK on all dialogs
8. **Restart your terminal/command prompt**

Method B - Via Command Line (Temporary):
```powershell
# Add to PATH for current session only
$env:PATH += ";C:\chromedriver\"

# Verify it works
chromedriver --version
```

Method C - Set CHROMEDRIVER_PATH environment variable:
```powershell
# Permanent (requires new terminal)
[System.Environment]::SetEnvironmentVariable("CHROMEDRIVER_PATH", "C:\chromedriver\chromedriver.exe", "User")

# Temporary (current session)
$env:CHROMEDRIVER_PATH = "C:\chromedriver\chromedriver.exe"
```

**Step 4: Verify Installation**

```powershell
# Check Chrome version
"C:\Program Files\Google\Chrome\Application\chrome.exe" --version

# Check ChromeDriver version (should match Chrome version)
chromedriver --version
```

#### macOS

**Step 1: Install Google Chrome**

Download from: https://www.google.com/chrome/

Or use Homebrew:
```bash
brew install --cask google-chrome
```

**Step 2: Download ChromeDriver**

Using Homebrew (easiest):
```bash
brew install chromedriver
```

Manual download:
1. Visit: https://googlechromelabs.github.io/chrome-for-testing/#stable
2. Download the macOS ChromeDriver matching your Chrome version
3. Extract and move to `/usr/local/bin/`:
```bash
unzip chromedriver-mac64.zip
sudo mv chromedriver-mac64/chromedriver /usr/local/bin/
sudo chmod +x /usr/local/bin/chromedriver
```

**Step 3: Allow ChromeDriver to Run**

macOS security may block ChromeDriver:
```bash
# Remove quarantine attribute
xattr -d com.apple.quarantine /usr/local/bin/chromedriver

# Or go to System Preferences → Security & Privacy → Allow
```

**Step 4: Verify Installation**

```bash
# Check Chrome version
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --version

# Check ChromeDriver version
chromedriver --version
```

#### Linux (Manual Setup)

**Step 1: Download Chrome for Testing**

```bash
# Create directory for Chrome
sudo mkdir -p /opt/chrome

# Download Chrome for Testing (version 138.0.7204.157)
wget -q -O chrome-linux64.zip https://storage.googleapis.com/chrome-for-testing-public/138.0.7204.157/linux64/chrome-linux64.zip

# Extract and install
unzip chrome-linux64.zip
sudo mv chrome-linux64/* /opt/chrome/
rm chrome-linux64.zip

# Create symbolic link
sudo ln -sf /opt/chrome/chrome /usr/bin/chromium
```

**Step 2: Download ChromeDriver**

```bash
# Download ChromeDriver (matching version 138.0.7204.157)
wget -q -O chromedriver-linux64.zip https://storage.googleapis.com/chrome-for-testing-public/138.0.7204.157/linux64/chromedriver-linux64.zip

# Extract and install
unzip -j chromedriver-linux64.zip chromedriver-linux64/chromedriver
sudo mv chromedriver /usr/bin/
sudo chmod +x /usr/bin/chromedriver
rm chromedriver-linux64.zip
```

**Step 3: Install Dependencies**

> **Note:** For Ubuntu 22.04 or older, replace `libasound2t64` with `libasound2` in the command below.

```bash
sudo apt-get update && sudo apt-get install -y \
    fonts-liberation \
    libasound2t64 \
    libatk-bridge2.0-0 \
    libatk1.0-0 \
    libatspi2.0-0 \
    libcups2 \
    libdbus-1-3 \
    libdrm2 \
    libgtk-3-0 \
    libnspr4 \
    libnss3 \
    libx11-6 \
    libxcomposite1 \
    libxdamage1 \
    libxext6 \
    libxfixes3 \
    libxrandr2 \
    libxss1 \
    libxtst6 \
    xdg-utils
```

**Step 4: Verify Installation**

```bash
# Check Chrome version
chromium --version

# Check ChromeDriver version
chromedriver --version
```

## Troubleshooting

### "ChromeDriver version doesn't match Chrome version"

This is the most common issue. Solutions:

1. **Check versions match:**
```bash
# Chrome version
chrome --version  # or chromium --version

# ChromeDriver version
chromedriver --version
```

2. **Download matching ChromeDriver:**
- Visit: https://googlechromelabs.github.io/chrome-for-testing/
- Find the exact version matching your Chrome browser
- Download and replace your ChromeDriver

### "chromedriver not found" or "command not found"

**Windows:**
```powershell
# Check if it's in PATH
where chromedriver

# If not found, add to PATH or set CHROMEDRIVER_PATH
$env:CHROMEDRIVER_PATH = "C:\path\to\chromedriver.exe"
```

**Linux/macOS:**
```bash
# Check if it's in PATH
which chromedriver

# If not found, check if it's installed
ls -la /usr/bin/chromedriver
ls -la /usr/local/bin/chromedriver

# Add to PATH if needed
export PATH=$PATH:/path/to/chromedriver/directory

# Or set CHROMEDRIVER_PATH
export CHROMEDRIVER_PATH=/usr/bin/chromedriver
```

### "SessionNotCreatedException" when running the script

This means ChromeDriver can't communicate with Chrome. Check:

1. Both Chrome and ChromeDriver are the same version
2. Chrome/Chromium is properly installed
3. On Linux: Install all required dependencies (see Linux setup section)

### I have both Chrome and Chromium installed - which one is used?

The script will use whichever browser is available. If you have both:

1. **Set environment variable** to specify which one:
```bash
# Use this Chrome binary
export CHROME_BIN=/path/to/chrome

# Example for Linux with Chrome for Testing
export CHROME_BIN=/opt/chrome/chrome
```

2. **Check which one is being used** in the script output when you run it - it will print the Chrome binary location

## Environment Variables Reference

The script recognizes these environment variables:

| Variable | Description | Example |
|----------|-------------|---------|
| `CHROMEDRIVER_PATH` | Full path to ChromeDriver executable | `/usr/bin/chromedriver` or `C:\chromedriver\chromedriver.exe` |
| `CHROME_BIN` | Full path to Chrome/Chromium binary | `/opt/chrome/chrome` or `/usr/bin/chromium` |
| `PATH` | System PATH (should include ChromeDriver directory) | `/usr/bin:/usr/local/bin` |

## Quick Reference: Download Links

### Official Chrome for Testing
- Main page: https://googlechromelabs.github.io/chrome-for-testing/
- Direct downloads: https://storage.googleapis.com/chrome-for-testing-public/

### This Project's Versions (138.0.7204.157)

**Chrome for Testing:**
- Linux: https://storage.googleapis.com/chrome-for-testing-public/138.0.7204.157/linux64/chrome-linux64.zip
- Windows: https://storage.googleapis.com/chrome-for-testing-public/138.0.7204.157/win64/chrome-win64.zip
- macOS: https://storage.googleapis.com/chrome-for-testing-public/138.0.7204.157/mac-x64/chrome-mac-x64.zip

**ChromeDriver:**
- Linux: https://storage.googleapis.com/chrome-for-testing-public/138.0.7204.157/linux64/chromedriver-linux64.zip
- Windows: https://storage.googleapis.com/chrome-for-testing-public/138.0.7204.157/win64/chromedriver-win64.zip
- macOS: https://storage.googleapis.com/chrome-for-testing-public/138.0.7204.157/mac-x64/chromedriver-mac-x64.zip

## Need Help?

If you're still having issues:

1. Make sure Chrome/Chromium and ChromeDriver versions match exactly
2. Verify ChromeDriver is in your PATH or CHROMEDRIVER_PATH is set
3. On Linux, ensure all dependencies are installed (see `setup-env.sh`)
4. Try running `chromedriver --version` and `chrome --version` to debug
5. Check the script output - it prints debugging information about Chrome setup

## Using Docker (Recommended Alternative)

If you're having trouble with local setup, consider using Docker instead:

```bash
# Build the container (everything is pre-configured)
docker build -t ug-archive .

# Run the scraper
docker run --rm -v $(pwd)/output:/app/output ug-archive python main.py --max-bands 5 --outdir /app/output
```

The Docker container has Chrome for Testing and ChromeDriver pre-installed with matching versions.
