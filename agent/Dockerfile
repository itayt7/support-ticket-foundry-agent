FROM python:3.12-slim

WORKDIR /app/user_agent

# Copy requirements first — pip install layer is cached independently of code changes
COPY requirements.txt .
RUN pip install --timeout=600 --retries=5 -r requirements.txt

# Copy agent code (changes here don't bust the pip cache above)
COPY . .

EXPOSE 8088

CMD ["python", "main.py"]
