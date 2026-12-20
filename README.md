# cicd-python-app

Учебный CI pipeline для Python (задание из `rurewa/imfua`, раздел DevOps/CI_CD).

## Навигация
- [Сводный репозиторий со всеми решениями](https://github.com/antafre/imfua-solutions)
- [Сводка CI/CD в общем репозитории](https://github.com/antafre/imfua-solutions/tree/main/DevOps/CI_CD)

## Что реализовано
- Линтинг (`flake8`) и тесты (`pytest`) в GitHub Actions
- Matrix по версиям Python (`3.10`, `3.11`, `3.12`, `3.13`)
- Сборка Docker-образа после успешных тестов

## Важные файлы
- Workflow: [`.github/workflows/ci.yml`](./.github/workflows/ci.yml)
- Приложение: [`myapp/app.py`](./myapp/app.py)
- Тесты: [`tests/test_app.py`](./tests/test_app.py)
- Dockerfile: [`Dockerfile`](./Dockerfile)

## Реальные запуски Actions
- Последний успешный run: https://github.com/antafre/cicd-python-app/actions/runs/50578554828
- Все runs: https://github.com/antafre/cicd-python-app/actions

> Примечание: первый запуск падал из-за Python 3.9 на `ubuntu-latest`; matrix был исправлен, повторный запуск успешный.
