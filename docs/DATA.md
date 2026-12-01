# Збереження та читання історії (PostgreSQL)

## Структура бази даних

Усі датчики пишуть дані в одну таблицю `measurements`:

```sql
CREATE TABLE IF NOT EXISTS measurements (
    id BIGSERIAL PRIMARY KEY,
    event_id VARCHAR(64) NOT NULL UNIQUE,
    message_id VARCHAR(64),
    sensor_id VARCHAR(64) NOT NULL,
    sensor_type VARCHAR(32) NOT NULL,
    raw_value DOUBLE PRECISION NOT NULL,
    unit VARCHAR(16) NOT NULL,
    processed_value DOUBLE PRECISION,
    is_anomaly BOOLEAN DEFAULT FALSE,
    lat DOUBLE PRECISION NOT NULL,
    lon DOUBLE PRECISION NOT NULL,
    metadata JSONB,
    measured_at TIMESTAMPTZ NOT NULL,
    processed_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_measurements_sensor_time
    ON measurements (sensor_id, measured_at DESC);
```
В мене одна таблиця бо основні поля (час, координати, ідентифікатор датчика, сире та оброблене значення, прапорець аномалії) у всіх сенсорів однакові. Специфічні речі наприклад, температура у Фаренгейтах або шлях до фото в S3 зручно класти в колонку metadata. Тому якщо завтра треба буде додати датчик тиску чи CO2, не доведеться змінювати схему бази й робити нові таблиці.

Приклад запиту історії

Отримуємо останній запис датчика температури:
```bash
curl -s -H "x-api-key: super-secret-iot-key-2026" \
  "https://abh7mxqkqc.execute-api.eu-central-1.amazonaws.com/sensors/sensor-temp-final/history?limit=1"
```

Відповідь сервера:
```json
{
  "source": "postgresql",
  "sensor_id": "sensor-temp-final",
  "count": 1,
  "items": [
    {
      "event_id": "9c6c7e43-958f-457c-89b8-8b1fddbc4e47",
      "sensor_id": "sensor-temp-final",
      "sensor_type": "temperature",
      "raw_value": 24.5,
      "unit": "C",
      "processed_value": 76.1,
      "is_anomaly": false,
      "lat": 49.84,
      "lon": 24.03,
      "metadata": {"fahrenheit": 76.1},
      "measured_at": "2026-11-25T20:25:00+00:00"
    }
  ]
}
```

Як функція підключається до бази:

База даних закрита в приватній мережі VPC без публічної IP-адреси, тому обидві функції Processor і History підключені до тієї ж VPC, а фаєрвол бази пускає трафік на порт 5432 тільки від них. Реквізити підключення передаються через змінні середовища.

Кількість одночасних з'єднань до бази є обмеженням для serverless-функцій оскільки PostgreSQL виділяє окремий системний процес і пам'ять під кожне TCP-з'єднання. На нашому інстансі 1 ГБ оперативної пам'яті і ліміт становить близько 80–100 одночасних сесій. Якщо під час сплеску трафіку AWS запустить 200 копій Lambda-функції і кожна відкриє нове з'єднання, база просто впаде з помилкою too many connections.

Щоб цього не сталося, я винесла змінну з'єднання conn за межі lambda_handler. Поки контейнер Lambda «теплий», наступні виклики перевикористовують уже відкритий сокет (попередньо перевіряючи його легким запитом `SELECT 1`) і обмежила максимальну кількість одночасних копій обробника черги до 5, тому черга ніколи не створить більше 5 паралельних підключень до бази.
