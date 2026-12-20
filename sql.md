# SQL — с нуля до уровня собеседования

[← Оглавление](README.md) · Теория БД (изоляция, индексы, блокировки) — в [databases.md](databases.md)

Как пользоваться: сначала прочитать разделы 1–6, потом решать задачи из раздела 8, **не подглядывая** в ответ (он спрятан под «Решение»). Все примеры — PostgreSQL, но 95% работает в любой СУБД.

## 0. Учебная схема

Все примеры ниже — на этих таблицах. Её стоит один раз создать у себя (`docker run -d --name pg -e POSTGRES_PASSWORD=pg -p 5433:5432 postgres`, подключение: localhost:5433, пользователь `postgres`, пароль `pg`; порт 5433 — чтобы не конфликтовать с локально установленным PostgreSQL) и прогонять запросы руками — так SQL запоминается в разы быстрее.

**Готовый скрипт с таблицами и данными:** [sql/seed.sql](sql/seed.sql) — создаёт все таблицы (включая `accounts` и `t` для задач 11 и 13) и заполняет их данными с подвохами под каждую задачу. Запуск: `docker exec -i pg psql -U postgres < sql/seed.sql` или выполнить файл в IDE. Повторный запуск пересоздаёт таблицы.

```sql
create table departments (
    id   bigint primary key,
    name text   not null
);

create table employees (
    id            bigint primary key,
    name          text    not null,
    salary        numeric(12, 2) not null,
    department_id bigint  references departments (id),   -- может быть NULL: сотрудник без отдела
    manager_id    bigint  references employees (id),     -- ссылка на начальника (self-reference)
    hired_at      date    not null
);

create table customers (
    id    bigint primary key,
    name  text not null,
    email text
);

create table orders (
    id          bigint primary key,
    customer_id bigint not null references customers (id),
    amount      numeric(12, 2) not null,
    status      text not null,          -- 'NEW', 'PAID', 'CANCELLED'
    created_at  timestamptz not null
);
```

---

## 1. Порядок выполнения запроса — главное, что нужно понять

Мы **пишем** запрос в одном порядке, а СУБД **логически выполняет** его в другом:

| Пишем | Выполняется |
|---|---|
| 1. `SELECT` | 1. `FROM` + `JOIN` — собрать строки из таблиц |
| 2. `FROM` / `JOIN` | 2. `WHERE` — отфильтровать **строки** |
| 3. `WHERE` | 3. `GROUP BY` — сгруппировать |
| 4. `GROUP BY` | 4. `HAVING` — отфильтровать **группы** |
| 5. `HAVING` | 5. `SELECT` — посчитать выражения, оконные функции |
| 6. `ORDER BY` | 6. `DISTINCT` |
| 7. `LIMIT` / `OFFSET` | 7. `ORDER BY` → 8. `LIMIT` / `OFFSET` |

Отсюда сразу следуют ответы на частые вопросы:

- **Почему в `WHERE` нельзя использовать алиас из `SELECT`?** `WHERE` выполняется раньше `SELECT`, алиаса ещё нет. А в `ORDER BY` можно — он позже.
- **Почему в `WHERE` нельзя написать `count(*) > 5`?** На этапе `WHERE` групп ещё нет. Фильтр по агрегату пишут в `HAVING`.
- **Почему в `WHERE` нельзя использовать оконную функцию?** Она считается на этапе `SELECT`. Нужно обернуть в подзапрос или CTE и фильтровать снаружи.

```sql
-- Ошибка: column "yearly" does not exist
select name, salary * 12 as yearly from employees where yearly > 1000000;

-- Правильно
select name, salary * 12 as yearly from employees where salary * 12 > 1000000;
```

---

## 2. Базовый SELECT

```sql
select name, salary
from employees
where salary between 100000 and 200000      -- включительно с обеих сторон
  and name like 'Ив%'                       -- % — любое кол-во символов, _ — ровно один
  and department_id in (1, 2, 3)
order by salary desc, name                  -- сначала по зарплате (убыв.), при равенстве — по имени
limit 10;
```

- `DISTINCT` — убрать дубликаты строк: `select distinct department_id from employees`.
- `ILIKE` (PostgreSQL) — `LIKE` без учёта регистра.
- `CASE` — условие внутри выражения:

```sql
select name,
       case
           when salary >= 300000 then 'senior'
           when salary >= 150000 then 'middle'
           else 'junior'
       end as level
from employees;
```

---

## 3. NULL — источник половины подвохов

`NULL` — это «значение неизвестно». Любое сравнение с `NULL` даёт не `true` и не `false`, а `NULL` (unknown), и `WHERE` такую строку **отбрасывает**.

| Выражение | Результат |
|---|---|
| `NULL = NULL` | `NULL` (не true!) |
| `NULL <> 5` | `NULL` |
| `NULL + 10` | `NULL` |
| `NULL IS NULL` | `true` |
| `NULL IS DISTINCT FROM 5` | `true` — сравнение «с учётом NULL» |

Правила:
- Проверять только через `IS NULL` / `IS NOT NULL`. `where manager_id = null` не вернёт **ничего**.
- `COALESCE(a, b, c)` — первое не-NULL значение: `coalesce(email, 'нет почты')`.
- Агрегаты (`SUM`, `AVG`, `MIN`, `MAX`, `COUNT(col)`) **пропускают NULL**. `AVG` считает среднее только по не-NULL.
- `COUNT(*)` считает **строки**, `COUNT(email)` — строки, где `email` не NULL, `COUNT(DISTINCT email)` — уникальные не-NULL.
- **Подвох с `NOT IN`:** если в подзапросе есть хоть один `NULL`, `NOT IN` вернёт **пустой результат**.

```sql
-- Хотим сотрудников, которые никем не руководят.
-- У директора manager_id = NULL, значит, в подзапросе будет NULL → результат ПУСТОЙ!
select * from employees
where id not in (select manager_id from employees);

-- Правильно: NOT EXISTS не боится NULL
select * from employees e
where not exists (select 1 from employees s where s.manager_id = e.id);
```

Почему так: `x NOT IN (1, 2, NULL)` = `x <> 1 AND x <> 2 AND x <> NULL` → последнее всегда `NULL`, и всё выражение не может стать `true`.

---

## 4. JOIN — соединения таблиц

Представим две таблицы как два множества строк. `JOIN` склеивает строку слева со строкой справа, если выполнено условие `ON`.

| Вид | Что вернёт |
|---|---|
| `INNER JOIN` (или просто `JOIN`) | только пары, где условие выполнено. Сотрудник без отдела **пропадёт** |
| `LEFT JOIN` | все строки слева; если пары нет — справа `NULL` |
| `RIGHT JOIN` | зеркально `LEFT` (на практике почти не пишут, переставляют таблицы) |
| `FULL JOIN` | все строки с обеих сторон, недостающее — `NULL` |
| `CROSS JOIN` | декартово произведение: каждая с каждой (N × M строк) |
| self join | таблица соединяется сама с собой (сотрудник ↔ его начальник) |

