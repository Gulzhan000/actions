# Автоматическое обновление Nginx

Лабораторная работа с GitHub Actions и self-hosted runner на Ubuntu.

После push в `main` workflow копирует `nginx/taskboard.conf` в staging-каталог. Скрипт на сервере проверяет конфигурацию через `nginx -t` и выполняет reload. При ошибке возвращается предыдущий файл.

## Файлы

- `nginx/taskboard.conf` — конфигурация Nginx для TaskBoard.
- `.github/workflows/deploy.yml` — автоматическое развёртывание.
- `server/deploy-taskboard-nginx` — копия root-owned скрипта с сервера.
- `server/taskboard.service` — запуск существующего приложения на Ubuntu.
- `server/taskboard-nginx.sudoers` — разрешение на запуск deployment-скрипта.
- `REPORT.docx` — отчёт Word с результатами, снимками экранов и ответами на 10 вопросов.
- `REPORT.md` — текстовая версия отчёта.
- `screenshots/` — реальные снимки GitHub Actions и TaskBoard.
- `evidence/` — журналы workflow и проверки Ubuntu.

## Стенд

Используется виртуальная машина `ubuntu_devops` в Oracle VirtualBox. TaskBoard работает на `127.0.0.1:8000`, Nginx — на порту 80. Runner запускается как сервис от пользователя `github-runner` с меткой `taskboard-nginx`.

Для подключения с этого компьютера настроен NAT VirtualBox. Сайт открывается на `http://localhost:8084/`, SSH доступен на порту `2222`. При проверке SSH использован прежний ключ этой же виртуальной машины: `ssh -p 2222 -o HostKeyAlias=172.17.242.87 gulzhan@127.0.0.1`. В самой Ubuntu адрес Nginx — `http://127.0.0.1/`.

Runner не входит в группы `sudo` и `docker`. Через sudo ему разрешён только `/usr/local/sbin/deploy-taskboard-nginx`. Скрипт принадлежит `root:root` и имеет права `750`. Регистрационный токен в репозитории не хранится.

## Проверка

```bash
curl http://SERVER_IP/nginx-status
curl -I http://SERVER_IP/
curl http://SERVER_IP/version
```

В ответах должен быть заголовок `X-Deployment: GitHub-Actions`. TaskBoard открывается по адресу `http://SERVER_IP/`.

Workflow запускается при изменении конфигурации или самого workflow в `main`, а также вручную через Actions → Deploy Nginx Configuration → Run workflow.

## Выполненные проверки

1. [Первое автоматическое развёртывание](https://github.com/Gulzhan000/actions/actions/runs/47694457369) — Success после настройки runner и исправления переносов строк в серверном скрипте.
2. [Конфигурация без точки с запятой](https://github.com/Gulzhan000/actions/actions/runs/48024075299) — ожидаемый Failed. Предыдущий файл восстановлен, TaskBoard продолжил работать.
3. [Исправленная конфигурация](https://github.com/Gulzhan000/actions/actions/runs/48024302552) — Success.
4. [Добавление /version](https://github.com/Gulzhan000/actions/actions/runs/48024459887) — Success. Ответ: `TaskBoard Nginx Config v2`.

Итоговые GET-запросы к `/`, `/nginx-status`, `/version` и `/api/health` возвращают 200. В ответах есть `X-Deployment: GitHub-Actions`. У главной страницы FastAPI нет обработчика HEAD, поэтому `curl -I /` возвращает 405; доступность TaskBoard проверена через GET.

Файлы для Linux используют LF. Runner, TaskBoard и Nginx установлены как сервисы с автозапуском. Для работы автоматического развёртывания виртуальная машина должна быть включена и иметь доступ к интернету.
