# Анализатор страниц (Python Flask)

[![hexlet-check](https://github.com/violalala123/python-project-83/actions/workflows/hexlet-check.yml/badge.svg)](https://github.com/violalala123/python-project-83/actions)

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=violalala123_python-project-83&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=violalala123_python-project-83)

Создадите полноценное веб-приложение, которое выполняет запросы по сети и сохраняет данные в базу. Настроите CI и выполните деплой.

Учебный проект Хекслета: https://ru.hexlet.io/programs/python
Как это должно работать: https://files.hexlet.app/a/vfyo3a

### Демо
[Анализатор страниц](https://python-project-83-production-bf1f.up.railway.app)

*Примечание: приложение и база данных размещены на бесплатном тарифе Railway, поэтому после простоя первый запрос может занять несколько секунд.*

## Стек

- Python, Flask, Jinja2
- PostgreSQL
- Gunicorn, `uv`, `Makefile`

## Установка

```bash
git clone https://github.com/violalala123/python-project-83.git
cd python-project-83
```
- Установите зависимости: `make install`
- Создайте файл `.env` в корне проекта и укажите `DATABASE_URL` и `SECRET_KEY`:
  `DATABASE_URL=postgresql://user:password@localhost:5432/page_analyzer`
  `SECRET_KEY=your_secret_key`
- Примените схему базы данных: `psql -a -d "$DATABASE_URL" -f database.sql`

## Использование

- Запуск сервера в режиме разработки: `make dev`
- Запуск в production-режиме: `make start`
- Проверка линтером: `make lint`

---

<details>
<summary>Автоматические тесты Хекслета</summary>

Тесты запускаются на каждый коммит. За запуск отвечает файл `.github/workflows/hexlet-check.yml` — не удаляйте и не переименовывайте ни его, ни репозиторий.

</details>

## О Хекслете

[Хекслет](https://ru.hexlet.io/) — школа программирования: авторские программы обучения с практикой, поддержкой наставников и реальными проектами, которые остаются в резюме. Этот репозиторий — один из таких проектов.
