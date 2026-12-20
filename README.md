# Flask Review Project — A

Учебный Flask-проект лабораторной работы 2.

## Требования
- Python 3.12 (фактически использован Python 3.14.1)
- Git

## Установка
python -m venv .venv
source .venv/Scripts/activate
python -m pip install -r requirements.txt

## Запуск сервера
python app.py
Открыть http://127.0.0.1:8080

## Доступные URL
- `/` → Hello, World!
- `/about` → About this laboratory project
- `/health` → {"status": "ok"}

## Тесты
python -m pytest -q
