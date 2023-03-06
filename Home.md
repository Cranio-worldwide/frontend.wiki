# Документация frontend части проекта
## Полезные ссылки
Дизайн-макет - https://www.figma.com/file/aBOO0PmYD1ToIFhBMLJmGs/Cranio-worldwide?node-id=0%3A1&t=f5Qj7BdEBN1kkPzE-0

Фичлист - https://docs.google.com/spreadsheets/d/1L_iIM6PrV0u3Vv1KuId1N_Lskh6gUvCzr8PW-Ok8USI/edit#gid=0

Задачи в общем пространстве - https://qa.princeofprocrastination.art/projects/therapist/issues

Документация Next.js - https://nextjs.org/docs/getting-started
***
## Ветки и коммиты
_**Пример именования веток:**_

> feature/<здесь краткое описание содержимого>, refractor/<здесь краткое описание рефракторинга> или bug/<здесь краткое описание исправления>.

Например, feature/authorization, feature/new-design, bug/form-styles.

_**Пример именования коммитов:**_

> <разновидность изменений>: <краткое описание требуемых изменений>.

Например, 'fix: rewrite error messages', 'feat: add validation to main form'.

## Файловая структура компонента
Компонент в отдельной папке, где обязательно .tsx и .scss файлы компонента. .scss-файл модульно подключен к .tsx. Таким образом стили каждого компонента изолированы, возможно свободное именование классов.

Пример:

![example](https://user-images.githubusercontent.com/107041912/223193325-10f5c1ce-e1b5-46b3-a92c-e0ca77a0edfe.png)

Каждый .scss-файл, в котором предполагается использовать переменные, должен иметь соответствующий импорт в начале.