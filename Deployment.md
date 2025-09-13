# 🐳 Развертывание

## Локальный запуск

```bash
mvn clean package
java -jar target/telegram-bot-0.0.1-SNAPSHOT.jar
```

## Docker развертывание
# dockerfile
```dockerfile
FROM openjdk:11-jre-slim
WORKDIR /app
COPY target/telegram-bot-0.0.1-SNAPSHOT.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```

# Docker Compose
```yaml
version: '3.8'
services:
  telegram-bot:
    build: .
    environment:
      - SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/telegram
      - SPRING_DATASOURCE_USERNAME=postgres
      - SPRING_DATASOURCE_PASSWORD=1234
      - TELEGRAM_BOT_TOKEN=your_token
    depends_on:
      - db

  db:
    image: postgres:13
    environment:
      - POSTGRES_DB=telegram
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=1234
    ports:
      - "5432:5432"
```

## Развертывание на Heroku
1.     Установите Heroku CLI
2. Создайте файл Procfile:
```text
web: java -jar target/telegram-bot-0.0.1-SNAPSHOT.jar
```
3. Выполните:
```bash
heroku create your-bot-name
heroku config:set TELEGRAM_BOT_TOKEN=your_token
git push heroku main
```

## Мониторинг и логи
Включите логирование в application.properties:
```properties
logging.level.pro.sky.telegrambot=DEBUG
logging.file.name=bot.log
```
[⬅️ Назад](https://database/) | [Далее ❓](https://faq/)