```sql
-- Сотрудники и название отдела; сотрудники без отдела тоже попадут (dept_name = NULL)
select e.name, d.name as dept_name
from employees e
left join departments d on d.id = e.department_id;

-- Сотрудник и его начальник (self join)
select e.name as employee, m.name as manager
from employees e
left join employees m on m.id = e.manager_id;
```

### Anti-join: «найти то, чего нет»

```sql
-- Отделы, в которых нет ни одного сотрудника
select d.*
from departments d
left join employees e on e.department_id = d.id
where e.id is null;                 -- пары не нашлось → справа NULL

-- То же через NOT EXISTS (часто понятнее и не хуже по скорости)
select d.* from departments d
where not exists (select 1 from employees e where e.department_id = d.id);
```

### Подвох: условие в `ON` и в `WHERE` при `LEFT JOIN`

```sql
-- (А) Все клиенты + их ОПЛАЧЕННЫЕ заказы. Клиенты без оплаченных заказов останутся с NULL
select c.name, o.amount
from customers c
left join orders o on o.customer_id = c.id and o.status = 'PAID';

-- (Б) Фильтр в WHERE выбрасывает строки, где o.status = NULL,
--     то есть LEFT JOIN превращается в INNER JOIN — клиенты без заказов ПРОПАЛИ
select c.name, o.amount
from customers c
left join orders o on o.customer_id = c.id
where o.status = 'PAID';
```

Правило: условие на **правую** таблицу `LEFT JOIN` — в `ON`, если нужно сохранить все строки слева.

### Подвох: JOIN размножает строки

Если у клиента 3 заказа, после `JOIN` он встретится 3 раза. Поэтому `sum()` по полю клиента после `JOIN` с заказами посчитает его трижды. Агрегировать нужно до соединения (в подзапросе) или считать то, что относится к «многим».

---

## 5. Группировка и агрегаты

```sql
-- Сколько сотрудников и средняя зарплата по каждому отделу, только отделы с > 5 людей
select department_id,
       count(*)              as cnt,
       round(avg(salary), 2) as avg_salary,
       max(salary)           as max_salary
from employees
group by department_id
having count(*) > 5
order by avg_salary desc;
```

- Правило `GROUP BY`: в `SELECT` можно указывать **только** колонки из `GROUP BY` и агрегаты. `select department_id, name, count(*) ... group by department_id` — ошибка: какое из имён в группе показать? (Исключение PostgreSQL: можно, если группируете по первичному ключу таблицы.)
- `WHERE` фильтрует строки **до** группировки, `HAVING` — группы **после**. Фильтр, не связанный с агрегатом, ставьте в `WHERE`: так меньше строк уйдёт в группировку.
- Сотрудники с `department_id = NULL` попадут в **одну общую группу** `NULL`.
- Условный подсчёт (очень частый приём):

```sql
select customer_id,
       count(*)                                    as all_orders,
       count(*) filter (where status = 'PAID')     as paid,        -- PostgreSQL
       sum(case when status = 'CANCELLED' then 1 else 0 end) as cancelled  -- в любой СУБД
from orders
group by customer_id;
```

---

## 6. Подзапросы, CTE, UNION

### Подзапросы

```sql
-- Скалярный (одно значение): сотрудники с зарплатой выше средней по компании
select * from employees where salary > (select avg(salary) from employees);

-- Коррелированный (ссылается на внешнюю строку, логически выполняется для каждой строки):
-- сотрудники с зарплатой выше средней ПО СВОЕМУ отделу
select * from employees e
where salary > (select avg(salary) from employees x where x.department_id = e.department_id);

-- В FROM (derived table) — обязательно алиас
select dept, avg_s from (
    select department_id as dept, avg(salary) as avg_s from employees group by department_id
) t where avg_s > 200000;
```

**`IN` vs `EXISTS`:** по смыслу `EXISTS` отвечает «есть ли хоть одна строка» и останавливается на первой найденной. Современный планировщик PostgreSQL обычно превращает оба варианта в одинаковый semi-join, так что разница в скорости — миф. Реальная разница — в поведении с `NULL` у `NOT IN` (см. раздел 3).

### CTE (`WITH`)

CTE — именованный подзапрос. Делает сложный запрос читаемым: «сначала посчитай это, потом то».

```sql
with dept_avg as (
    select department_id, avg(salary) as avg_salary
    from employees
    group by department_id
)
select e.name, e.salary, d.avg_salary
from employees e
join dept_avg d on d.department_id = e.department_id
where e.salary > d.avg_salary;
```

С PostgreSQL 12 CTE по умолчанию **встраивается** в запрос (оптимизируется как обычный подзапрос). Раньше он всегда материализовался — это был «забор оптимизации». Управлять можно: `with x as materialized (...)`.

**Рекурсивный CTE** — для иерархий (оргструктура, дерево категорий):

```sql
-- Все подчинённые (прямые и косвенные) сотрудника с id = 1
with recursive subordinates as (
    select id, name, manager_id, 1 as level
    from employees where id = 1                          -- стартовая строка (якорь)
    union all
    select e.id, e.name, e.manager_id, s.level + 1
    from employees e
    join subordinates s on e.manager_id = s.id           -- шаг рекурсии
)
select * from subordinates;
```

### UNION

- `UNION` — склеить результаты двух запросов **и убрать дубликаты** (дорого: нужна сортировка или хэш).
- `UNION ALL` — склеить как есть. Быстрее; используйте, если дубликатов быть не может или они нужны.
- `INTERSECT` — пересечение, `EXCEPT` — разность.
- Количество и типы колонок в обоих запросах должны совпадать.

---

## 7. Оконные функции — то, что отличает «знаю SQL» от «писал 30 запросов»

**Идея:** агрегат с `GROUP BY` схлопывает строки группы в одну. Оконная функция считает то же самое, **но оставляет все строки**: к каждой строке добавляется значение, посчитанное по её «окну».

```sql
select name, department_id, salary,
       avg(salary) over (partition by department_id) as dept_avg   -- среднее по отделу рядом с каждым
from employees;
```

Синтаксис: `функция() over (partition by ... order by ... [рамка])`
- `partition by` — на какие группы делить (как `GROUP BY`, но без схлопывания). Без него окно — вся таблица.
- `order by` — порядок внутри окна (нужен для нумерации, нарастающих итогов, `lag`/`lead`).

### Нумерация: ROW_NUMBER, RANK, DENSE_RANK

Зарплаты в отделе: 300, 200, 200, 100.

| salary | `row_number()` | `rank()` | `dense_rank()` |
|---|---|---|---|
| 300 | 1 | 1 | 1 |
| 200 | 2 | 2 | 2 |
| 200 | 3 | 2 | 2 |
| 100 | 4 | **4** | **3** |

