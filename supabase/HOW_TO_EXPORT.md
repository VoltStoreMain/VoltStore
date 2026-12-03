# Как выгрузить схему и каталог из Supabase

В репозитории нет `schema.sql` и `seed_products.sql`: схема создавалась в Supabase вручную. Выгрузи её одним из способов.

Нужно заранее: Project ref (кусок адреса `https://<ref>.supabase.co` в config.js) и пароль базы (Project Settings → Database; если забыт, там же его можно сбросить).

## Способ A. Supabase CLI (нужен Docker Desktop, запущенный)
```
npx supabase@latest login
npx supabase@latest link --project-ref <ref>
npx supabase@latest db dump --schema public -f supabase/schema.sql
```
Команда `db dump` не умеет выгружать одну таблицу, поэтому товары берём способом B или C.

## Способ B. pg_dump (Docker не нужен, нужен PostgreSQL client)
Dashboard → Connect → строка подключения «Session pooler». Подставь пароль.
```
pg_dump "<строка>" --schema-only --schema=public --no-owner --no-privileges -f supabase/schema.sql
pg_dump "<строка>" --data-only --table=public.products --column-inserts --no-owner -f supabase/seed_products.sql
```

## Способ C. Только браузер
- Товары: Table Editor → products → Export → CSV, сохрани как `supabase/seed_products.csv`.
- Политики: SQL Editor → `select * from pg_policies where schemaname = 'public';`
- Функции: SQL Editor →
  `select pg_get_functiondef(p.oid) from pg_proc p join pg_namespace n on n.oid = p.pronamespace where n.nspname = 'public';`
- Структуру таблиц этим способом полностью не получить, для неё нужен A или B.

## Важно
- Не выгружай данные других таблиц (users, orders, сообщения): там личные данные.
- Пароль базы и строку подключения не коммить в репозиторий.
- `security_patches.sql` применяется после `schema.sql`.
