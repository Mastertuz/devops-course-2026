# Мониторинг: Prometheus, Grafana, Node Exporter, cAdvisor

Стек из практики № 14 запускается на ВМ `devops-vm` через Docker Compose:
Prometheus (9090), Grafana (3000), Node Exporter (9100) и cAdvisor (18080) слушают
только `127.0.0.1` ВМ; учебный контейнер `monitoring-demo` нужен для нагрузочного
эксперимента.

## Запуск

```bash
# на управляющем узле: скопировать файлы на ВМ
scp compose.yml prometheus.yml datasources.yml devops@<IP>:monitoring/

# на ВМ, из каталога ~/monitoring
sudo docker compose config -q
sudo docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus check config /etc/prometheus/prometheus.yml
sudo docker compose up -d
sudo docker compose ps
```

Доступ с хоста - через SSH-туннель (порты в UFW не открываются):

```bash
ssh -i ~/.ssh/devops_vm -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:9090:127.0.0.1:9090 \
  -L 127.0.0.1:3000:127.0.0.1:3000 devops@<IP>
```

При первом входе в Grafana (`admin` / `admin`) обязательно задайте новый пароль.
Пароль в репозиторий не добавляется.

## Дашборд

`dashboard.json` - экспорт дашборда «DevOps VM - Димитров» (пять обязательных панелей:
VM CPU, VM RAM, Container CPU, Container RAM, Targets и факультативная панель-индикатор отказа cAdvisor
`up{job="cadvisor"} == bool 0`). Импорт: Dashboards -> New -> Import;
источник данных с `uid: prometheus-lab` создаётся файлом `datasources.yml`.

## Данные

Временные ряды Prometheus и база Grafana хранятся в именованных томах
(`prometheus-data`, `grafana-data`) и в Git не попадают. `docker compose down`
сохраняет тома, `docker compose down -v` удаляет их.
