# Part Manager — запуск через Docker

## Описание проекта

Part Manager — графическое приложение для учёта компьютерных комплектующих. Программа разработана на Python с использованием библиотеки Tkinter и базы данных SQLite.

Приложение позволяет:
- Добавлять комплектующие.
- Просматривать список комплектующих.
- Изменять данные.
- Удалять записи.
- Сохранять информацию в базе данных SQLite.

Исходный проект: [Desktop GUI App With Python & Tkinter](https://github.com/nihathalici/Desktop-GUI-App-With-Python---Tkinter).

В рамках лабораторной работы № 8 проект был подготовлен для запуска в Docker. Добавлены Dockerfile и .dockerignore, настроен запуск графического приложения через X-сервер VcXsrv.

## Используемые технологии

- Python 3
- Tkinter
- SQLite
- Docker Desktop
- VcXsrv

## Структура проекта

```text
part_manager/
├── Dockerfile
├── .dockerignore
├── part_manager.py
├── db.py
└── store.db
```

Файл store.db создаётся автоматически при первом запуске программы, если его ещё нет.

## Инструкция по запуску

### 1. Установить Docker Desktop

Скачать и установить Docker Desktop, запустить его и дождаться статуса Engine running.

### 2. Настроить VcXsrv

Запустить XLaunch и выбрать:

1. Multiple windows.
2. Start no client.
3. Disable access control.

Нажать Finish и оставить VcXsrv работающим.

### 3. Перейти в папку проекта

Открыть PowerShell в корне репозитория и выполнить:

```powershell
cd lr_1/part_manager
```

### 4. Собрать Docker-образ

```powershell
docker build -t part-manager .
```

### 5. Запустить приложение

```powershell
docker run --rm -it -e DISPLAY=host.docker.internal:0.0 -v "${PWD}:/app" -w /app part-manager
```

После запуска на рабочем столе Windows появится графическое окно Part Manager.

## Сохранение данных

Для подключения папки проекта к контейнеру используется параметр `-v "${PWD}:/app"`.

База данных SQLite хранится в файле store.db в папке проекта. Благодаря подключению папки данные сохраняются на компьютере даже после завершения и удаления временного контейнера.

## Завершение работы

Для остановки приложения закрыть его окно или нажать Ctrl+C в PowerShell.

Контейнер автоматически удаляется после завершения работы благодаря параметру `--rm`. Файл базы данных store.db остаётся в папке проекта.

## Авторство

Исходный код приложения основан на проекте nihathalici и учебном примере Brad Traversy / Traversy Media. Docker-конфигурация добавлена в рамках лабораторной работы № 8.
