FROM python:3.11-alpine

WORKDIR /app
COPY requirements.txt .

# Upgrade pip so pyproject.toml packages install cleanly
RUN pip install --upgrade pip setuptools wheel

RUN pip install -r requirements.txt

COPY . .

ENV PORT=5000
EXPOSE 5000

CMD ["python", "app.py"]
