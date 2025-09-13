# ❓ Частые вопросы

## ❓ Бот не отвечает на сообщения
**✅ Решение:**
- Проверьте токен бота в настройках
- Убедитесь, что бот не заблокирован
- Проверьте логи приложения

## ❓ Напоминания не отправляются
**✅ Решение:**
- Проверьте подключение к базе данных
- Убедитесь, что планировщик включен (`scheduler.enabled=true`)
- Проверьте cron-выражение в настройках

## ❓ Ошибка подключения к PostgreSQL
**✅ Решение:**
```bash
# Проверьте, что PostgreSQL запущен
sudo service postgresql status

# Проверьте доступ к базе
psql -h localhost -U postgres -d telegram
```

## ❓ Как изменить частоту проверки напоминаний?
**✅ Решение:** Измените cron.interval.notification.task в application.properties

## ❓ Бот дублирует сообщения
**✅ Решение:** Проверьте настройки Webhook и убедитесь, что бот запущен в одном экземпляре

## ❓ Как добавить новую команду?
1. Добавьте обработчик в TelegramBotUpdatesListener
2. Создайте сервис в пакете service
3. Добавьте логику обработки команды

## 📝 Полезные команды
```bash
# Просмотр логов
tail -f bot.log

# Проверка состояния базы
SELECT COUNT(*) FROM notification_task WHERE is_sent = false;

# Очистка старых напоминаний
DELETE FROM notification_task WHERE datetime < NOW() - INTERVAL '30 days';
```
[⬅️ Назад к главной](Getting-Started)