# Lampac

Отдельный стек Lampac для VPS. В compose только сервис `lampac`; публикация,
TLS и ограничение доступа по IP — через внешний Traefik.

## Требования

- Docker + Compose v2
- Traefik v3 на хосте:
  - entrypoints `web` (`:80`) и `websecure` (`:443`)
  - certresolver `letsencrypt` (HTTP-01)
  - внешняя docker-сеть `shared-net` (имя переопределяется `TRAEFIK_NETWORK`)

## Деплой

```bash
git clone https://github.com/ratnikov-d/lampac.git
cd lampac
cp .env.example .env
# заполнить LAMPAC_DOMAIN
docker compose up -d
```

Проверка:

```bash
docker compose ps
docker compose logs -f lampac
curl -sI https://lamp.example.com/version
```

## Переменные

| Переменная         | По умолчанию  | Описание                                      |
|--------------------|---------------|-----------------------------------------------|
| `LAMPAC_DOMAIN`    | —             | Домен для Traefik-роутера                     |
| `TRAEFIK_NETWORK`  | `shared-net`  | Внешняя docker-сеть, где живёт Traefik        |
| `ALLOWED_HOSTS`    | пусто         | FQDN через запятую, резолвятся контейнером    |
| `ALLOWED_IPS`      | пусто         | Статические CIDR через запятую                |
| `DYNAMIC_DIR`      | —             | Каталог dynamic-конфигов Traefik              |
| `INTERVAL`         | `60`          | Период обновления списка, секунд              |

## Доступ по IP

Оба роутера (HTTP и HTTPS) используют middleware `allowed-ip@file`. Его
создаёт контейнер `allowed-ip` в этом же стеке: он резолвит FQDN из
`ALLOWED_HOSTS` и пишет `allowed_ip.yml` в dynamic-каталог Traefik.

```dotenv
ALLOWED_HOSTS=v2.ruii.ru,home.ruii.ru
ALLOWED_IPS=91.235.244.0/24,193.233.176.0/20
```

- пусто в обоих списках → доступ закрыт;
- `ALLOWED_IPS=0.0.0.0/0` → доступ открыт всем;
- смена DNS-записи применяется автоматически в течение интервала резолвера.

Проверка с чужого адреса:

```bash
curl -sI https://lamp.example.com/ | head -1   # HTTP/1.1 403 Forbidden
```

## Обновление

```bash
docker compose pull
docker compose up -d
```

## Файлы

```
compose.yaml                      # lampac + allowed-ip + Traefik labels
.env.example                      # шаблон переменных
configs/allowed-ip/resolver.sh    # резолвер FQDN -> allowed_ip.yml
configs/lampac/lampainit.my.js    # настройки Lampa на клиенте
configs/lampac/manifest.json      # список модулей Lampac
```
