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
```

## Шаг 3: Запуск приложения
```bash
# Клонирование репозитория
git clone https://github.com/your-username/telegram-bot.git
cd telegram-bot

# Настройка конфигурации
# Отредактируйте application.properties с вашими данными

# Запуск приложения
mvn spring-boot:run

## Шаг 4: Проверка работы

    Найдите вашего бота в Telegram

    Отправьте команду /start

    Создайте напоминание: 01.01.2025 20:00 Тестовое напоминание

✅ Бот готов к работе!

[⬅️ Назад к главной](https://home/) | [Далее ⚙️](https://configuration/)