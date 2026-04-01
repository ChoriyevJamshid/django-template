FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

# Системные зависимости
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libpq-dev \
    gcc \
    curl \
    && rm -rf /var/lib/apt/lists/*

RUN pip install --upgrade pip --no-cache-dir

COPY requirements/ requirements/
RUN pip install --no-cache-dir -r requirements/local.txt

# Код будет монтироваться через volumes
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
