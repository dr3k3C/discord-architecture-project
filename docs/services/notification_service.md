# Notification Service

Notification Service уведомява потребителите при важни събития.

## Отговорности
- известия за нови съобщения;
- покани за сървъри;
- mentions;
- push notifications;
- email notifications при нужда.

## Event-driven подход
Услугата не трябва постоянно да пита другите услуги за промени. Вместо това тя получава events от message broker, например `MessageCreated`, `UserMentioned` или `GuildInviteCreated`.