- `row_number` — всегда уникальный номер (при равенстве порядок случайный, если не добавить ещё поле в `order by`).
- `rank` — одинаковым одинаковый номер, потом **пропуск**.
- `dense_rank` — одинаковым одинаковый номер, **без пропуска**. Его берут для «N-я по величине зарплата».

### Соседние строки и нарастающие итоги

```sql
select created_at::date as day,
       amount,
       lag(amount)  over (order by created_at) as prev_amount,     -- значение из предыдущей строки
       lead(amount) over (order by created_at) as next_amount,     -- из следующей
       sum(amount)  over (order by created_at) as running_total    -- нарастающий итог
from orders;
```

Тонкость: при `order by` внутри `over` рамка по умолчанию — «от начала окна до текущей строки **включая всех с таким же значением сортировки**» (`RANGE`). Если у двух заказов одинаковый `created_at`, нарастающий итог у них будет одинаковый. Чтобы считать построчно: `rows between unbounded preceding and current row`.

Скользящее среднее за 7 строк: `avg(amount) over (order by day rows between 6 preceding and current row)`.

### Фильтр по оконной функции — только снаружи

```sql
select * from (
    select e.*, dense_rank() over (partition by department_id order by salary desc) as rnk
    from employees e
) t
where rnk <= 3;
```

---

## 8. Задачи с собеседований

Сначала попробуйте написать сами.

### Задача 1. Вторая по величине зарплата в компании

<details><summary>Решение</summary>

```sql
-- Вариант 1: максимум среди тех, кто меньше максимума
select max(salary) from employees
where salary < (select max(salary) from employees);

-- Вариант 2: dense_rank — легко обобщается до N-й
select distinct salary from (
    select salary, dense_rank() over (order by salary desc) as rnk from employees
) t where rnk = 2;

-- Вариант 3: offset (distinct обязателен, иначе при двух одинаковых максимумах вернёт снова максимум)
select distinct salary from employees order by salary desc offset 1 limit 1;
```
Что спросят дальше: «а если второй зарплаты нет?» — вариант 1 вернёт `NULL` (одна строка), варианты 2–3 вернут пустой результат.
</details>

### Задача 2. Сотрудники, которые получают больше своего начальника

<details><summary>Решение</summary>

```sql
select e.name, e.salary, m.name as manager, m.salary as manager_salary
from employees e
join employees m on m.id = e.manager_id
where e.salary > m.salary;
```
</details>

### Задача 3. Топ-3 самых высокооплачиваемых в каждом отделе

<details><summary>Решение</summary>

```sql
select department_id, name, salary from (
    select e.*, dense_rank() over (partition by department_id order by salary desc) as rnk
    from employees e
) t
where rnk <= 3
order by department_id, salary desc;
```
Уточнить у интервьюера: «топ-3 зарплаты» (`dense_rank`, людей может быть больше 3) или «ровно 3 человека» (`row_number`).
</details>

### Задача 4. Найти дубликаты email у клиентов

<details><summary>Решение</summary>

```sql
select email, count(*)
from customers
where email is not null
group by email
having count(*) > 1;

-- Без учёта регистра
select lower(email), count(*) from customers group by lower(email) having count(*) > 1;
```
</details>

### Задача 5. Удалить дубликаты, оставив запись с минимальным id

<details><summary>Решение</summary>

```sql
delete from customers c
where exists (
    select 1 from customers d
    where d.email = c.email and d.id < c.id      -- есть такой же email с меньшим id → c лишний
);

-- Через row_number
delete from customers
where id in (
    select id from (
        select id, row_number() over (partition by email order by id) as rn from customers
    ) t where rn > 1
);
```
На проде: сначала `select` тем же условием, проверить количество, и только потом `delete` — в транзакции.
</details>

### Задача 6. Сколько заказов у каждого клиента, включая клиентов без заказов

<details><summary>Решение</summary>

```sql
select c.id, c.name, count(o.id) as orders_cnt     -- count(o.id), а НЕ count(*)!
from customers c
left join orders o on o.customer_id = c.id
group by c.id, c.name
order by orders_cnt desc;
```
Подвох: `count(*)` посчитает строку с `NULL`-заказом и даст клиенту без заказов **1** вместо 0.
</details>

### Задача 7. Отделы, где средняя зарплата выше средней по компании

<details><summary>Решение</summary>

```sql
select d.name, avg(e.salary) as avg_salary
from departments d
join employees e on e.department_id = d.id
group by d.id, d.name
having avg(e.salary) > (select avg(salary) from employees);
```
</details>

### Задача 8. Выручка по месяцам и рост к прошлому месяцу в %

<details><summary>Решение</summary>

```sql
with monthly as (
    select date_trunc('month', created_at) as month, sum(amount) as revenue
    from orders
    where status = 'PAID'
    group by 1
)
select month, revenue,
       lag(revenue) over (order by month) as prev,
       round(100.0 * (revenue - lag(revenue) over (order by month))
             / nullif(lag(revenue) over (order by month), 0), 1) as growth_pct
from monthly
order by month;
```
`nullif(x, 0)` — защита от деления на ноль: вернёт `NULL` вместо ошибки.
</details>

### Задача 9. Последний заказ каждого клиента

<details><summary>Решение</summary>

```sql
-- PostgreSQL: DISTINCT ON — коротко и быстро
select distinct on (customer_id) *
from orders
order by customer_id, created_at desc;

-- Универсально: row_number
select * from (
    select o.*, row_number() over (partition by customer_id order by created_at desc) as rn
    from orders o
) t where rn = 1;
```
</details>

### Задача 10. Клиенты, у которых есть и оплаченные, и отменённые заказы

<details><summary>Решение</summary>

```sql
select customer_id
from orders
where status in ('PAID', 'CANCELLED')
group by customer_id
having count(distinct status) = 2;
```
</details>

### Задача 11. Перевод денег между счетами (банковская классика)

Таблица `accounts(id, balance)`. Перевести 100 со счёта 1 на счёт 2 так, чтобы баланс не ушёл в минус и не было гонки.

<details><summary>Решение</summary>

