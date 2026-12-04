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
# заполнить LAMPAC_DOMAIN и ALLOWED_IPS
docker compose up -d
```

Проверка:

```bash
docker compose ps
docker compose logs -f lampac
curl -sI https://lamp.example.com/version
```

## Переменные

| Переменная         | По умолчанию  | Описание                                        |
|--------------------|---------------|-------------------------------------------------|
| `LAMPAC_DOMAIN`    | —             | Домен для Traefik-роутера                       |
| `ALLOWED_IPS`      | пусто         | Список IP/CIDR через запятую, пусто = доступ всем |
| `TRAEFIK_NETWORK`  | `shared-net`  | Внешняя docker-сеть, где живёт Traefik          |

## Доступ по IP

`ALLOWED_IPS` навешивается middleware `lampac-allow` на оба роутера
(HTTP и HTTPS). Значение — CIDR через запятую:

```dotenv
ALLOWED_IPS=91.235.244.0/24,193.233.176.0/20,109.248.35.0/24
```

Пустое значение превращается в `0.0.0.0/0,::/0`, то есть доступ открыт всем.

Проверка с чужого адреса:

```bash
curl -sI https://lamp.example.com/ | head -1   # HTTP/1.1 403 Forbidden
```

Если перед Traefik появится CDN или балансировщик, allowlist будет видеть их IP.
Тогда добавьте в `compose.yaml` стратегию определения клиента:

```yaml
- "traefik.http.middlewares.lampac-allow.ipallowlist.ipstrategy.depth=1"
```

## Обновление

```bash
docker compose pull
docker compose up -d
```

## Файлы

```
compose.yaml                    # сервис lampac + Traefik labels
.env.example                    # шаблон переменных
configs/lampac/lampainit.my.js  # настройки Lampa на клиенте
configs/lampac/manifest.json    # список модулей Lampac
```
