# Автоматическое обновление Nginx

Лабораторная работа. Выполнила: Гулжан Ашуубаева.

Настроила обновление конфигурации Nginx через GitHub Actions на Ubuntu. После push файл проверяется и применяется без ручного копирования. Проверила рабочую конфигурацию, откат при синтаксической ошибке и добавление маршрута /version.

[Репозиторий с конфигурацией и результатами](https://github.com/Gulzhan000/actions)

## 1. Подготовка Ubuntu и TaskBoard

Использовала машину ubuntu_devops в Oracle VirtualBox, Ubuntu 26.04.1 LTS и существующее приложение TaskBoard на FastAPI с PostgreSQL. Установила Nginx 1.28.3 и настроила запуск TaskBoard как systemd-сервиса от пользователя gulzhan. Приложение слушает 127.0.0.1:8000, Nginx принимает запросы на порту 80.

Из-за смены сети подключила виртуальную машину через NAT VirtualBox. С Windows сайт доступен на http://localhost:8084, SSH — на локальном порту 2222. Внутри Ubuntu workflow обращается к http://127.0.0.1, поэтому адрес сервера в нём не нужен.

Конфигурацию положила в /etc/nginx/sites-available/taskboard.conf и включила ссылкой из sites-enabled. Стандартный сайт отключила. Проверка nginx -t прошла, TaskBoard и /nginx-status стали доступны через прокси.

```text
$ Проверка служб и HTTP
nginx: active
taskboard: active
GET /: 200
GET /api/health: 200
GET /nginx-status: 200
X-Deployment: GitHub-Actions
```

У TaskBoard метод HEAD для главной страницы возвращает 405, поэтому доступность приложения дополнительно проверяла запросом GET: он возвращает 200. Само приложение не изменяла.

## 2. Self-hosted runner и права

С официальной страницы GitHub загрузила runner 2.338.2 для Linux x64 и проверила SHA256 пакета. Установила его в /home/github-runner/actions-runner, зарегистрировала только для Gulzhan000/actions с именем ubuntu_devops и меткой taskboard-nginx. Через svc.sh установила сервис от пользователя github-runner. На странице GitHub runner появился со статусом Idle.

![Runner ubuntu_devops доступен и имеет метку taskboard-nginx](screenshots/runner-idle.png)

Создала staging-каталог /var/lib/taskboard-nginx/incoming с владельцем github-runner и правами 750. Пользователь runner не входит в sudo и docker. В sudoers разрешена только одна команда:

```text
$ /etc/sudoers.d/taskboard-nginx
github-runner ALL=(root) NOPASSWD: /usr/local/sbin/deploy-taskboard-nginx
```

Deployment-скрипт принадлежит root:root и имеет права 750. Проверка visudo прошла, runner не может редактировать скрипт. В скрипте используются блокировка flock, резервная копия, nginx -t и восстановление предыдущего файла при ошибке проверки или reload. Регистрационный токен в репозиторий не добавляла.

## 3. Workflow и первое развёртывание

Создала nginx/taskboard.conf, .github/workflows/deploy.yml и README.md. Workflow запускается при push в main с изменением конфигурации или самого workflow; также предусмотрен workflow_dispatch. runs-on содержит self-hosted, linux и taskboard-nginx. У задания timeout 10 минут, права contents: read и concurrency без отмены текущего развёртывания.

| Шаг | Что выполняет |
| --- | --- |
| Checkout repository | Получает содержимое репозитория через actions/checkout@v4. |
| Stage configuration | Копирует nginx/taskboard.conf в staging-каталог. |
| Deploy configuration | Через sudo запускает только deploy-taskboard-nginx. |
| Verify Nginx | Проверяет /nginx-status через curl --fail. |

При первом запуске обнаружились Windows-переносы строк в серверном shell-скрипте. Исправила их на LF и добавила .gitattributes для Linux-файлов. После повторного запуска все четыре шага прошли успешно. Предыдущая попытка до установки runner была отменена после ожидания в очереди; это видно в истории запусков.

```text
$ Фрагмент успешного deployment
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
Deployment successful
Nginx configuration deployed successfully
```

![Успешные шаги Checkout, Stage, Deploy и Verify](screenshots/first-deploy.png)

GitHub показывает предупреждение о Node.js 20 в actions/checkout@v4 из задания. Runner выполняет этот action на Node.js 24; предупреждение не мешает успешному выполнению.

## 4. Ошибочная конфигурация и откат

Удалила точку с запятой после listen 80, сделала commit и push. Workflow завершился с Failed в шаге Deploy configuration. nginx -t обнаружил ошибку, а deployment-скрипт вывел сообщение о восстановлении предыдущего файла. Reload с ошибочной конфигурацией не выполнялся.

```text
$ Ошибка в журнале GitHub Actions
2026/12/08 08:54:49 [emerg] 4121#4121: invalid parameter "server_name" in /etc/nginx/sites-enabled/taskboard.conf:3
nginx: configuration file /etc/nginx/nginx.conf test failed
Invalid configuration: restored previous file
##[error]Process completed with exit code 1.
```

![Ожидаемый Failed и сообщение о восстановлении конфигурации](screenshots/invalid-config.png)

После ошибки /nginx-status по-прежнему возвращал нужный текст, главная страница TaskBoard — 200. Проверка nginx -t восстановленного файла прошла. SHA256 файла до и после ошибочного развёртывания совпал:

```text
$ sha256sum /etc/nginx/sites-available/taskboard.conf
b05036cccec058bd01be2fecd95073b7cae56204d18a09c9ee052f3795c5e8ff
```

![TaskBoard продолжает открываться после отката](screenshots/taskboard-after-rollback.png)

Вернула точку с запятой и отправила исправление отдельным коммитом. Следующий workflow завершился успешно.

## 5. Самостоятельная работа: /version

Добавила точный маршрут /version, сделала commit и push в main. Для применения не подключалась к серверу и не копировала файл вручную. Дождалась Success в GitHub и проверила ответы с Windows по HTTP.

```text
$ nginx/taskboard.conf — новый маршрут
location = /version {
    default_type text/plain;
    return 200 "TaskBoard Nginx Config v2\n";
}
```

![Маршрут /version применён успешным workflow по push](screenshots/version-deploy.png)

```text
$ Итоговые HTTP-проверки
$ curl -i http://localhost:8084/version
HTTP/1.1 200 OK
X-Deployment: GitHub-Actions
TaskBoard Nginx Config v2
$ curl -i http://localhost:8084/nginx-status
HTTP/1.1 200 OK
X-Deployment: GitHub-Actions
Nginx configuration deployed successfully
$ curl -i http://localhost:8084/api/health
HTTP/1.1 200 OK
X-Deployment: GitHub-Actions
{"status":"ok","service":"TaskBoard"}
$ curl TaskBoard (status)
200
```

Проверки /version, /nginx-status, /api/health и главной страницы TaskBoard завершились с кодом 200. Заголовок X-Deployment содержит GitHub-Actions. После этого сверила файл на сервере с nginx/taskboard.conf в репозитории и проверила, что сервис runner включён в автозагрузку.

## 6. Результаты запусков

| Изменение | Коммит | Результат |
| --- | --- | --- |
| configured automated nginx deployment | 5c1dfe9 | success |
| tested invalid nginx configuration | 7c42e21 | failure |
| restored valid nginx configuration | f41fa72 | success |
| added nginx config version endpoint | 95925f7 | success |

[Первое успешное развёртывание](https://github.com/Gulzhan000/actions/actions/runs/47694457369)

[Проверка ошибочной конфигурации](https://github.com/Gulzhan000/actions/actions/runs/48024075299)

[Исправление конфигурации](https://github.com/Gulzhan000/actions/actions/runs/48024302552)

[Добавление /version](https://github.com/Gulzhan000/actions/actions/runs/48024459887)

Итог: конфигурация обновляется автоматически, ошибочный файл не нарушает работу сайта, предыдущая версия восстанавливается. TaskBoard, Nginx и runner оставлены запущенными. Полные результаты команд и журналы GitHub Actions сохранены в evidence/, реальные снимки экранов — в screenshots/.

## 7. Ответы на вопросы

**1. Чем self-hosted runner отличается от GitHub-hosted runner?**

Self-hosted runner работает на своём сервере: его окружение и обслуживание настраиваются самостоятельно. GitHub-hosted runner запускается на инфраструктуре GitHub. В этой работе runner установлен на Ubuntu вместе с Nginx и имеет доступ к локальному staging-каталогу.

**2. Почему workflow не подключается к серверу по SSH?**

Задание уже выполняется на нужном сервере через self-hosted runner. Поэтому копирование файла, nginx -t и reload выполняются локально. SSH использовался для первоначальной настройки Ubuntu с Windows, но в workflow его нет.

**3. Что произойдёт, если runner выключен во время push?**

Задание останется в очереди и будет ждать подходящий runner с указанными метками. Если runner вернётся до истечения времени ожидания, он сможет взять задание. Время ожидания не бесконечно, поэтому выключенный сервер не позволит выполнить развёртывание сразу.

**4. Для чего нужна проверка nginx -t?**

Она проверяет синтаксис конфигурации и возможность открыть указанные в ней файлы. Проверка выполняется до reload, чтобы ошибочная конфигурация не заменила работающую. Успех nginx -t не заменяет проверку HTTP-ответов приложения.

**5. Чем reload отличается от restart?**

reload перечитывает конфигурацию и плавно заменяет worker-процессы, позволяя старым закончить текущие запросы. restart останавливает и запускает сервис заново; в этот момент обслуживание может прерываться.

**6. Почему runner не должен работать от имени root?**

Workflow выполняет команды из репозитория. Если runner запущен от root, эти команды сразу получают полный доступ к серверу. Поэтому используется отдельный пользователь github-runner, а sudo разрешён только для конкретного deployment-скрипта, которым владеет root.

**7. Что происходит при ошибке в конфигурации?**

Deployment-скрипт сначала сохраняет предыдущий файл. Если nginx -t возвращает ошибку, скрипт восстанавливает этот файл и завершается с ненулевым кодом. Workflow получает Failed, а nginx продолжает использовать ранее загруженную конфигурацию. При ошибке reload также предусмотрено восстановление.

**8. Как GitHub Actions определяет, когда запускать workflow?**

В deploy.yml указаны события push и workflow_dispatch. Для push дополнительно заданы ветка main и пути nginx/taskboard.conf и .github/workflows/deploy.yml. Изменение только отчёта не запускает этот workflow.

**9. Зачем хранить конфигурацию Nginx в Git?**

Так видно, кто и что изменил, можно сравнить версии, проверить изменения перед применением и вернуть рабочую конфигурацию. Та же версия файла используется для автоматического развёртывания.

**10. Как вернуть предыдущую версию конфигурации через Git?**

Можно выполнить git revert для коммита с нежелательным изменением и отправить новый коммит в main. Если меняется nginx/taskboard.conf, workflow применит возвращённую конфигурацию. Это сохраняет понятную историю изменений.

[GitHub: добавление self-hosted runner](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/add-runners)
