# Поведенческая UML-диаграмма последовательности

[Вернуться к мастер-документу](../README.md)

![Поведенческая UML-диаграмма](assets/uml_behavioral.png)

## Mermaid-исходник

```mermaid
sequenceDiagram
    actor User as Пользователь
    participant SocialAPI as API соцсети
    participant KafkaIn as Kafka comments.created
    participant Pre as Preprocessing Service
    participant ML as ML Inference Service
    participant KafkaOut as Kafka comments.scored
    participant ModSvc as Moderation Service
    participant DB as PostgreSQL/ClickHouse
    actor Moderator as Модератор

    User->>SocialAPI: Публикует комментарий
    SocialAPI->>KafkaIn: Событие CommentCreated
    KafkaIn->>Pre: Получить комментарий
    Pre->>Pre: Очистка и нормализация текста
    Pre->>ML: predict(features)
    ML-->>Pre: predicted_class, risk_score
    Pre->>KafkaOut: CommentScored
    KafkaOut->>ModSvc: Получить результат ML
    ModSvc->>DB: Сохранить прогноз
    alt risk_score высокий или неуверенность модели
        ModSvc->>DB: Создать задачу модерации
        Moderator->>ModSvc: Запросить очередь
        ModSvc-->>Moderator: Комментарии по приоритету
        Moderator->>ModSvc: Принять решение
        ModSvc->>DB: Сохранить feedback
    else risk_score низкий
        ModSvc->>DB: Закрыть без ручной проверки
    end
```

## Описание сценария

Диаграмма показывает основной сценарий обработки комментария:

1. пользователь публикует комментарий;
2. API соцсети создает событие `CommentCreated`;
3. preprocessing service очищает текст;
4. ML service возвращает прогноз и risk_score;
5. moderation service сохраняет прогноз;
6. при высоком риске создается задача для модератора;
7. решение модератора сохраняется как feedback для дальнейшего обучения.

## Важная особенность поведения

Система работает асинхронно. Пользовательская публикация не должна ждать долгого ML-процесса. Очередь Kafka отделяет основной поток соцсети от ML-модерации и позволяет системе переживать пики нагрузки.
