# FB Comment Automation Tool

A powerful Streamlit-based automation tool for managing Facebook comments with multi-account support and image upload capabilities.

## ⚠️ Important: Deployment Requirements

This app requires **Chrome/Chromium browser** and **Selenium WebDriver** to function. It **cannot run on Streamlit Cloud** as-is because Streamlit Cloud doesn't have browser support.

## Deployment Options

### Option 1: Local Machine (Recommended for Testing)
```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

**Requirements:**
- Python 3.8+
- Chrome or Chromium browser installed
- 2GB+ RAM available

### Option 2: Self-Hosted Server/VPS
Deploy on any Linux server with:
- Ubuntu/Debian with Chrome installed: `sudo apt-get install chromium`
- Python 3.8+
- Basic setup:
```bash
git clone <your-repo>
cd <repo-folder>
pip install -r requirements.txt
streamlit run streamlit_app.py --server.port 8501
```

### Option 3: Docker Deployment (Best for Production)
Create `Dockerfile`:
```dockerfile
FROM python:3.11-slim
RUN apt-get update && apt-get install -y chromium chromium-driver && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 8501
CMD ["streamlit", "run", "streamlit_app.py", "--server.port", "8501", "--server.address", "0.0.0.0"]
```

Then run: `docker build -t fb-comment-tool . && docker run -p 8501:8501 fb-comment-tool`

### Option 4: Heroku/PythonAnywhere (with Chrome)
- Requires buildpacks for Chrome support
- More complex configuration needed

## Features

✨ **Multi-Cookie Support**
- Add multiple accounts via direct input or file upload
- Use up to 10 different accounts simultaneously

📸 **Image Sending**
- Optionally attach images to comments
- Support for JPG, PNG, and GIF formats

🎨 **Modern Design**
- Beautiful glass-morphism UI
- Custom gradient buttons and effects
- Professional color scheme with dark theme

🔒 **Security**
- Encrypted cookie storage
- Secure session management
- Protected database encryption

## Local Usage

1. **Install Chrome/Chromium:**
   - macOS: `brew install --cask chromium` or already have Chrome
   - Linux: `sudo apt-get install chromium`
   - Windows: Download from [chromium.org](https://chromium.org)

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the app:**
   ```bash
   streamlit run streamlit_app.py
   ```

4. **Access:** Open `http://localhost:8501`

## Cookie Format

Cookies should be semicolon-separated key-value pairs:
```
cookie_name1=value1; cookie_name2=value2; cookie_name3=value3
```

## Important Notes

- This tool requires a working Chrome/Chromium installation
- Ensure you have proper permission to automate on the targeted posts
- Use responsibly and in compliance with Facebook's terms of service
- **Not suitable for Streamlit Cloud** - deploy locally or self-hosted

## File Structure

```
├── streamlit_app.py          # Main application
├── database.py               # User database & encryption
├── keep_alive.py            # Memory optimization
├── main.py                  # Memory monitoring utility
├── requirements.txt         # Python dependencies
├── .streamlit/config.toml   # Streamlit configuration
├── Dockerfile              # For Docker deployment
└── README.md              # This file
```

---

**Disclaimer**: This tool is for educational purposes. Ensure compliance with Facebook's ToS and local regulations.
