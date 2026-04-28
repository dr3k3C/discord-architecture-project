# 5. Event-driven архитектура

Event-driven архитектурата позволява услугите да комуникират чрез събития, вместо да бъдат силно зависими една от друга.

## Примерни събития
- `UserRegistered`
- `MessageCreated`
- `MessageDeleted`
- `UserJoinedVoiceChannel`
- `NotificationRequested`
- `GuildCreated`

## Message Broker
За предаване на събития може да се използва Kafka, RabbitMQ или NATS.

## Предимства
- по-слаба зависимост между услугите;
- по-лесно мащабиране;
- по-добра отказоустойчивост;
- възможност за асинхронна обработка.