```sql
begin;
-- Блокируем ОБА счёта в одном порядке (по id), чтобы два встречных перевода не попали в deadlock
select id, balance from accounts where id in (1, 2) order by id for update;

update accounts set balance = balance - 100 where id = 1 and balance >= 100;
-- если обновилась 0 строк — денег не хватает → rollback
update accounts set balance = balance + 100 where id = 2;
commit;
```
Ещё лучше — ограничение в схеме: `check (balance >= 0)`, тогда БД сама не даст уйти в минус. Подробнее про блокировки — [databases.md](databases.md#7-блокировки).
</details>

### Задача 12. Дни подряд (gaps and islands) — задача «со звёздочкой»

Найти периоды, когда клиент делал заказы несколько дней подряд.

<details><summary>Решение</summary>

Идея: если из даты вычесть её порядковый номер, у дней, идущих подряд, получится одинаковое значение — это и есть «остров».

```sql
with days as (
    select distinct customer_id, created_at::date as day from orders
),
grp as (
    select customer_id, day,
           day - (row_number() over (partition by customer_id order by day))::int as island
    from days
)
select customer_id, min(day) as from_day, max(day) as to_day, count(*) as days_in_row
from grp
group by customer_id, island
having count(*) >= 2
order by customer_id, from_day;
```
</details>

### Задача 13. «Что вернёт запрос?» — проверка на понимание

<details><summary>Таблица t(x): 1, 2, NULL. Что вернут count(*), count(x), sum(x), avg(x)?</summary>

`count(*) = 3`, `count(x) = 2`, `sum(x) = 3`, `avg(x) = 1.5` (среднее по двум не-NULL, а не 3/3 = 1).
</details>

<details><summary>select * from t where x <> 1 — сколько строк?</summary>

Одну (`2`). Строка с `NULL` не попадёт: `NULL <> 1` → `NULL`, а не `true`.
</details>

<details><summary>Таблица a: 3 строки, b: 4 строки. Сколько строк вернёт a cross join b? А a left join b on false?</summary>

`cross join` — 12. `left join ... on false` — 3 (все строки `a`, справа `NULL`).
</details>

---

## 9. Изменение данных (DML)

```sql
insert into departments (id, name) values (1, 'IT'), (2, 'HR');

-- Вставка результата запроса
insert into archive_orders select * from orders where created_at < now() - interval '1 year';

update employees set salary = salary * 1.1 where department_id = 1;

-- UPDATE с JOIN (PostgreSQL)
update employees e
set salary = salary * 1.1
from departments d
where d.id = e.department_id and d.name = 'IT';

delete from orders where status = 'CANCELLED';

-- UPSERT: вставить, а если запись уже есть — обновить (PostgreSQL)
insert into customers (id, name, email) values (1, 'Иван', 'ivan@mail.ru')
on conflict (id) do update set email = excluded.email;   -- excluded — строка, которую пытались вставить

-- Вернуть то, что изменилось (PostgreSQL) — удобно, чтобы не делать второй select
update orders set status = 'PAID' where id = 10 returning *;
```

**`DELETE` vs `TRUNCATE` vs `DROP`:**
- `DELETE` — удаляет строки по условию, построчно, пишет каждую в журнал, срабатывают триггеры. Можно откатить.
- `TRUNCATE` — очищает всю таблицу разом, очень быстро, без условия. В PostgreSQL тоже транзакционный (можно откатить), но берёт эксклюзивную блокировку на таблицу.
- `DROP` — удаляет саму таблицу вместе со структурой.

---

## 10. DDL: таблицы, типы, ограничения

```sql
create table accounts (
    id         bigint generated always as identity primary key,  -- автоинкремент (современный вариант serial)
    number     varchar(20) not null unique,
    owner_id   bigint not null references customers (id) on delete restrict,
    balance    numeric(19, 2) not null default 0 check (balance >= 0),
    currency   char(3) not null,
    created_at timestamptz not null default now()
);
```

| Ограничение | Смысл |
|---|---|
| `PRIMARY KEY` | уникальный и не NULL идентификатор строки; автоматически создаёт индекс |
| `UNIQUE` | значения не повторяются (NULL-ов может быть много — они «не равны» друг другу); создаёт индекс |
| `FOREIGN KEY` (`REFERENCES`) | значение должно существовать в другой таблице. **Индекс на колонку FK PostgreSQL сам не создаёт** — его почти всегда стоит добавить |
| `NOT NULL`, `CHECK`, `DEFAULT` | понятно из названий |

`ON DELETE`: `RESTRICT`/`NO ACTION` (запретить удаление родителя), `CASCADE` (удалить детей), `SET NULL`.

Типы, о которых спрашивают:
- **Деньги — только `numeric`/`decimal`**, никогда `float`/`double` (`0.1 + 0.2 <> 0.3`). В Java — `BigDecimal`.
- Время — `timestamptz` (хранит момент в UTC и переводит в пояс сессии). `timestamp` без пояса — источник багов при переходе через пояса.
- `text` и `varchar(n)` в PostgreSQL по скорости одинаковы; `varchar(n)` — просто проверка длины.
- `uuid` — для id, которые генерирует приложение; в PostgreSQL 18 появилась `uuidv7()` — UUID, упорядоченный по времени, он гораздо дружелюбнее к B-tree индексу, чем случайный v4.
- `jsonb` — JSON в бинарном виде, с индексами GIN.

**Представление (VIEW)** — сохранённый `SELECT` с именем; данных не хранит, при каждом обращении выполняется заново. **Материализованное представление** (`materialized view`) хранит результат, его обновляют командой `refresh materialized view` — для тяжёлых отчётов.

**Триггер** — функция, которую СУБД сама вызывает при `INSERT`/`UPDATE`/`DELETE` (до или после). Применяют для аудита и историчности. Минусы: скрытая логика, которую не видно из кода приложения, сложнее отлаживать.

---

## 11. Шпаргалка «как ответить на вопрос»

- **Разница `WHERE` и `HAVING`?** `WHERE` фильтрует строки до группировки, `HAVING` — группы после. Агрегаты — только в `HAVING`.
- **Разница `UNION` и `UNION ALL`?** `UNION` убирает дубликаты (дороже), `UNION ALL` — нет.
- **`COUNT(*)` vs `COUNT(col)`?** Все строки против строк, где `col` не NULL.
- **Виды JOIN?** INNER, LEFT, RIGHT, FULL, CROSS + self join. Как найти «то, чего нет» — `LEFT JOIN ... IS NULL` или `NOT EXISTS`.
- **Почему `NOT IN` опасен?** Один `NULL` в подзапросе — и результат пустой.
- **Чем `rank` отличается от `dense_rank`?** `rank` после одинаковых делает пропуск номера, `dense_rank` — нет.
- **Оконная функция vs `GROUP BY`?** Окно не схлопывает строки.
- **Как писать запросы из Java безопасно?** Только параметры (`PreparedStatement`, `:param` в JPQL/Spring Data), никакой склейки строк — см. [SQL-инъекции](databases.md#13-sql-инъекции).

## 12. Блиц: PostgreSQL на собеседовании

Короткие вопросы «что будет, почему и как исправить», которые задают на собеседованиях в банки. Отвечать по схеме **проблема → механизм → решение**: правильный вывод без «почему» и «как избежать» засчитывают наполовину. Теория — [databases.md](databases.md): блокировки, MVCC, партиционирование.

### Блокировки

<details><summary>1. Транзакция A переводит со счёта 1 на счёт 2, транзакция B одновременно — со счёта 2 на счёт 1. Обе делают по два UPDATE. Что случится и как избежать?</summary>

**Deadlock.** A заблокировала строку 1 и ждёт строку 2, B заблокировала строку 2 и ждёт строку 1. Через `deadlock_timeout` (1 с) PostgreSQL находит цикл и **откатывает одну** транзакцию с ошибкой `deadlock detected` (SQLSTATE `40P01`). **Вторая продолжает работу и успешно коммитится** — ошибку получает только откаченная.

Как избежать — назвать обязательно, этого и ждут:
- **Блокировать в одном порядке**, например по возрастанию `id`: сначала обновлять меньший счёт, или заранее `select id from accounts where id in (1, 2) order by id for update`.
- **Повтор** откаченной транзакции в приложении (retry на `40P01`) — как страховка, а не как основное решение.
- Короткие транзакции: никаких внешних вызовов внутри.
</details>

<details><summary>2. select balance → в коде if (balance >= amount) → update set balance = :newBalance. Read Committed, два списания одновременно. Что не так? Три способа исправить.</summary>

**Lost update и уход в минус.** Оба запроса прочитали баланс 100, оба проверили `100 >= 70`, оба записали 30. Списали 140, а баланс 30. Между `select` и `update` строка не заблокирована, а `update` с готовым значением `:newBalance` затирает чужое изменение.

Три способа:
1. **Атомарный условный UPDATE** — самый простой и быстрый: `update accounts set balance = balance - :amount where id = 1 and balance >= :amount`. Проверить число обновлённых строк: 0 — денег не хватает. Проверка и запись делаются одной операцией под блокировкой строки.
2. **Пессимистичная блокировка** — `select ... for update` **в той же транзакции**, что и `update`. Второй запрос ждёт, потом читает уже новый баланс.
3. **Оптимистичная блокировка** — колонка `version`: `update ... set balance = ?, version = version + 1 where id = 1 and version = ?`. 0 обновлённых строк — кто-то успел раньше: перечитать и повторить.

Ещё вариант — уровень `Repeatable Read` или `Serializable` с повтором на ошибке сериализации.
</details>

<details><summary>3. Транзакция A сделала UPDATE строки и не закоммитила. Транзакция B делает обычный SELECT этой строки. Будет ждать? Что увидит?</summary>

**Не ждёт и видит старое значение** — то, что было до `UPDATE` транзакции A.

Почему — две части, назвать обе:
- **Не новое значение**, потому что транзакция видит только закоммиченные данные: грязного чтения в PostgreSQL нет ни на каком уровне.
- **Не ждёт**, потому что работает **MVCC**: `UPDATE` не меняет строку на месте, а создаёт новую версию, старая остаётся. `SELECT` читает версию, видимую в его снимке, и блокировку строки не проверяет. **Читатели не блокируют писателей, писатели не блокируют читателей.** Ждать будет только `UPDATE`, `DELETE` или `SELECT ... FOR UPDATE` в транзакции B.
</details>

### Партиционирование, индексы, MVCC

<details><summary>4. Таблица operations партиционирована по дням, партиций 365, индекс по client_id. Запрос where client_id = 42 без даты. Как выполнится и почему медленно? Что предложить?</summary>

**Не full scan.** Индексы на партициях локальные: `create index` на родительской таблице создал свой индекс на **каждой** из 365 партиций, и все они работают. Но без даты в `where` нет **partition pruning**, поэтому план — `Append` из 365 index scan, по одному спуску в индекс на каждую партицию. Медленно, потому что работы в 365 раз больше, чем при запросе в одну партицию, и время растёт с числом партиций. Частая ошибка — сказать «индекс не работает, будет full scan».

Что предложить, от простого к сложному:
- **Добавить диапазон дат**, если бизнесу это подходит: «операции клиента за последние 30 дней» — тогда сработает pruning, и запрос пойдёт в 30 партиций.
- **Пересмотреть ключ партиционирования**: если главный запрос — «по клиенту», а не «по дате», то партиционировать по `hash(client_id)` или делать подпартиции: дата → hash клиента.
- **Отдельная таблица под этот запрос**: например, последние операции клиента или агрегаты, обновляемые при записи.
- **Крупнее партиции** (по месяцам вместо дней): 12 спусков вместо 365, если по дням ничего не выигрываем.
</details>

<details><summary>5. Новая таблица, partition by range (op_date). Получится сделать primary key (id)? Если нет — почему и что делать?</summary>

**Нет**, будет ошибка: уникальный индекс на партиционированной таблице обязан включать **все** колонки ключа партиционирования.

**Почему:** индексы локальные, каждый проверяет уникальность только внутри своей партиции. Чтобы гарантировать уникальность `id` по всей таблице, базе пришлось бы при каждой вставке заглядывать во все партиции, а глобального индекса в PostgreSQL нет.

**Что делать:** `primary key (id, op_date)`. Уникальность самого `id` обеспечивает источник значений — общая последовательность (`bigint generated always as identity`) или UUID (лучше v7, он упорядочен по времени). Внешние ключи на такую таблицу тоже придётся делать составными — ещё один довод держать FK на партиционированные таблицы по минимуму.
</details>

<details><summary>6. В таблице 100 млн строк, каждый день delete записей старше 90 дней. Через месяц таблица на диске выросла, хотя строк примерно столько же. Почему и как исправить?</summary>

**Причина — MVCC и bloat.** `DELETE` не удаляет строку физически, а помечает её версию мёртвой. Место освобождает **VACUUM** (обычно autovacuum), но только для повторного использования **внутри** таблицы — ОС он место не отдаёт. При ежедневном удалении миллионов строк autovacuum не успевает: новые строки пишутся в новые страницы, файл растёт, раздуваются и индексы. Плюс сам `DELETE` миллионов строк — долгая транзакция, тяжёлый WAL и нагрузка на реплики.

Как исправить:
- **Правильно — партиционировать по дате** и удалять старые данные через `DROP` или `DETACH` партиции: мгновенно, без мёртвых строк и без VACUUM.
- **Если партиционировать нельзя** — удалять пачками по 10–50 тыс. строк и настроить autovacuum агрессивнее для этой таблицы (`autovacuum_vacuum_scale_factor`, `autovacuum_vacuum_cost_limit`).
- **Вернуть уже раздутое место**: `pg_repack` (без долгой блокировки) или `VACUUM FULL` (переписывает таблицу, но блокирует её целиком — на проде только в окно обслуживания).
</details>

<details><summary>7. payments партиционирована по месяцам (created_at) за 3 года, индекс по status. Запрос where status = 'PENDING' and created_at >= now() - interval '1 day'. Сколько партиций и сработает ли индекс?</summary>

**Партиций — одна, иногда две.** Партиции **месячные**, а сутки почти всегда лежат внутри текущего месяца. Две — только если запрос выполняется 1-го числа и окно захватывает конец прошлого месяца. Подвох вопроса — не перепутать месячные партиции с дневными.

Тонкость: `now()` вычисляется не при планировании, а при выполнении, поэтому лишние партиции отсекаются уже **во время выполнения** (runtime pruning). В `EXPLAIN` они видны как `Subplans Removed: N`. С константой `'2026-11-27'` отсечение было бы на этапе плана.

**Индекс внутри партиции** — зависит от селективности. Если `PENDING` — малая доля строк, будет index scan (или bitmap). Если таких строк много, планировщик выберет seq scan по партиции, и это правильно. У `status` мало разных значений, поэтому лучше:
- **частичный индекс** `create index on payments (created_at) where status = 'PENDING'` — маленький и точно под запрос;
- или составной индекс `(status, created_at)`.
</details>

---

<details><summary>8. Как найти все заказы клиента 12345 по B-tree? Что произойдёт при заполнении листа?</summary>

Ключи-разделители ведут от корня через внутренние страницы к первому подходящему листу. По соседним листам читаем совпадения до большего ключа. При обычном Index Scan по TID идём в таблицу за видимыми версиями и остальными полями. Если для вставки не удалось освободить место, лист делится, новый указатель добавляется в родителя. [Схема поиска и вставки](databases.md#путь-от-ключа-до-заказа).
</details>

<details><summary>9. Почему план для 95% заказов со статусом PAID может быть Seq Scan? Означает ли это раздувание индекса?</summary>

Для SELECT * по индексу на status может потребоваться прочитать почти все страницы таблицы плюс индекс. Последовательное чтение может стоить дешевле. Доля подходящих строк и физическое раздувание индекса — разные свойства. Универсального порога нет.
</details>

<details><summary>10. SELECT status по B-tree на status. Все изменения закоммичены. Почему у Index Only Scan бывают Heap Fetches?</summary>

Индекс может вернуть все нужные значения, но видимость версии зависит от снимка. Например, чужой COMMIT после создания снимка не делает запись видимой в этом снимке. Собственные изменения транзакция может видеть до COMMIT.

Для каждого найденного TID проверяется бит all-visible соответствующей страницы таблицы в Visibility Map. Если он установлен, проверка в heap не нужна. Если сброшен, PostgreSQL проверяет видимость версии в таблице. Один UPDATE может сбросить бит для всей страницы. COMMIT сам его не восстанавливает. VACUUM, в том числе автоматический, может выставить бит, когда все версии на странице видны всем.

В EXPLAIN (ANALYZE, BUFFERS) показатель Heap Fetches у этого узла считает обращения за версиями в таблицу, а не физические чтения с диска. Ноль означает, что при этом выполнении узлу хватило индекса и карты видимости. [Документация PostgreSQL](https://www.postgresql.org/docs/current/indexes-index-only-scans.html).
</details>

## 13. Блиц: задачи на запросы

Задачи на учебной схеме из [§0](#0-учебная-схема) ([sql/seed.sql](sql/seed.sql)). Результаты проверены в PostgreSQL на этих данных.

<details><summary>S-1. Для каждого отдела — название, число сотрудников, средняя зарплата; отделы без сотрудников тоже, с нулём. Сортировка по числу сотрудников по убыванию.</summary>

```sql
select d.name, count(e.id) as cnt, round(avg(e.salary)) as avg_salary
from departments d
left join employees e on e.department_id = d.id
group by d.id, d.name
order by cnt desc;
```

| name | cnt | avg_salary |
|---|---|---|
| Разработка | 6 | 258333 |
| Аналитика | 4 | 222500 |
| Продажи | 4 | 148750 |
| Юристы | 0 | |

Подвохи:
- **Порядок в `LEFT JOIN`.** Слева — таблица, все строки которой нужны, то есть `departments`. Если написать `from employees left join departments`, «Юристы» пропадут, зато появится строка с `name = NULL` и тремя сотрудниками без отдела.
- **`count(e.id)`, а не `count(*)`.** Для отдела без сотрудников `LEFT JOIN` даёт одну строку с `NULL` справа, и `count(*)` посчитает её как 1. `count(колонка)` пропускает `NULL`.
- **`group by d.id, d.name`**, а не только по имени: два отдела с одинаковым названием не должны склеиться.
- `avg` для пустого отдела — `NULL`. Если нужен 0 — `coalesce(avg(...), 0)`.
</details>

<details><summary>S-2. Что вернёт select name from employees where id not in (select manager_id from employees)? Как правильно?</summary>

**Ноль строк.** У CEO и у сотрудника 17 `manager_id = NULL`, и он попадает в подзапрос. `x NOT IN (2, 3, NULL)` раскрывается в `x <> 2 AND x <> 3 AND x <> NULL`. Последнее сравнение даёт `NULL`, всё выражение — `NULL` или `false`, а `WHERE` пропускает только `true`. Одного `NULL` в подзапросе достаточно, чтобы `NOT IN` не вернул ничего.

Правильно — `NOT EXISTS`. Он не ломается на `NULL`, и планировщик превращает его в anti-join:

```sql
select name from employees e
where not exists (select 1 from employees s where s.manager_id = e.id);
```

Или отфильтровать `NULL` в подзапросе: `where id not in (select manager_id from employees where manager_id is not null)`. Третий вариант — `left join ... where s.id is null` ([§4, anti-join](#anti-join-найти-то-чего-нет)). Результат — 12 сотрудников, у которых нет подчинённых.
</details>

<details><summary>S-3. Для каждого клиента с оплаченными заказами — имя, сумма оплат и доля в общей оплаченной выручке в % (один знак). Без подзапроса для общей суммы.</summary>

```sql
select c.name,
       sum(o.amount) as paid,
       round(100.0 * sum(o.amount) / sum(sum(o.amount)) over (), 1) as share_pct
from customers c
join orders o on o.customer_id = c.id
where o.status = 'PAID'
group by c.id, c.name
order by paid desc;
```

| name | paid | share_pct |
|---|---|---|
| ООО Ромашка | 71300.00 | 66.5 |
| Белова Вера | 11600.00 | 10.8 |
| Алексеев Борис | 11000.50 | 10.3 |
| … | | |

Ключевой приём — **оконная функция поверх агрегата**: `sum(sum(o.amount)) over ()`. Внутренний `sum` считается по группе, то есть по клиенту. Окно выполняется **после** `GROUP BY` ([§1](#1-порядок-выполнения-запроса--главное-что-нужно-понять)) и суммирует уже готовые суммы по всем строкам результата, потому что `over ()` пустое. Так общая сумма оказывается в каждой строке без подзапроса.

Подвохи:
- `LEFT JOIN` + `where o.status = 'PAID'` — это фактически `INNER JOIN`: условие на правую таблицу в `WHERE` отбрасывает строки с `NULL` ([§4](#подвох-условие-в-on-и-в-where-при-left-join)). Здесь нужны только клиенты с оплатами, поэтому честнее писать `JOIN`.
- `100.0`, а не `100`, чтобы не получить целочисленное деление, если суммы целые.
- Группировать по `c.id`: «Алексеев Борис» и «Борис Алексеев» — разные клиенты, а однофамильцы с одинаковым именем склеились бы.
</details>

<details><summary>S-4. Для каждого клиента — оплаченный заказ, на котором нарастающая сумма оплат впервые превысила 20 000: клиент, id заказа, дата, нарастающая сумма.</summary>

Разбить на шаги: сначала нарастающий итог по каждому клиенту (§7), потом найти строку, где он «перешагнул» порог.

```sql
with r as (
    select o.customer_id, o.id, o.amount, o.created_at,
           sum(o.amount) over (partition by o.customer_id
                               order by o.created_at, o.id) as running
    from orders o
    where o.status = 'PAID'
)
select c.name, r.id as order_id, r.created_at, r.running
from r
join customers c on c.id = r.customer_id
where r.running > 20000
  and r.running - r.amount <= 20000   -- до этого заказа порог ещё не был превышен
order by c.name;
```

Результат — одна строка: «ООО Ромашка», заказ 5 от 02.02.2026, 37 000 (15 000 + 22 000). Остальные клиенты до 20 000 не дошли: у Беловой 11 600, у Алексеева 11 000,50.

Разбор:
- `partition by customer_id` — отдельный итог для каждого клиента; `order by created_at` — нарастание по времени.
- `id` в `order by` окна нужен на случай двух заказов в одну секунду. По умолчанию рамка окна — `RANGE`, и строки с одинаковым значением сортировки суммируются вместе.
- Фильтровать по оконной функции можно только **снаружи** (CTE или подзапрос), в `WHERE` того же запроса нельзя ([§7](#фильтр-по-оконной-функции--только-снаружи)).
- `running - amount <= 20000` — «итог до этого заказа ещё не превышал порог». Работает, потому что суммы положительные. Универсальный вариант — взять первую строку среди `running > 20000`: `distinct on (customer_id) ... order by customer_id, created_at, id` или `row_number() = 1`.
</details>

<details><summary>S-5. Бухгалтерия: обороты по каждому счёту за ноябрь — сумма по дебету и по кредиту; счета без движения тоже, с нулями.</summary>

Своя схема: одна проводка — одна строка, у неё **два** счёта.

```sql
accounts (id, number, name, kind)                     -- kind: 'A' активный, 'P' пассивный
postings (id, op_date, debit_id, credit_id, amount)   -- Дт debit_id — Кт credit_id → accounts.id
```

Главное в задаче: счёт может стоять в проводке **в любой из двух колонок**. Поэтому проводку надо «развернуть» в две строки движения, либо соединять счёт с проводками по условию «дебет или кредит».

**Вариант 1 — развернуть проводку через `UNION ALL`** (самый понятный):

```sql
with moves as (
    select debit_id as account_id, amount as debit, 0 as credit
    from postings
    where op_date >= date '2026-11-01' and op_date < date '2026-12-01'
    union all
    select credit_id, 0, amount
    from postings
    where op_date >= date '2026-11-01' and op_date < date '2026-12-01'
)
select a.number, a.name,
       coalesce(sum(m.debit), 0)  as debit_turnover,
       coalesce(sum(m.credit), 0) as credit_turnover
from accounts a
left join moves m on m.account_id = a.id
group by a.id, a.number, a.name
order by a.number;
```

**Вариант 2 — условная агрегация:**

```sql
select a.number, a.name,
       coalesce(sum(p.amount) filter (where p.debit_id  = a.id), 0) as debit_turnover,
       coalesce(sum(p.amount) filter (where p.credit_id = a.id), 0) as credit_turnover
from accounts a
left join postings p
       on (p.debit_id = a.id or p.credit_id = a.id)
      and p.op_date >= date '2026-11-01' and p.op_date < date '2026-12-01'   -- дата в ON, не в WHERE
group by a.id, a.number, a.name
order by a.number;
```

**Вариант 3 — один проход по проводкам** (`LATERAL` + `VALUES`, только PostgreSQL): `from postings p cross join lateral (values (p.debit_id, p.amount, 0), (p.credit_id, 0, p.amount)) as m(account_id, debit, credit)` — то же, что `UNION ALL`, но таблица читается один раз.

Подвохи:
- **Два независимых `LEFT JOIN` к одной таблице** (`postings pd on pd.debit_id = a.id` и `postings pc on pc.credit_id = a.id`) дают **декартово произведение** внутри счёта: 3 проводки по дебету × 2 по кредиту = 6 строк, и каждая сумма умножается. На тестовых данных такой запрос показал по дебету 180 000 вместо 60 000. Ошибка тихая: запрос выполняется, цифры правдоподобные.
- **Фильтр по дате в `WHERE`** при `LEFT JOIN` выкидывает счета без движения (у них дата `NULL`). При двух соединениях и `OR` ещё хуже: строка проходит, если **одна** из дат ноябрьская, и в сумму попадают октябрьские проводки второй стороны.
- Слева — `accounts`: нужны все счета, а не все проводки.
- `sum(debit_id)` складывает номера счетов — складывать надо `amount`.
- Полуоткрытый интервал `>= 1-е число and < 1-е следующего месяца` верен и для `date`, и для `timestamp`; `between … '2026-11-30'` для `timestamp` теряет весь последний день.
- Индексы: для варианта 1 достаточно индекса (или партиций) по `op_date` — читаем месяц и разворачиваем. Вариант 2 с `OR` в `ON` планировщику сложнее: нужен индекс и на `debit_id`, и на `credit_id` (BitmapOr), на больших объёмах обычно медленнее.

Результаты всех трёх подвохов и вариантов 1–2 проверены на тестовых данных (SQLite).
</details>

<details><summary>S-6. Вывести всех покупателей, количество и сумму только оплаченных заказов за ноябрь 2026 года. Как сохранить покупателя, у которого есть только отменённый заказ?</summary>

Покупатели определяют строки отчёта. Условия на заказы определяют, что попадёт в агрегаты.

```sql
SELECT c.id AS customer_id, c.name,
       COUNT(o.id) AS orders_count,
       COALESCE(SUM(o.amount), 0) AS total_amount
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
                  AND o.status = 'PAID'
                  AND o.created_at >= DATE '2026-11-01'
                  AND o.created_at <  DATE '2026-12-01'
GROUP BY c.id, c.name
ORDER BY total_amount DESC;
```

Если фильтровать в WHERE после соединения по клиенту, единственная строка с CANCELLED исчезнет. Даже OR o.id IS NULL не спасёт её, поскольку совпадение по клиенту уже было. При фильтре в ON совпадений нет и LEFT JOIN сохраняет покупателя с NULL справа. COUNT(o.id) даст 0, COUNT(*) даст 1, SUM даст NULL до COALESCE. Уточняй c.id, поскольку id есть в обеих таблицах. Проверь отсутствие заказов, только отменённые, ровно полночь 1 ноября и 1 декабря.
</details>

<details><summary>S-7. Две выполненные задачи и три премии у сотрудника. Сколько строк дадут два LEFT JOIN по employee_id? Как получить верные суммы с одним CTE?</summary>

Каждая задача соединится с каждой премией сотрудника. Для часов 3 и 5 и премий 1000, 2000, 3000 получится 6 строк, 24 часа и 12000. SUM(DISTINCT amount) потеряет разные премии одинакового размера.

Сначала получаем одну строку на сотрудника, включая тех, у кого нет задач. Внутри CTE алиас b ещё недоступен. Во внешнем запросе имя CTE нужно указать в FROM или JOIN. После присоединения премий готовые показатели задач повторяются, поэтому включаем их в GROUP BY и суммируем только премии.

```sql
WITH tasks_empl AS (
    SELECT e.id, e.name, COUNT(t.id) AS task_count,
           COALESCE(SUM(t.hours), 0) AS all_hours
    FROM employees e
    LEFT JOIN tasks t ON t.employee_id = e.id AND t.status = 'DONE'
    GROUP BY e.id, e.name
)
SELECT a.id, a.name, a.task_count, a.all_hours,
       COALESCE(SUM(b.amount), 0) AS bonus
FROM tasks_empl a
LEFT JOIN bonuses b ON b.employee_id = a.id
GROUP BY a.id, a.name, a.task_count, a.all_hours;
```

Ожидаем 2 задачи, 8 часов и 6000. Без задач и премий получаем три нуля. Альтернатива — сгруппировать задачи и премии отдельно по employee_id в двух CTE, затем присоединить оба к employees без внешней группировки.
</details>

<details><summary>S-8. Почему SELECT c.id AS customer_id, SUM(o.amount) с GROUP BY customer_id может дать ошибку в PostgreSQL?</summary>

Пусть customers c соединена с orders o по o.customer_id = c.id. При совпадении имени входной колонки и выходного псевдонима GROUP BY в PostgreSQL предпочитает входную колонку. Здесь это o.customer_id. Выбранный c.id остаётся вне группировки. Пиши GROUP BY c.id. При LEFT JOIN это также сохраняет отдельных клиентов без заказов, у которых o.customer_id равен NULL.

Две независимые связи 1:N (клиент — заказы и клиент — платежи) при прямом соединении дают все пары внутри клиента. При m заказах и n платежах, когда обе стороны непусты, каждая сумма заказа повторяется n раз, платежа — m раз. Для самопроверки бери разные m и n.
</details>

<details><summary>S-9. Как начислить бонус один раз через INSERT внутри WITH? Почему двух команд в транзакции с ON CONFLICT DO NOTHING мало?</summary>

В PostgreSQL внутри WITH можно изменять данные. Для внешнего запроса именем CTE обозначены строки из RETURNING. Без RETURNING вставка выполнится, но использовать её результат в FROM нельзя.

```sql
WITH inserted AS (
    INSERT INTO bonus_inbox (order_id, customer_id, amount)
    VALUES (:orderId, :customerId, :amount)
    ON CONFLICT (order_id) DO NOTHING
    RETURNING customer_id, amount
)
UPDATE bonus_accounts AS a
SET balance = a.balance + i.amount
FROM inserted AS i
WHERE a.customer_id = i.customer_id
RETURNING a.balance;
```

Для одного начисления на заказ нужен UNIQUE или PRIMARY KEY на order_id. Счёт существует, customer_id в bonus_accounts уникален. Новая запись даёт строку для UPDATE, дубль даёт пустой результат. Отдельный безусловный UPDATE после DO NOTHING сработал бы в обоих случаях. Если счёт может отсутствовать, проверь этот случай отдельно — ноль обновлений сам по себе не откатывает вставку.

[PostgreSQL — изменение данных в WITH](https://www.postgresql.org/docs/current/queries-with.html#QUERIES-WITH-MODIFYING)
</details>

<details><summary>S-10. Отчёт по продавцам за месяц. Как посчитать оплаченные заказы с несколькими частичными возвратами и проверить план?</summary>

Внутри CTE одна строка соответствует заказу. Заказ на 1000 с возвратами 200 и 300 после JOIN даёт две строки. Суммируем возвраты, а цену заказа берём один раз. SUM(DISTINCT amount) по продавцу потеряет разные заказы одинаковой стоимости. Статус заказа в ON у LEFT JOIN с возвратами исключит совпадения справа, но сохранит отменённый заказ слева.

```sql
WITH orders_refunds AS (
    SELECT o.id AS order_id, o.seller_id,
           o.amount AS order_amount,
           COALESCE(SUM(r.amount), 0) AS total_refund
    FROM orders o
    LEFT JOIN refunds r ON r.order_id = o.id AND r.status = 'SUCCESS'
    WHERE o.status = 'PAID'
      AND o.created_at >= '2026-11-01'
      AND o.created_at <  '2026-12-01'
    GROUP BY o.id, o.seller_id, o.amount
)
SELECT s.id AS seller_id, s.name AS seller_name,
       COUNT(x.order_id) AS orders_count,
       COALESCE(SUM(x.order_amount), 0) AS orders_amount,
       COALESCE(SUM(x.total_refund), 0) AS refunds_amount,
       COALESCE(SUM(x.order_amount - x.total_refund), 0) AS revenue
FROM sellers s
LEFT JOIN orders_refunds x ON x.seller_id = s.id
GROUP BY s.id, s.name
ORDER BY revenue DESC, s.id;
```

Для диагностики поставь перед WITH команду `EXPLAIN (ANALYZE, BUFFERS)`. ANALYZE исполняет запрос. Сравни Execution Time, оценку rows с actual rows, loops, shared hit/read, temp read/written. При нескольких loops фактические строки узла показаны в среднем за проход. Ищи имена реально прочитанных секций, Subplans Removed и never executed. Отсутствие лишних секций в плане возможно уже при планировании.

Фильтр в ON может использовать индекс. Проверь кандидаты для небольшой доли подходящих строк. При больших выборках сканирование и хеш-соединение могут быть дешевле. Необходимость индексов оценивай по измерениям с учётом затрат на запись.

```sql
CREATE INDEX orders_paid_date ON orders (created_at) WHERE status = 'PAID';
CREATE INDEX refunds_success_order ON refunds (order_id) WHERE status = 'SUCCESS';
```

Partition pruning исключает секции по границам ключа секционирования. Индекс для этого не обязателен. Для RANGE по created_at заранее продумай ключи: в PostgreSQL первичный ключ секционированной таблицы должен включать ключ секционирования. Один PRIMARY KEY (id) из исходной схемы так сохранить нельзя.
</details>

## Где тренироваться

- [sql-ex.ru](https://sql-ex.ru) — классический русскоязычный задачник.
- [pgexercises.com](https://pgexercises.com) — задачи именно на PostgreSQL, с разбором.
- LeetCode → раздел Database (вкладка SQL 50).
