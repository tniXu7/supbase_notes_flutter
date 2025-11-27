# Supabase Notes App (Практика №9)

Учебное Flutter‑приложение для дисциплины «Программирование корпоративных систем». Демонстрирует подключение к Supabase (Postgres + Auth + Realtime), базовый CRUD по заметкам и работу с RLS.

## 1. Подготовка Supabase
- Создайте проект на [supabase.com](https://supabase.com) → сохраните `Project URL` и публичный `anon` ключ.
- В Supabase Studio → Table Editor → таблица `notes`:
  - `id uuid` (PK, `gen_random_uuid()`)
  - `user_id uuid` (NOT NULL)
  - `title text`
  - `content text`
  - `created_at timestamptz default now()`
  - `updated_at timestamptz default now()`
- Включите RLS и создайте политики:

```
create policy "Read own notes" on public.notes
  for select to authenticated using (user_id = auth.uid());

create policy "Insert own notes" on public.notes
  for insert to authenticated with check (user_id = auth.uid());

create policy "Update own notes" on public.notes
  for update to authenticated using (user_id = auth.uid());

create policy "Delete own notes" on public.notes
  for delete to authenticated using (user_id = auth.uid());
```

## 2. Flutter проект
```
flutter create supabase_notes_app
cd supabase_notes_app
```

`pubspec.yaml`:
```yaml
dependencies:
  flutter:
    sdk: flutter
  supabase_flutter: ^2.6.0
```

`lib/main.dart`:
```dart
await Supabase.initialize(
  url: 'https://YOUR-PROJECT-REF.supabase.co',
  anonKey: 'YOUR-ANON-PUBLIC-KEY',
);
```
Значения берём в Supabase Studio → Settings → API (не публикуем приватные ключи).

## 3. Структура приложения
- `lib/auth_gate.dart` — подключение к `supabase.auth.onAuthStateChange`, форма email/password (регистрация + вход), обработка ошибок.
- `lib/notes_page.dart` — поток `supabase.from('notes').stream(primaryKey: ['id'])`, CRUD‑методы, диалоги создания/редактирования, Dismissible + кнопка удаления.
- `lib/main.dart` — инициализация Supabase, MaterialApp с `AuthGate`.
- Все операции выполняются от имени `supabase.auth.currentUser!.id`, что синхронизировано с RLS.

## 4. Контрольные точки
1. **Инициализация** — Supabase клиент создаётся до `runApp`, приложение стартует без ошибок.
2. **Аутентификация** — регистрация/вход работают, `auth.currentUser` не `null`.
3. **Create** — `_createNote` создаёт запись с корректным `user_id`.
4. **Read/Realtime** — `StreamBuilder` моментально получает вставки/обновления/удаления.
5. **Update/Delete** — диалог редактирования и свайп/кнопка удаления отражают изменения в списке.
6. **RLS** — прямые запросы к чужим заметкам отклоняются (проверяется в Supabase SQL Editor).

## 5. Скриншоты для отчёта
1. Supabase Studio → таблица `notes`, включённый RLS, список policies.
2. Экран входа (пустой список) и экран со списком заметок.
3. После добавления заметки.
4. После редактирования и после удаления.

## 6. Типовые ошибки и решения
- `Permission denied` — пользователь не авторизован или `user_id` не совпадает с `auth.uid()`.
- Realtime «молчит» — отсутствует `primaryKey` в `stream()` или нет политики `select`.
- Ошибка инициализации — `Supabase.initialize` вызван после `runApp` либо URL/ключ некорректны.
- Windows + плагины — включите *Developer Mode* (`start ms-settings:developers`), чтобы разрешить symlink’и.

## 7. Безопасность: RLS в продакшене
- Доступ только для роли `authenticated`.
- Все политики завязаны на `auth.uid()` ↔ `notes.user_id`, что гарантирует владение строкой.
- В клиенте проверяются формы, но критичные проверки (владелец, столбцы, типы) выполняет БД.
- `anon` ключ хранится в приложении, `service_role` используем только на сервере/функциях.

## 8. Дополнительно (+1 балл)
- Заменить email/password на Magic Link или OAuth из Supabase.
- Добавить индексы (`create index on notes (created_at desc)`) + пагинацию через `.range()` и поиск по заголовку через `.textSearch()` или `.ilike()`.
- Подключить Storage для изображений и реализовать SnackBar «Undo delete».

## 9. Отчёт
Подготовьте документ на 2–4 страницы:
1. Нумерованные шаги: инициализация → Auth → CRUD → Realtime → RLS.
2. Скриншоты из раздела 5.
3. Раздел «Безопасность: RLS в продакшене» (см. раздел 7).
4. Список ошибок и способов решения (раздел 6).
5. Краткие выводы о Supabase vs традиционный backend.

Проект готов к демонстрации. Перед публикацией замените плейсхолдеры Supabase на реальные значения и убедитесь, что приватные ключи отсутствуют в репозитории.

