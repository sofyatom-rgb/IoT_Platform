# IoT Platform

Учебный backend для регистрации пользователей и устройств, приёма температуры,
хранения истории и уведомлений при выходе за порог.

## Как всё работает

| Сервис | Порт | Назначение |
|---|---|---|
| IoT Core | `8080` | Основной REST API: пользователи, устройства, телеметрия, JWT-авторизация |
| HTTP Adapter | `8081` | Приём телеметрии от устройств, проксирование в Core |
| Notification Service | `8082` | Отправка уведомлений в Telegram и на email |
| Rule Engine | `8083` | Проверка правил и порогов температуры |
| PostgreSQL | `5433` | Общая база данных |
| Frontend | `5173` | Веб-интерфейс (Vite) |

Поток данных: устройство отправляет температуру в Adapter → Adapter передаёт
показание в Core → Core сохраняет его в PostgreSQL → Rule Engine проверяет
правило → Notification Service отправляет уведомление, если порог превышен.

Core закрыт JWT: сначала регистрация или `POST /auth/login`, затем запросы с
заголовком `Authorization: Bearer <token>`. Adapter авторизации не требует.

## Требования

- Linux, CMake и компилятор с C++26;
- Drogon и его зависимости;
- Docker с Compose;
- Node.js 22+ и pnpm для фронтенда;
- PlatformIO — только для прошивки ESP32.

## Быстрый запуск

Из корня проекта:

```sh
./scripts/start-local.sh
```

Скрипт создаст `.env`, соберёт проект, поднимет PostgreSQL, применит
`database/init.sql`, запустит все четыре сервиса и освободит порты `8080–8083`
от прошлых запусков. `Ctrl+C` останавливает сервисы и контейнеры.

Фронтенд запускается отдельно:

```sh
cd frontend
npm install -g pnpm
pnpm install
pnpm dev
```

Откройте `http://localhost:5173`.

## Ручной запуск

`.env` нужен только Core: без `JWT_SECRET` и `PASSWORD_PEPPER` он не стартует.
Создайте его один раз и замените плейсхолдеры:

```sh
cp .env.example .env
sed -i "s|replace-with-random-hex-at-least-32-characters|$(openssl rand -hex 32)|; s|replace-with-random-hex|$(openssl rand -hex 32)|" .env
```

`iot_core` сам читает `.env` из текущей папки или из корня проекта. Дальше:

```sh
docker compose -f database/docker-compose.yml --env-file .env up -d
cmake -S . -B build
cmake --build build --parallel
```

Затем в отдельных терминалах из корня проекта:

```sh
./build/bin/iot_core
./build/bin/http_adapter
./build/bin/rule_engine
./build/bin/notification_service
```

Email и Telegram настраиваются переменными окружения; при ручном запуске
экспортируйте их в терминале или используйте `./scripts/start-local.sh`.
Конфиги лежат рядом с бинарниками в `build/config/`. Для фронтенда:

```sh
cd frontend
cp .env.example .env
pnpm install
pnpm dev
```

## Проверка

```sh
curl http://localhost:8080/health
curl http://localhost:8081/health
ctest --test-dir build --output-on-failure
```

## API кратко

Core:

- `POST /users`, `GET/PUT/DELETE /users/{id}`;
- `POST /auth/login`;
- `POST /devices`, `GET/PUT/DELETE /devices/{id}`;
- `GET/POST/DELETE /devices/{id}/telemetry`.

Adapter:

- `POST /devices/{id}/telemetry` — принимает зашифрованный конверт
  `{"checksum":"...","ciphertext":"..."}`, внутри `{"temperature":23.5}`;
- `GET /devices/{id}/telemetry`.

Собрать конверт для Adapter:

```sh
./build/bin/codec_cli encode <codec_key> '{"temperature":23.5}'
```

`codec_key` находится в `build/config/AdapterConfig.json` в поле `codec_key`.

## Структура

```text
iot_core/            основной API
http_adapter/        приём телеметрии от устройств
rule_engine/         правила и пороги
notification_service/ Telegram и email
frontend/            React + TypeScript + Vite
firmware/esp32/      прошивка ESP32 + DS18B20
database/            docker-compose.yml и init.sql
scripts/             запуск и вспомогательные скрипты
docs/                Postman, тестирование, диаграммы
```

## Ограничения

- Adapter принимает HTTP без TLS; шифруется только тело запроса кодеком.
- Аутентификации устройств нет.
- Повторная отправка телеметрии создаёт новую запись.
- Сброс базы: `docker compose -f database/docker-compose.yml down -v` (удаляет все данные).
