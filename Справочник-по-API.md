# Справочник по API

Библиотека `gigachat-go` предоставляет набор методов для взаимодействия с GigaChat API.

## Методы клиента

*   `Models() (*ModelsResponse, error)`: Получает список доступных моделей.
*   `Chat(messages []Message, options ...ChatOption) (*ChatResponse, error)`: Отправляет запрос к эндпоинту завершения чата.
*   `ChatStream(messages []Message, callback StreamCallback, options ...ChatOption) error`: Отправляет запрос к эндпоинту завершения чата с потоковой передачей.
*   `GenerateImage(prompt string, options ...ImageOption) (*ChatResponse, error)`: Генерирует изображение и возвращает ответ API.
*   `DownloadImage(fileID string) (string, error)`: Загружает изображение по его ID.
*   `CreateImage(prompt string, options ...ImageOption) (*ImageResult, error)`: Генерирует и загружает изображение за один вызов.

## Опции чата

*   `WithModel(model string)`: Указывает модель для использования в запросе.
*   `WithTemperature(temp float32)`: Устанавливает креативность ответа.
*   `WithTopP(topP float32)`: Устанавливает nucleus sampling.
*   `WithMaxTokens(maxTokens int)`: Устанавливает максимальное количество токенов в ответе.
*   `WithRepetitionPenalty(penalty float32)`: Устанавливает штраф за повторения.

## Опции изображения

*   `WithSystemMessage(message string)`: Устанавливает системное сообщение для генерации изображения.
*   `WithImageModel(model string)`: Указывает модель для использования при генерации изображения.
*   `WithImageTemperature(temp float32)`: Устанавливает креативность генерации изображения.
