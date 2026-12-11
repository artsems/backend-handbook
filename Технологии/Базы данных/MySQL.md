# MySQL и движки хранения

[К оглавлению](../../README.md)

**По теме** · [Общие темы эксплуатации БД](../../Основы/Базы%20данных/Эксплуатация.md) · [PostgreSQL](PostgreSQL.md)

<a name="q-5-22"></a>

## Чем отличаются InnoDB и MyISAM

**Ответ.** InnoDB — основной транзакционный engine MySQL: MVCC, row-level locking в рамках index records и механизмов диапазонных блокировок, foreign keys, crash recovery. MyISAM — исторический engine без аналогичных транзакционных гарантий и с table-level locking.

InnoDB поддерживает полнотекстовые индексы `FULLTEXT`. Производительность движков сравнивают на фактической нагрузке. [MySQL InnoDB Full-Text Indexes](https://dev.mysql.com/doc/refman/8.4/en/innodb-fulltext-index.html).
