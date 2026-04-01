# =========================
# 1️⃣ Builder
# =========================
FROM python:3.11-slim AS builder

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libpq-dev \
    gcc \
    && rm -rf /var/lib/apt/lists/*

RUN pip install --upgrade pip --no-cache-dir

COPY requirements/ requirements/
RUN pip install --no-cache-dir --prefix=/install -r requirements/prod.txt

# Копируем код
COPY . /app

# Временные переменные только для стадии сборки (collectstatic не требует реальных значений)
ENV DJANGO_SETTINGS_MODULE=src.settings.production
ENV DEBUG=False
ENV DJANGO_SECRET_KEY=dummy-build-secret-key-not-used-in-production
ENV DB_TYPE=sqlite
ENV DB_ENGINE=django.db.backends.sqlite3
ENV DB_NAME=dummy
ENV DB_USER=dummy
ENV DB_PASSWORD=dummy
ENV DB_HOST=localhost
ENV DB_PORT=5432
ENV PGBOUNCER_HOST=localhost
ENV PGBOUNCER_PORT=5432
ENV REDIS_URL=redis://localhost:6379/0

RUN python manage.py collectstatic --noinput


# =========================
# 2️⃣ Runtime
# =========================
FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq5 \
    postgresql-client \
    netcat-openbsd \
    curl \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /install /usr/local
COPY --from=builder /app /app

RUN addgroup --system django && adduser --system --ingroup django django
RUN chown -R django:django /app

COPY compose/production/django/entrypoint.sh /app/entrypoint.sh
RUN chmod +x /app/entrypoint.sh && chown django:django /app/entrypoint.sh

USER django

ENTRYPOINT ["/app/entrypoint.sh"]
