# 🗃️ База данных

## Структура базы данных

### Основная таблица: `notification_task`

```sql
CREATE TABLE notification_task (
    id BIGSERIAL PRIMARY KEY,
    chat_id BIGINT NOT NULL,
    message TEXT NOT NULL,
    datetime TIMESTAMP NOT NULL,
    is_sent BOOLEAN DEFAULT FALSE
);
```
## Индексы
```sql
CREATE INDEX idx_notification_datetime ON notification_task(datetime);
CREATE INDEX idx_notification_sent ON notification_task(is_sent);
CREATE INDEX idx_notification_chat ON notification_task(chat_id);
```

## Миграции с Liquibase

Файл: src/main/resources/liquibase/changelog.yml
```yaml
databaseChangeLog:
  - changeSet:
      id: 1
      author: galina
      changes:
        - createTable:
            tableName: notification_task
            columns:
              - column: {name: id, type: BIGSERIAL, constraints: {primaryKey: true}}
              - column: {name: chat_id, type: BIGINT, constraints: {nullable: false}}
              - column: {name: message, type: TEXT, constraints: {nullable: false}}
              - column: {name: datetime, type: TIMESTAMP, constraints: {nullable: false}}
              - column: {name: is_sent, type: BOOLEAN, defaultValue: false}
```

## Модель данных в Java
```java
@Entity
@Table(name = "notification_task")
public class Notifications {
    private Long id;
    private long chatId;
    private String message;
    private LocalDateTime datetime;
    private boolean isSent = false;
    // getters и setters
}
```
[⬅️ Назад](https://api-reference/) | [Далее 🐳](https://deployment/)
