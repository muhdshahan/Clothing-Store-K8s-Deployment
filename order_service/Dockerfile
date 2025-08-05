FROM python:3.11-slim 

# Set working dire
WORKDIR /app

# Copy requirements from root level 
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Run app
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "5000"]