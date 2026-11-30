# Архітектура системи (IoT Serverless Pipeline)

## Загальна схема конвеєра
```mermaid
flowchart LR
    Em[IoT Emulator<br/>4 sensors] -->|HTTP POST / JSON| APIGW[AWS API Gateway]
    Cam[Camera Sensor] -->|1. Request URL| APIGW
    APIGW --> UpURL[UploadURL Lambda]
    UpURL -->|Presigned PUT URL| Cam
    Cam -->|2. Direct Upload <= 1MB| S3[(AWS S3 Bucket)]
    
    APIGW --> Ingest[Ingest Lambda<br/>Auth + Validation]
    Ingest -->|202 Accepted| SQS[[AWS SQS Main Queue]]
    SQS -->|Batch up to 10| Proc[Processor Lambda<br/>VPC]
    SQS -.->|After 3 failures| DLQ[[AWS SQS DLQ]]
    
    Proc -->|TransactWriteItems| DDB[(AWS DynamoDB<br/>Raw Data)]
    Proc -->|INSERT ON CONFLICT| RDS[(RDS PostgreSQL<br/>Private VPC)]
    
    Client[Client / curl] -->|GET /history| APIGW
    APIGW --> Hist[History Lambda<br/>VPC]
    Hist -->|Query SQL| RDS
    Hist -->|Query NoSQL| DDB
    Hist -.->|Presigned GET URL| S3
```

## Призначення компонентів
* **IoT Emulator:** багатопотоковий генератор телеметрії (температура, вологість, освітленість із періодом 20–100 мс та камера з періодом 10–30 с).
* **API Gateway (HTTP API):** єдина публічна точка входу для прийому вимірювань, видачі URL для завантаження фото та читання історії.
* **Ingest Lambda:** перевіряє заголовок `x-api-key`, валідує JSON та ставить повідомлення в чергу без важкої обробки.
* **AWS SQS + DLQ:** буферизує потік подій, згладжує пікові навантаження та ізолює збійні повідомлення після 3 невдалих спроб.
* **Processor Lambda:** виконує бізнес-логіку обробки (перерахунок одиниць, пошук аномалій) та атомарно записує дані в DynamoDB і приватну PostgreSQL.
* **Amazon DynamoDB:** зберігає первинні сирі вимірювання (`PK: sensor_id`, `SK: measured_at`) із глобальною дедуплікацією за `event_id`.
* **Amazon RDS (PostgreSQL):** зберігає структуровані та оброблені дані у приватній підмережі VPC.
* **Amazon S3:** приватне сховище для JPEG-знімків камери (доступ лише через тимчасові Presigned URLs).
* **History Lambda:** повертає історію за `sensor_id` та часовим діапазоном із PostgreSQL або DynamoDB (`?source=nosql`).
