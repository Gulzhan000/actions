# Автоматическое обновление Nginx

Лабораторная работа с GitHub Actions и self-hosted runner на Ubuntu.

После push в `main` workflow копирует `nginx/taskboard.conf` в staging-каталог. Скрипт на сервере проверяет конфигурацию через `nginx -t` и выполняет reload. При ошибке возвращается предыдущий файл.

## Файлы

- `nginx/taskboard.conf` — конфигурация Nginx для TaskBoard.
- `.github/workflows/deploy.yml` — автоматическое развёртывание.
- `server/deploy-taskboard-nginx` — копия root-owned скрипта с сервера.
- `server/taskboard.service` — запуск существующего приложения на Ubuntu.

## Стенд

Используется виртуальная машина `ubuntu_devops` в Oracle VirtualBox. TaskBoard работает на `127.0.0.1:8000`, Nginx — на порту 80. Runner запускается как сервис от пользователя `github-runner` с меткой `taskboard-nginx`.

Runner не входит в группы `sudo` и `docker`. Через sudo ему разрешён только `/usr/local/sbin/deploy-taskboard-nginx`. Скрипт принадлежит `root:root` и имеет права `750`. Регистрационный токен в репозитории не хранится.

## Проверка

```bash
curl http://SERVER_IP/nginx-status
curl -I http://SERVER_IP/
curl http://SERVER_IP/version
```

В ответах должен быть заголовок `X-Deployment: GitHub-Actions`. TaskBoard открывается по адресу `http://SERVER_IP/`.

Workflow запускается при изменении конфигурации или самого workflow в `main`, а также вручную через Actions → Deploy Nginx Configuration → Run workflow.
