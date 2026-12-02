# Как выгрузить схему базы в репозиторий

В архиве нет `schema.sql` и `seed_products.sql`: схема создавалась прямо в Supabase. Чтобы проект можно было развернуть с нуля, выгрузи её:

1. Установи Supabase CLI и выполни вход: `supabase login`.
2. В папке проекта: `supabase link --project-ref vskyztgmdrfueleyfhfj`.
3. Схема, политики RLS и функции: `supabase db dump -f supabase/schema.sql`.
4. Каталог товаров: `supabase db dump --data-only -t public.products -f supabase/seed_products.sql`.

Без CLI: Supabase → SQL Editor → вкладка с таблицами/политиками → «Copy as SQL», либо Database → Backups.

Файл `security_patches.sql` применять после `schema.sql`.
