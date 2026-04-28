# 4. Проектиране на бази данни

Различните услуги могат да използват различен тип база данни според нуждите си.

## Примерно разпределение
| Услуга | База данни | Причина |
|---|---|---|
| User Service | PostgreSQL | консистентност |
| Auth Service | PostgreSQL/Redis | сесии и tokens |
| Message Service | Cassandra/ScyllaDB | голям обем съобщения |
| Voice Service | Redis | временни voice sessions |
| Notification Service | Redis + Queue | бързо обработване |
| Search Service | Elasticsearch/OpenSearch | търсене в текст |

## Репликация
За надеждност базите трябва да имат реплики. При отказ на един node системата продължава да работи чрез друг.
