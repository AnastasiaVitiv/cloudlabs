# Лабораторна робота №3: Serverless-конвеєр для IoT-сенсорів

Цей проєкт збирає телеметрію з чотирьох віртуальних датчиків, обробляє її без постійно запущених серверів в AWS і віддає історію вимірювань через REST API.

Публічна адреса приймача (розгортається через Terraform): `https://abh7mxqkqc.execute-api.eu-central-1.amazonaws.com`

## Як усе влаштовано

Система складається з чотирьох частин:
1. **Емулятор (`emulator/`)** — Docker-контейнер із Python-скриптом, який імітує роботу датчиків температури, вологості, освітленості та камери.
2. **Приймач та черга (`functions/ingest/`)** — приймає HTTP-запити, перевіряє ключ доступу `x-api-key` і без затримок кладе сирі JSON-пакети в чергу SQS.
3. **Обробник (`functions/processor/`)** — вичитує повідомлення з черги пакетами по 10 штук, перераховує значення, шукає аномалії та зберігає результати одразу у дві бази: приватну PostgreSQL та DynamoDB.
4. **Читання історії та робота з фото (`functions/history/`, `functions/upload_url/`)** — віддає історію вимірювань за вказаний проміжок часу та генерує тимчасові посилання для завантаження й перегляду знімків камери в S3.

## Що де лежить

* `emulator/` — код генератора даних, `Dockerfile` та інструкція для запуску на 5 хвилин.
* `functions/` — код чотирьох Lambda-функцій (`ingest`, `processor`, `history`, `upload_url`).
* `terraform/` — опис усієї хмарної інфраструктури (мережа, бази, черги, бакет S3, ролі доступу та API Gateway).
* `docs/` — пояснення архітектурних рішень:
  * `ARCHITECTURE.md` — загальна схема конвеєра.
  * `INGEST.md` — формат вхідного JSON, приклади запитів та роль черги.
  * `PROCESSING.md` — логіка обробки, захист від дублікатів і розрахунок вартості.
  * `DATA.md` — структура таблиці в PostgreSQL та робота з підключеннями.
  * `DLQ.md` — як ми ловимо биті повідомлення і що з ними робити далі.
  * `NOSQL.md` — порівняння PostgreSQL і DynamoDB для потоку телеметрії.
  * `BLOB.md` — чому фото з камери йдуть в S3 напряму через підписані URL.

## Як швидко підняти і перевірити

1. Розгорнути інфраструктуру в AWS (регіон Франкфурт):
```bash
cd terraform
AWS_PROFILE=aws-lab-new AWS_DEFAULT_REGION=eu-central-1 \
  TF_VAR_api_key="super-secret-iot-key-2026" \
  TF_VAR_db_password="StrongPassword123!" \
  terraform apply -auto-approve
```

2. Запустити емулятор на 5 хвилин (підставивши `api_endpoint` із виводу Terraform):
```bash
cd ../emulator
docker build -t iot-emulator .
docker run --rm \
  -e API_URL="https://abh7mxqkqc.execute-api.eu-central-1.amazonaws.com" \
  -e API_KEY="super-secret-iot-key-2026" \
  -e RUN_DURATION_SEC=300 \
  iot-emulator
```
