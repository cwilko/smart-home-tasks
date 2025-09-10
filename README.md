# Smart Home Tasks - Docker Images

This repository contains Docker images for specialized Airflow tasks that require custom environments or dependencies.

## Images

### airflow-chrome (`wilkobets/airflow-chrome:latest`)

Docker image for web scraping tasks using Selenium WebDriver with ChromeDriver.

**Features:**
- ARM64 optimized for Raspberry Pi deployment
- Pre-installed Chromium and ChromeDriver
- Python dependencies: scipy, selenium, webdriver-manager
- Based on `wilkobets/airflow:latest`

**Usage in Airflow:**
```python
@task.kubernetes(
    image="wilkobets/airflow-chrome:latest",
    namespace="actions",
    name="web-scraping-task",
)
def scrape_web_data():
    # Task implementation
```

## CI/CD

Automated builds are triggered by:
- Manual workflow dispatch
- Push to main branch
- Pull requests

Images are built for ARM64 architecture and pushed to Docker Hub.