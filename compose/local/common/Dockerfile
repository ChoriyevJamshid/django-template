FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

# Системные зависимости
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libpq-dev \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# Обновляем pip
RUN pip install --upgrade pip --no-cache-dir

# Копируем requirements
COPY requirements/ requirements/

# Устанавливаем зависимости
RUN pip install --no-cache-dir -r requirements/local.txt

# Код будет монтироваться через volumes
CMD ["celery", "-A", "src", "worker", "--loglevel=INFO"]
