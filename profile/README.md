<p align="center">
  <img src="https://raw.githubusercontent.com/SMART-DATING/.github/main/profile/assets/nexus-hero.svg" alt="Nexus — знакомства на одной волне" width="100%">
</p>

<p align="center">
  <strong>Люди, с которыми есть о чём поговорить.</strong><br>
  Знакомства через общие интересы, короткие тесты и взаимную симпатию.
</p>

<p align="center">
  <a href="https://github.com/SMART-DATING/nexus-docs">Документация</a> ·
  <a href="https://github.com/SMART-DATING/nexus-docs/blob/main/RUNBOOK.md">Запуск</a> ·
  <a href="https://github.com/SMART-DATING/nexus-docs/blob/main/diagrams/README.md">Архитектура и схемы</a>
</p>

## От интереса к разговору

Как провести свободный вечер, с чего начать разговор, спланировать поездку или решить всё на месте? Некс предлагает три коротких теста по десять вопросов. Любой из них можно отложить.

| Анкета | Рекомендации | Чат |
| --- | --- | --- |
| Добавь фото и выбери, что показать. Модератор проверит анкету | Сначала увидишь людей из своего города. Если вы ответили на общие вопросы, узнаешь, сколько вариантов совпало | Вырази симпатию. Если она взаимна, можно начать разговор |

**8 одинаковых ответов из 10 дают 80%.** Без общих ответов анкета показывается без процента. Другие участники видят только итог сравнения. [Как устроен подбор](https://github.com/SMART-DATING/nexus-docs/blob/main/architecture/MODEL.md)

## Устройство проекта

| Репозиторий | Что внутри | Начать |
| --- | --- | --- |
| [nexus-frontend](https://github.com/SMART-DATING/nexus-frontend) | React / TypeScript, интерфейс знакомства, тесты, фотографии, модерация и чаты | [README](https://github.com/SMART-DATING/nexus-frontend#readme) |
| [nexus-backend](https://github.com/SMART-DATING/nexus-backend) | Java / Spring Boot, REST API, PostgreSQL / H2, подбор и проверка анкет | [README](https://github.com/SMART-DATING/nexus-backend#readme) |
| [nexus-docs](https://github.com/SMART-DATING/nexus-docs) | Цели продукта, требования, сценарии, архитектура, API и инструкции | [Навигация](https://github.com/SMART-DATING/nexus-docs#readme) |

## Посмотреть приложение

Самый короткий путь из исходников — расположить три репозитория рядом и запустить общий Docker Compose из nexus-docs. Сайт откроется на `http://127.0.0.1:8088/`. Также доступны раздельная разработка и единый JAR. [Пошаговый запуск](https://github.com/SMART-DATING/nexus-docs/blob/main/RUNBOOK.md).

Nexus — работающий веб-прототип для совершеннолетних участников. После запуска из исходников назначьте отдельного модератора [по инструкции](https://github.com/SMART-DATING/nexus-docs/blob/main/RUNBOOK.md#модератор).

[Текущее состояние](https://github.com/SMART-DATING/nexus-docs/blob/main/STATUS.md) · [Бизнес-требования](https://github.com/SMART-DATING/nexus-docs/blob/main/requirements/business-requirements.md) · [Данные и приватность](https://github.com/SMART-DATING/nexus-docs/blob/main/privacy/data-handling.md) · [Команда](https://github.com/SMART-DATING/nexus-docs/blob/main/team/roles.md)
