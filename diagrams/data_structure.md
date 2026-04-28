# Диаграмма структуры данных

[Вернуться к мастер-документу](../README.md)

![Структура данных](assets/data_structure.png)

## Mermaid-исходник

```mermaid
erDiagram
    USER ||--o{ COMMENT : writes
    CONTENT ||--o{ COMMENT : receives
    COMMENT ||--o{ ML_PREDICTION : scored_by
    COMMENT ||--o| MODERATION_TASK : creates
    MODERATOR ||--o{ MODERATION_DECISION : makes
    MODERATION_TASK ||--o| MODERATION_DECISION : closed_by
    MODEL_VERSION ||--o{ ML_PREDICTION : produces
    COMMENT ||--o{ USER_COMPLAINT : receives
    REPORT ||--o{ ML_PREDICTION : aggregates

    USER {
        uuid user_id PK
        string external_user_id
        string status
        int violation_count
        datetime created_at
    }
    CONTENT {
        uuid content_id PK
        string content_type
        string topic
        datetime published_at
    }
    COMMENT {
        uuid comment_id PK
        uuid user_id FK
        uuid content_id FK
        text text
        string language
        datetime created_at
    }
    ML_PREDICTION {
        uuid prediction_id PK
        uuid comment_id FK
        uuid model_version_id FK
        string predicted_class
        float risk_score
        json probabilities
        datetime predicted_at
    }
    MODERATION_TASK {
        uuid task_id PK
        uuid comment_id FK
        string priority
        string status
        datetime created_at
    }
    MODERATION_DECISION {
        uuid decision_id PK
        uuid task_id FK
        uuid moderator_id FK
        string final_class
        string action
        datetime decided_at
    }
    MODEL_VERSION {
        uuid model_version_id PK
        string name
        string artifact_uri
        json metrics
        datetime trained_at
    }
    USER_COMPLAINT {
        uuid complaint_id PK
        uuid comment_id FK
        string reason
        datetime created_at
    }
    REPORT {
        uuid report_id PK
        date period_start
        date period_end
        string report_type
    }
```

## Выбранный вид хранения данных

Для системы предлагается гибридная модель хранения:

| Хранилище | Что хранится | Почему |
|---|---|---|
| PostgreSQL | пользователи, комментарии, задачи модерации, решения, версии моделей | Нужны связи, транзакции и целостность данных |
| ClickHouse | события, прогнозы, агрегаты, отчеты | Нужны быстрые аналитические запросы по большому объему событий |
| S3/MinIO | сырые логи, датасеты, артефакты моделей | Нужны дешевые большие хранилища и версионирование |
| Kafka | поток новых комментариев и результатов ML | Нужна асинхронная обработка и устойчивость к пикам нагрузки |

## Основные сущности

| Сущность | Назначение |
|---|---|
| `USER` | Автор комментария. В ML используется ограниченно, чтобы не нарушать приватность |
| `CONTENT` | Пост, реклама или новость, к которой оставлен комментарий |
| `COMMENT` | Текстовая реакция пользователя, основной объект анализа |
| `ML_PREDICTION` | Результат работы модели: класс, risk_score, вероятности |
| `MODERATION_TASK` | Задача ручной проверки, создается для спорных и рискованных комментариев |
| `MODERATION_DECISION` | Финальное решение модератора |
| `MODEL_VERSION` | Версия модели, которая сделала прогноз |
| `USER_COMPLAINT` | Жалоба пользователя на комментарий |
| `REPORT` | Агрегированный отчет для руководителя модерации |

## Почему модель данных связана с ML-системой

Для последующего улучшения качества важно хранить не только финальное решение, но и версию модели, вероятности классов, risk_score и решение модератора. Это позволяет построить цикл обратной связи: сравнить прогноз с реальным решением, найти ошибки модели и использовать исправленные примеры для дообучения.
