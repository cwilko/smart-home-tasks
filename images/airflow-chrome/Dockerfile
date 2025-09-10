FROM wilkobets/airflow:latest

# Switch to root to install system packages
USER root

# Install ChromeDriver and dependencies for ARM64
RUN apt-get update && \
    apt-get install -y \
        chromium \
        chromium-driver \
        && apt-get clean \
        && rm -rf /var/lib/apt/lists/*

# Verify ChromeDriver installation
RUN chromedriver --version

# Switch back to airflow user before installing Python packages
USER airflow

# Install Python dependencies for web scraping tasks
COPY requirements.txt /tmp/requirements.txt
RUN pip install --no-cache-dir -r /tmp/requirements.txt

# Set environment variables for Chrome
ENV CHROME_BIN=/usr/bin/chromium
ENV CHROMEDRIVER_PATH=/usr/bin/chromedriver

# Verify installation
RUN python -c "from selenium import webdriver; from selenium.webdriver.chrome.options import Options; print('Selenium imports successful')"