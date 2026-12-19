
# Use a minimal base image with Python 3.13 (Debian bookworm)
FROM python:3.13-slim-bookworm

# Give pip more time and retries on slow connections
ENV PIP_DEFAULT_TIMEOUT=120
ENV PIP_RETRIES=10

# Set the working directory inside the container
WORKDIR /app

# Copy all files from the current directory to the container's /app directory
COPY . .

# Install Python dependencies listed in requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# Run the Streamlit application on port 8501
# 0.0.0.0 makes the application accessible outside the container
# XSRF protection is disabled for easier external access
CMD ["streamlit", "run", "app.py", "--server.port=8501", "--server.address=0.0.0.0", "--server.enableXsrfProtection=false"]
