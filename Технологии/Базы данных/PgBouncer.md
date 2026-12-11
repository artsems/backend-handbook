# PgBouncer и пул соединений

[К оглавлению](../../README.md)

**По теме** · [Общие темы эксплуатации БД](../../Основы/Базы%20данных/Эксплуатация.md) · [PostgreSQL](PostgreSQL.md)

## Вопросы

- [PgBouncer: Session и Transaction pooling](#pgbouncer)

<a name="pgbouncer"></a>

## PgBouncer: Session и Transaction pooling

**Вопрос.** Зачем ставить PgBouncer перед PostgreSQL и что может сломаться после переключения режима?

**Ответ.** «Пул позволяет большему числу клиентов делить ограниченное число серверных соединений. В Session pooling backend закреплён за клиентом на всю сессию; в Transaction pooling — только на транзакцию. Поэтому приложение должно явно обозначать границы транзакции и не полагаться на произвольное состояние соединения между ними».

| Режим | Когда освобождается серверное соединение | Практический эффект |
|---|---|---|
| Session | При отключении клиента | Привычная семантика сессии; долгоживущие idle-клиенты могут удерживать backend |
| Transaction | После commit/rollback | Эффективно для множества коротких транзакций; следующий запрос может попасть на другой backend |
| Statement | После statement; многооператорные транзакции запрещены | Специальный режим, который нельзя путать с Transaction pooling |

**Что связано с сессией.** Произвольный SET с ожиданием сохранения значения, LISTEN, session-level advisory locks, курсоры WITH HOLD и временные таблицы между транзакциями несовместимы с обычными ожиданиями клиента в transaction mode. Временная таблица с ON COMMIT DROP, созданная и использованная в одной транзакции, поддерживается. Для session-dependent работы можно выделить session pool/прямое подключение. [PgBouncer: карта совместимости](https://www.pgbouncer.org/features.html).

### Prepared statements: современная оговорка

**Ответ.** Неверно говорить, что «любые prepared statements обязательно ломаются». PgBouncer умеет отслеживать **именованные protocol-level prepared statements** в transaction mode при поддерживающей версии и ненулевом `max_prepared_statements`. Он подготавливает запрос на фактически выбранном backend.

SQL-команды `PREPARE name AS …` и `EXECUTE name` не получают той же прозрачной поддержки. Нужно проверить конкретные PHP/PDO/Doctrine-драйверы, способ подготовки и закрытия statement, версию PgBouncer и его настройки. Параметризация значений обязательна независимо от способа подготовки; замена её конкатенацией SQL недопустима. [PgBouncer max_prepared_statements](https://www.pgbouncer.org/config.html#max_prepared_statements).

### Почему SET LOCAL — правильный инструмент внутри транзакции

**Ответ.** SET LOCAL действует до конца текущей транзакции, после commit/rollback настройка отменяется. **Вне transaction block он выдаёт warning и не действует даже при прямом подключении к PostgreSQL** — это не отдельная поломка PgBouncer. Если сделать SET LOCAL отдельным autocommit-запросом, следующий SELECT не получит нужную настройку. [PostgreSQL SET](https://www.postgresql.org/docs/current/sql-set.html).

**Пример одной транзакции.**

```sql
BEGIN;
SET LOCAL statement_timeout = '500ms';

CREATE TEMP TABLE request_ids (id bigint) ON COMMIT DROP;
INSERT INTO request_ids VALUES (1), (2);
SELECT id FROM request_ids ORDER BY id;

COMMIT;
```

**Эксплуатационная ловушка.** Transaction pooling не спасёт, если обработчик открывает транзакцию и несколько секунд ждёт внешний HTTP API: backend всё это время занят. Проверяю idle in transaction, очередь ожидания пула и время транзакций. Суммирую лимиты всех пулов/instances и оставляю резерв подключения для обслуживания. Увеличить pool size без оценки CPU, I/O и блокировок БД — не универсальное лечение.

**Как тестировать миграцию.** Через настоящий PgBouncer с маленьким server pool и несколькими клиентами: повторное исполнение prepared query после возврата соединения, отсутствие утечки SET/tenant-контекста, commit/rollback, временные таблицы, reconnect. Один PHP-процесс, которому случайно всегда достаётся тот же backend, может скрыть несовместимость.
