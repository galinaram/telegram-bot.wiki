# ⚙️ Настройка конфигурации

## Файл application.properties

```properties
# ===============================
# НАСТРОЙКИ БАЗЫ ДАННЫХ
# ===============================
spring.datasource.url=jdbc:postgresql://localhost:5432/telegram
spring.datasource.username=postgres
spring.datasource.password=1234
spring.datasource.driver-class-name=org.postgresql.Driver

# Настройки JPA
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect

# ===============================
# НАСТРОЙКИ TELEGRAM BOT
# ===============================
telegram.bot.name=YourBotName
telegram.bot.token=your_bot_token_here

# ===============================
# НАСТРОЙКИ ПЛАНИРОВЩИКА
# ===============================
cron.interval.notification.task=0 0/1 * * * *
scheduler.enabled=true

# ===============================
# НАСТРОЙКИ LIQUIBASE
# ===============================
spring.liquibase.change-log=classpath:liquibase/changelog.yml
spring.liquibase.enabled=true

# Переменные окружения (альтернатива)

Вы можете использовать переменные окружения:
```bash
export TELEGRAM_BOT_TOKEN="your_token"
export DATABASE_URL="jdbc:postgresql://localhost:5432/telegram"
export DATABASE_USERNAME="postgres"
export DATABASE_PASSWORD="1234"
```
# Настройка расписания

Формат cron-выражения для проверки напоминаний:

    0 0/1 * * * * - каждую минуту

    0 0/5 * * * * - каждые 5 минут

    0 0 * * * * - каждый час

[⬅️ Назад](https://getting-started/) | [Далее 🔧](https://api-reference/)