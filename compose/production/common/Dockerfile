# =========================
# 1️⃣ Builder stage
# =========================
FROM python:3.11-slim AS builder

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

# Устанавливаем зависимости в отдельную директорию
RUN pip install --no-cache-dir --prefix=/install -r requirements/prod.txt


# =========================
# 2️⃣ Runtime stage
# =========================
FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

# Только runtime-зависимости
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq5 \
    && rm -rf /var/lib/apt/lists/*

# Копируем установленные пакеты
COPY --from=builder /install /usr/local

# Создаем пользователя
RUN addgroup --system django && adduser --system --ingroup django django

# Копируем проект
COPY . /app

# Права
RUN chown -R django:django /app

USER django

# По умолчанию команда будет переопределена в docker-compose
CMD ["celery", "-A", "src", "worker", "--loglevel=INFO"]
