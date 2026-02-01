# Проект

Telegram-бот для получения списка участников телеграм-чата внутри самого Telegram.

## Стек

- Java 21.
- Maven.
  - TelegramBots (longpolling + client).
  - Jackson (core + datatype).
  - Apache POI (XLSX).
  - SLF4J.
  - JUnit 5.
  - Lombok.
- Docker.

## Запуск

Предварительные условия:

1. Установленные Docker и Docker Compose.
2. Java 21 или выше.
3. Maven.

Основные условия:

1. Запустить Docker.
2. Получить токен бота у `@BotFather`.
3. Добавить полученный токен в переменные окружения (`REAL_TOKEN` — токен, полученный от `@BotFather`).
4. Запустить проект командой `docker compose up --build`.