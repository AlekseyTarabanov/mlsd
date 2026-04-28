# Структурная UML-диаграмма

[Вернуться к мастер-документу](../README.md)

![Структурная UML-диаграмма](assets/uml_structural.png)

## Mermaid-исходник

```mermaid
classDiagram
    class CommentIngestionService {
        +receiveCommentEvent(event)
        +publishToKafka(comment)
    }
    class PreprocessingService {
        +normalize(text)
        +detectLanguage(text)
        +buildFeatures(comment)
    }
    class MLInferenceService {
        +predict(features) Prediction
        +loadModel(modelVersion)
    }
    class ModerationService {
        +createTask(prediction)
        +savePrediction(prediction)
        +setDecision(taskId, decision)
        +getQueue(priority)
    }
    class ReportingService {
        +buildDailyReport()
        +getQualityMetrics()
    }
    class ModelRegistry {
        +getCurrentModel()
        +registerModel(model, metrics)
    }
    class CommentRepository {
        +saveComment(comment)
        +findById(commentId)
    }
    class ModerationRepository {
        +saveTask(task)
        +saveDecision(decision)
        +findOpenTasks()
    }
    class Prediction {
        +commentId
        +predictedClass
        +riskScore
        +modelVersion
    }
    class ModerationTask {
        +taskId
        +commentId
        +priority
        +status
    }

    CommentIngestionService --> CommentRepository
    CommentIngestionService --> PreprocessingService
    PreprocessingService --> MLInferenceService
    MLInferenceService --> ModelRegistry
    MLInferenceService --> Prediction
    ModerationService --> Prediction
    ModerationService --> ModerationTask
    ModerationService --> ModerationRepository
    ReportingService --> ModerationRepository
```

## Описание

Диаграмма показывает основные классы и сервисы системы. Центральный поток проходит от приема события о комментарии к preprocessing, ML-инференсу и созданию задачи модерации. `ModerationService` отвечает за бизнес-логику: сохранение прогноза, создание задачи, принятие решения модератора и предоставление очереди.

## Основные зависимости

| Связка | Смысл |
|---|---|
| `CommentIngestionService → PreprocessingService` | Новый комментарий передается на нормализацию |
| `PreprocessingService → MLInferenceService` | Подготовленные признаки передаются модели |
| `MLInferenceService → ModelRegistry` | Инференс использует активную версию модели |
| `ModerationService → ModerationRepository` | Бизнес-решения сохраняются в транзакционное хранилище |
| `ReportingService → ModerationRepository` | Отчеты строятся на основе решений и задач |
