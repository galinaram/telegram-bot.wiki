# 🚀 Быстрый старт

Это руководство поможет вам запустить бота за 5 минут.

## Предварительные требования

- Java 11 или новее
- PostgreSQL 12+
- Maven 3.6+
- Аккаунт Telegram

## Шаг 1: Создание бота в Telegram

1. Напишите [@BotFather](https://t.me/BotFather) в Telegram
2. Выполните команду `/newbot`
3. Следуйте инструкциям и получите токен
4. Сохраните токен для следующего шага

## Шаг 2: Настройка базы данных

```sql
CREATE DATABASE telegram;
CREATE USER telegram_user WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE telegram TO telegram_user;