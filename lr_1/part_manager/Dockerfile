
FROM debian:bookworm-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

# Установка Python и графической библиотеки Tkinter
RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 \
    python3-tk \
    tk \
    fonts-dejavu-core \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Копирование программы
COPY part_manager.py .
COPY db.py .

# Запуск приложения
CMD ["python3", "part_manager.py"]
