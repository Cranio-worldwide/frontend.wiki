# Документация frontend части проекта

## Полезные ссылки

Дизайн-макет - https://www.figma.com/file/aBOO0PmYD1ToIFhBMLJmGs/Cranio-worldwide?node-id=0%3A1&t=f5Qj7BdEBN1kkPzE-0

Задачи в общем пространстве - https://qa.princeofprocrastination.art/projects/therapist/issues

## Ветки и коммиты

_**Пример именования веток:**_ 

feature/<здесь краткое описание содержимого> или bug/<здесь краткое описание исправления>. 

Например, feature/authorization, feature/new-design, bug/form-styles.

_**Пример именования коммитов:**_

<разновидность изменений>: <краткое описание требуемых изменений>. 

Например, 'fix: rewrite error messages', 'feat: add validation to main form'.

## Файловая структура компонента

Компонент в отдельной папке, где обязательно .tsx и .scss файлы компонента. .scss-файл модульно подключен к .tsx. Таким образом стили каждого компонента изолированы, возможно свободное именование классов.

Пример:

![Form desctop — копия (3)](https://user-images.githubusercontent.com/107041912/223191223-ed0226e1-0f7a-4d52-9ecc-5b458c73ff80.png)

Каждый .scss-файл, в котором предполагается использовать переменные, должен иметь соответствующий импорт в начале.