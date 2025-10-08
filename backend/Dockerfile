# TODO: Add base image (e.g., python:3.9-slim)
# TODO: Copy backend code
# TODO: Install dependencies
# TODO: Run backend app

# Use official Python image
FROM python:3.9-slim

WORKDIR /app

# Copy dependencies and install
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy backend code
COPY . .

# Expose port
EXPOSE 5000

# Start FastAPI using Uvicorn
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "5000"]
