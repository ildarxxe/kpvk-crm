# KPVK CRM

Система заявок Костанайского политехнического высшего колледжа. Преподаватель создаёт заявку, заместитель директора согласует её и назначает исполнителя, администратор выполняет.

Публичная страница: [crm.kpvk.edu.kz](https://crm.kpvk.edu.kz)

## Возможности

- заявки с описанием, приоритетом и вложениями до 20 МБ;
- согласование, отклонение и завершение заявок;
- доступ по ролям: преподаватель, заместитель директора, администратор;
- оценка выполненной заявки от 1 до 5 с комментарием;
- обращения в поддержку и уведомления;
- выгрузка заявок в Excel за выбранный период;
- вход через Active Directory и SSO.

## Жизненный цикл заявки

| Статус | Кто меняет | Что происходит |
|---|---|---|
| `pending` | преподаватель | заявка создана и ждёт согласования |
| `in_progress` | заместитель директора | назначены приоритет и исполнитель |
| `declined` | заместитель директора | заявка отклонена |
| `completed` | администратор | заявка выполнена, её можно оценить |

## Стек

- PHP 8.4, Laravel 12, Blade
- MySQL
- Tailwind CSS 4, Vite
- LdapRecord, Laravel Excel

## Запуск

Нужны PHP 8.4, Composer, Node.js и MySQL.

```bash
git clone https://github.com/ildarxxe/kpvk-crm.git
cd kpvk-crm
composer install
npm install
cp .env.example .env
php artisan key:generate
```

В `.env` укажите доступ к базе данных и добавьте `APP_MODE=dev`. В этом режиме вход работает без Active Directory, а сиды создают тестовых пользователей всех трёх ролей.

```bash
php artisan migrate --seed
php artisan storage:link
npm run build
php artisan serve
```

## Структура

- `app/Actions`: создание заявок и смена статусов
- `app/Services` и `app/Repositories`: бизнес-логика и работа с базой
- `app/Policies`: права на действия с заявками
- `app/Http/Middleware`: SSO, проверка профиля, журнал запросов
- `app/Exports`: выгрузка в Excel
