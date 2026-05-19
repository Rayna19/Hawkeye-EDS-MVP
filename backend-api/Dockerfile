from python:3.11-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y gcc libpg-dev && rm -rf /var/lib/apt/lists/
*

COPY requirements.txt.
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Create non-root user for security
RUN useradd -m -u 1000 hawkeye && chown -R hawkeye:hawkeye /app
USER hawkeye

EXPOSE 8000

CMB ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
