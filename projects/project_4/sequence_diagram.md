# Диаграмма последовательности — сортировка каталога Otium

Пользователь открывает список контента и выбирает тип, рейтинг и направление сортировки.

```mermaid
sequenceDiagram
    actor U as Пользователь
    participant W as Web Server API
    participant F as Films Server API
    participant S as Series Server API

    U->>W: GET /content/list?type=film&sortBy=criticsRating&direction=desc
    W->>W: Проверить параметры запроса

    alt Некорректные параметры сортировки
        W-->>U: HTTP 400 или 422
    else Корректный запрос
        W->>F: GET /films/list
        F-->>W: Массив фильмов с rating и опциональным criticsRating
        W->>S: GET /series/list
        S-->>W: Массив сериалов с rating и опциональным criticsRating
        W->>W: Объединить списки и применить фильтр type

        alt sortBy = criticsRating
            W->>W: Отделить записи без оценки кинокритиков
            W->>W: Отсортировать записи с оценкой по direction
            W->>W: Добавить записи без оценки в конец списка
        else sortBy = rating
            W->>W: Отсортировать список по рейтингу зрителей и direction
        else sortBy отсутствует
            W->>W: Сохранить прежний порядок выдачи
        end

        W-->>U: HTTP 200 и JSON-массив контента
    end
```

Если `direction` опущен, для выбранного рейтинга применяется `desc`. При сортировке по рейтингу кинокритиков отсутствие поля `criticsRating` и значение `null` означают отсутствие оценки.

Диаграмма восстановлена из [архивной версии](https://github.com/Kurganskyi/yandex_edu/blob/45afe21faa72f8183e3c07db3a9cfc8a0d0848c2/projects/project_4/sequence_diagram.md) и приведена к [постановке задачи](development_task.md) и [OpenAPI](openapi_specification.yaml).
