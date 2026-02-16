# Cassandra DB - Лабораторна робота

## Підготовка

### 1. Запуск БД
```bash
docker compose up -d
```

### 2. Перевіряємо статус
```bash
docker exec -it cassandra-node1 nodetool status
```

### 3. Підключення до CQL
```bash
docker exec -it cassandra-node1 cqlsh
```

### 4. Створюємо keyspace

```cql
CREATE KEYSPACE shop
WITH replication = {
    'class': 'SimpleStrategy',
    'replication_factor': 1
};
```

Перехід до створеного keyspace
```cql
USE shop;
```

### 5. Створюємо таблицю items


```cql
CREATE TABLE items (
    category text,
    price decimal,
    item_id uuid,
    name text,
    producer text,
    properties map<text, text>,
    PRIMARY KEY (category, price, item_id)
) WITH CLUSTERING ORDER BY (price ASC);

CREATE INDEX ON items (ENTRIES(properties));
```


### 6. Додаємо тестові дані до items

```cql
INSERT INTO items (category, price, item_id, name, producer, properties)
VALUES ('electronics', 299.99, uuid(), 'Galaxy S25', 'Samsung', {'color': 'black', 'storage': '128GB', 'ram': '8GB'});

INSERT INTO items (category, price, item_id, name, producer, properties)
VALUES ('electronics', 599.99, uuid(), 'MacBook Air', 'Apple', {'color': 'silver', 'storage': '512GB', 'ram': '16GB', 'screen': '15.6'});

INSERT INTO items (category, price, item_id, name, producer, properties)
VALUES ('electronics', 149.99, uuid(), 'T110', 'JBL', {'color': 'white', 'battery': '30h', 'noise_cancelling': 'yes'});

INSERT INTO items (category, price, item_id, name, producer, properties)
VALUES ('electronics', 899.99, uuid(), 'iPad', 'Apple', {'color': 'gray', 'storage': '256GB', 'screen': '12.9'});

INSERT INTO items (category, price, item_id, name, producer, properties)
VALUES ('books', 19.99, uuid(), 'Learn Cassandra', 'O''Reilly', {'pages': '350', 'language': 'English', 'format': 'hardcover'});

INSERT INTO items (category, price, item_id, name, producer, properties)
VALUES ('books', 29.99, uuid(), 'Database Design', 'O''Reilly', {'pages': '500', 'language': 'English', 'format': 'paperback'});

INSERT INTO items (category, price, item_id, name, producer, properties)
VALUES ('books', 15.99, uuid(), 'Python Basics', 'CodePress', {'pages': '280', 'language': 'Ukrainian', 'format': 'paperback'});
```

### 7. Створюємо таблицю orders

```cql
CREATE TABLE orders (
    customer_name text,
    order_date timestamp,
    order_id uuid,
    item_ids list<uuid>,
    total_amount decimal,
    status text,
    PRIMARY KEY (customer_name, order_date, order_id)
) WITH CLUSTERING ORDER BY (order_date DESC);
```

### 8. Додавання тестових даних до orders

```cql
INSERT INTO orders (customer_name, order_date, order_id, item_ids, total_amount, status)
VALUES ('Олександр Перевернищенко', '2024-01-15 10:30:00', uuid(), [uuid(), uuid()], 319.98, 'completed');

INSERT INTO orders (customer_name, order_date, order_id, item_ids, total_amount, status)
VALUES ('Олександр Перевернищенко', '2024-02-20 14:15:00', uuid(), [uuid()], 599.99, 'completed');

INSERT INTO orders (customer_name, order_date, order_id, item_ids, total_amount, status)
VALUES ('Олександр Перевернищенко', '2024-03-10 09:00:00', uuid(), [uuid(), uuid(), uuid()], 1049.97, 'processing');

INSERT INTO orders (customer_name, order_date, order_id, item_ids, total_amount, status)
VALUES ('Марія Коваленко', '2024-01-25 11:45:00', uuid(), [uuid()], 149.99, 'completed');

INSERT INTO orders (customer_name, order_date, order_id, item_ids, total_amount, status)
VALUES ('Марія Коваленко', '2024-03-05 16:20:00', uuid(), [uuid(), uuid()], 45.98, 'completed');

INSERT INTO orders (customer_name, order_date, order_id, item_ids, total_amount, status)
VALUES ('Петро Сидоренко', '2024-02-10 13:30:00', uuid(), [uuid()], 899.99, 'completed');
```

---

## Частина 2 (Робота з запитами)

### Таблиця items

#### 1. Напишіть запит, який показує структуру створеної таблиці (команда DESCRIBE)

<details open>

<summary>Запит</summary>

```cql
DESCRIBE TABLE items;
```

</details>

<details open>

<summary>Результат</summary>

```js
CREATE TABLE shop.items (
    category text,
    price decimal,
    item_id uuid,
    name text,
    producer text,
    properties map<text, text>,
    PRIMARY KEY (category, price, item_id)
) WITH CLUSTERING ORDER BY (price ASC, item_id ASC)
    AND additional_write_policy = '99p'
    AND allow_auto_snapshot = true
    AND bloom_filter_fp_chance = 0.01
    AND caching = {'keys': 'ALL', 'rows_per_partition': 'NONE'}
    AND cdc = false
    AND comment = ''
    AND compaction = {'class': 'org.apache.cassandra.db.compaction.SizeTieredCompactionStrategy', 'max_threshold': '32', 'min_threshold': '4'}
    AND compression = {'chunk_length_in_kb': '16', 'class': 'org.apache.cassandra.io.compress.LZ4Compressor'}
    AND memtable = 'default'
    AND crc_check_chance = 1.0
    AND default_time_to_live = 0
    AND extensions = {}
    AND gc_grace_seconds = 864000
    AND incremental_backups = true
    AND max_index_interval = 2048
    AND memtable_flush_period_in_ms = 0
    AND min_index_interval = 128
    AND read_repair = 'BLOCKING'
    AND speculative_retry = '99p';

CREATE INDEX items_properties_idx ON shop.items (entries(properties));
```

</details>

#### 2. Напишіть запит, який виводить усі товари в певній категорії відсортовані за ціною

<details open>

<summary>Запит</summary>

```cql
SELECT * FROM items WHERE category = 'electronics' ORDER BY price DESC;
```

</details>

<details open>

<summary>Результат</summary>

```js
category    | price  | item_id                              | name        | producer | properties
-------------+--------+--------------------------------------+-------------+----------+--------------------------------------------------------------------------
 electronics | 899.99 | 4bfa9216-339d-4596-a3de-0d2cfd86772c |        iPad |    Apple |                  {'color': 'gray', 'screen': '12.9', 'storage': '256GB'}
 electronics | 599.99 | 62bf2092-09aa-4584-9494-2efba55aa947 | MacBook Air |    Apple | {'color': 'silver', 'ram': '16GB', 'screen': '15.6', 'storage': '512GB'}
 electronics | 299.99 | 7cc3f3fb-a006-4f31-806a-6a75208ecf1c |  Galaxy S25 |  Samsung |                     {'color': 'black', 'ram': '8GB', 'storage': '128GB'}
 electronics | 149.99 | b692c0df-6de6-47ed-8226-33df53ef65ac |        T110 |      JBL |          {'battery': '30h', 'color': 'white', 'noise_cancelling': 'yes'}
```

</details>

#### 3. Напишіть запити, які вибирають товари за різними критеріями в межах певної категорії

##### 3.1. За назвою

<details open>

<summary>Запит</summary>

```cql
SELECT * FROM items WHERE category = 'electronics' AND name = 'Laptop Pro';
```

**Примітка:** Для цього запиту потрібно створити додатковий індекс на поле name:

```cql
CREATE INDEX items_name_idx ON items (name);
```

**Для Cassandra 5.0+ (опціонально, кращі характеристики):**
```cql
CREATE CUSTOM INDEX items_name_sai ON items (name)
USING 'org.apache.cassandra.index.sai.StorageAttachedIndex';
```

Після створення індексу можна виконати:

```cql
SELECT * FROM items WHERE category = 'electronics' AND name = 'Laptop Pro';
```

</details>

<details open>

<summary>Результат</summary>

```js
-- залиш пустим, я заповню
```

</details>

##### 3.2. За ціною (в проміжку)

<details open>

<summary>Запит</summary>

```cql
SELECT * FROM items WHERE category = 'electronics' AND price >= 200 AND price <= 600;
```

</details>

<details open>

<summary>Результат</summary>

```js
-- залиш пустим, я заповню
```

</details>

##### 3.3. За ціною та виробником

<details open>

<summary>Запит</summary>

```cql
CREATE INDEX items_producer_idx ON items (producer);
```

**Для Cassandra 5.0+ (опціонально):**
```cql
CREATE CUSTOM INDEX items_producer_sai ON items (producer)
USING 'org.apache.cassandra.index.sai.StorageAttachedIndex';
```

Запит з фільтрацією:
```cql
SELECT * FROM items WHERE category = 'electronics' AND producer = 'TechCorp' AND price >= 200 AND price <= 600;
```

</details>

<details open>

<summary>Результат</summary>

```js
-- залиш пустим, я заповню
```

</details>

#### 4. Напишіть запити, які вибирають товари за

##### 4.1. наявність певних характеристик

<details open>

<summary>Запит</summary>

```cql
SELECT * FROM items WHERE category = 'electronics' AND properties CONTAINS KEY 'storage';
```

</details>

<details open>

<summary>Результат</summary>

```js
-- залиш пустим, я заповню
```

</details>

##### 4.2. Певна характеристика та її значення

<details open>

<summary>Запит</summary>

```cql
SELECT * FROM items WHERE category = 'electronics' AND properties['color'] = 'black';
```

</details>

<details open>

<summary>Результат</summary>

```js
-- залиш пустим, я заповню
```

</details>

#### 5. Оновити опис товару

##### 5.1. Змінити існуючі значення певної характеристики

<details open>

<summary>Запит</summary>

```cql
-- Спочатку знайдемо товар для оновлення
SELECT item_id, price FROM items WHERE category = 'electronics' AND name = 'Smartphone X1';

-- Припустимо, item_id = '123e4567-e89b-12d3-a456-426614174000' і price = 299.99
UPDATE items 
SET properties['color'] = 'blue' 
WHERE category = 'electronics' AND price = 299.99 AND item_id = 123e4567-e89b-12d3-a456-426614174000;
```

**Примітка:** Замініть UUID на фактичне значення з вашої бази даних.

</details>

<details open>

<summary>Результат</summary>

```js
-- залиш пустим, я заповню
```

</details>

##### 5.2. Додайте нові властивості (характеристики) товару

<details open>

<summary>Запит</summary>

```cql
-- Припустимо, ми додаємо нові характеристики до того ж товару
UPDATE items 
SET properties = properties + {'warranty': '2 years', 'weight': '180g'} 
WHERE category = 'electronics' AND price = 299.99 AND item_id = 123e4567-e89b-12d3-a456-426614174000;
```

**Примітка:** Замініть UUID на фактичне значення з вашої бази даних.

</details>

<details open>

<summary>Результат</summary>

```js
-- залиш пустим, я заповню
```

</details>

##### 5.3. Видалити характеристику товару

<details open>

<summary>Запит</summary>

```cql
UPDATE items 
SET properties = properties - {'storage'} 
WHERE category = 'electronics' AND price = 299.99 AND item_id = 123e4567-e89b-12d3-a456-426614174000;
```

**Примітка:** Замініть UUID на фактичне значення з вашої бази даних.

</details>

<details open>

<summary>Результат</summary>

```js
-- залиш пустим, я заповню
```

</details>

---

### Таблиця orders

#### 6. Напишіть запит, який показує структуру створеної таблиці (команда DESCRIBE)

<details open>

<summary>Запит</summary>

```cql
DESCRIBE TABLE orders;
```

</details>

<details open>

<summary>Результат</summary>

```js
-- залиш пустим, я заповню
```

</details>

#### 7. Для замовника виведіть всі його замовлення відсортовані за часом коли вони були зроблені

<details open>

<summary>Запит</summary>

```cql
SELECT * FROM orders WHERE customer_name = 'Іван Петренко';
```

**Примітка:** Замовлення автоматично відсортовані за order_date в порядку DESC (від нових до старих) завдяки CLUSTERING ORDER BY.

</details>

<details open>

<summary>Результат</summary>

```js
-- залиш пустим, я заповню
```

</details>

#### 8. Для замовника знайдіть замовлення з певним товаром

<details open>

<summary>Запит</summary>

```cql
-- Спочатку створимо індекс для пошуку в списку item_ids
CREATE INDEX orders_items_idx ON orders (item_ids);
```

```cql
-- Припустимо, ми шукаємо замовлення з item_id = '123e4567-e89b-12d3-a456-426614174000'
SELECT * FROM orders 
WHERE customer_name = 'Іван Петренко' 
AND item_ids CONTAINS 123e4567-e89b-12d3-a456-426614174000;
```

**Примітка:** Замініть UUID на фактичне значення з вашої бази даних.

</details>

<details open>

<summary>Результат</summary>

```js
-- залиш пустим, я заповню
```

</details>

#### 9. Для замовника знайдіть замовлення за певний період часу і їх кількість

<details open>

<summary>Запит</summary>

```cql
-- Знайти замовлення за період
SELECT * FROM orders 
WHERE customer_name = 'Іван Петренко' 
AND order_date >= '2024-02-01' 
AND order_date <= '2024-03-31';
```

```cql
-- Підрахувати кількість замовлень за період
SELECT COUNT(*) FROM orders 
WHERE customer_name = 'Іван Петренко' 
AND order_date >= '2024-02-01' 
AND order_date <= '2024-03-31';
```

</details>

<details open>

<summary>Результат</summary>

```js
-- залиш пустим, я заповню
```

</details>

#### 10. Для кожного замовника визначте суму на яку були зроблені усі його замовлення

<details open>

<summary>Запит</summary>

```cql
SELECT customer_name, SUM(total_amount) as total_spent 
FROM orders 
WHERE customer_name = 'Іван Петренко';
```

```cql
SELECT customer_name, SUM(total_amount) as total_spent 
FROM orders 
WHERE customer_name = 'Марія Коваленко';
```

```cql
SELECT customer_name, SUM(total_amount) as total_spent 
FROM orders 
WHERE customer_name = 'Олександр Сидоренко';
```

**Примітка:** Cassandra не підтримує GROUP BY без partition key, тому потрібно виконувати окремий запит для кожного замовника.

</details>

<details open>

<summary>Результат</summary>

```js
-- залиш пустим, я заповню
```

</details>

#### 11. Для кожного замовника визначте замовлення з максимальною вартістю

<details open>

<summary>Запит</summary>

```cql
SELECT customer_name, MAX(total_amount) as max_order_amount 
FROM orders 
WHERE customer_name = 'Іван Петренко';
```

```cql
SELECT customer_name, MAX(total_amount) as max_order_amount 
FROM orders 
WHERE customer_name = 'Марія Коваленко';
```

```cql
SELECT customer_name, MAX(total_amount) as max_order_amount 
FROM orders 
WHERE customer_name = 'Олександр Сидоренко';
```

</details>

<details open>

<summary>Результат</summary>

```js
-- залиш пустим, я заповню
```

</details>

#### 12. Модифікуйте певне замовлення додавши / видаливши один або кілька товарів при цьому також змінюючи вартість замовлення

<details open>

<summary>Запит</summary>

```cql
-- Знайдемо конкретне замовлення для модифікації
SELECT * FROM orders WHERE customer_name = 'Іван Петренко' LIMIT 1;

-- Припустимо: order_date = '2024-01-15 10:30:00', order_id = 'xxx'
-- Додаємо новий товар до списку
UPDATE orders 
SET item_ids = item_ids + [uuid()], total_amount = 419.97 
WHERE customer_name = 'Іван Петренко' 
AND order_date = '2024-01-15 10:30:00' 
AND order_id = xxx;
```

```cql
-- Видаляємо товар зі списку (якщо знаємо конкретний UUID)
UPDATE orders 
SET item_ids = item_ids - [123e4567-e89b-12d3-a456-426614174000], total_amount = 219.99 
WHERE customer_name = 'Іван Петренко' 
AND order_date = '2024-01-15 10:30:00' 
AND order_id = xxx;
```

**Примітка:** Замініть UUID та дати на фактичні значення з вашої бази даних.

</details>

<details open>

<summary>Результат</summary>

```js
-- залиш пустим, я заповню
```

</details>

#### 13. Для кожного замовлення виведіть час коли його ціна була занесена в базу (SELECT WRITETIME)

<details open>

<summary>Запит</summary>

```cql
SELECT customer_name, order_date, order_id, total_amount, 
       WRITETIME(total_amount) as price_write_time 
FROM orders 
WHERE customer_name = 'Іван Петренко';
```

**Примітка:** WRITETIME повертає час в мікросекундах (timestamp). Для конвертації в читабельний формат можна використати: `WRITETIME(total_amount) / 1000` для мілісекунд.

</details>

<details open>

<summary>Результат</summary>

```js
-- залиш пустим, я заповню
```

</details>

#### 14. Створіть замовлення з певним часом життя (TTL), після якого воно видалиться

<details open>

<summary>Запит</summary>

```cql
-- Створюємо замовлення з TTL 3600 секунд (1 година)
INSERT INTO orders (customer_name, order_date, order_id, item_ids, total_amount, status)
VALUES ('Тестовий Користувач', toTimestamp(now()), uuid(), [uuid()], 99.99, 'temporary')
USING TTL 3600;
```

```cql
-- Перевірити TTL замовлення
SELECT customer_name, order_date, order_id, total_amount, TTL(total_amount) 
FROM orders 
WHERE customer_name = 'Тестовий Користувач';
```

**Примітка:** TTL вказується в секундах. Після закінчення TTL запис автоматично видалиться.

</details>

<details open>

<summary>Результат</summary>

```js
-- залиш пустим, я заповню
```

</details>

---

## Корисні команди

### Перевірка стану кластера

```bash
docker exec -it cassandra-node1 nodetool status
```

Вивід має показувати щось подібне:
```
Datacenter: DC1
===============
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address     Load       Tokens  Owns (effective)  Host ID                               Rack
UN  172.x.x.x   X.XX KiB   16      XX.X%             xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx  RACK1
UN  172.x.x.x   X.XX KiB   16      XX.X%             xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx  RACK1
UN  172.x.x.x   X.XX KiB   16      XX.X%             xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx  RACK1
```

### Troubleshooting

**Якщо кластер не стартує:**

1. Перевірте логи:
```bash
docker logs cassandra-node1
docker logs cassandra-node2
docker logs cassandra-node3
```

2. Переконайтеся, що у вас достатньо пам'яті (мінімум 2GB RAM для кластера)

3. Якщо ноди "зависли" у стані Starting, спробуйте перезапустити:
```bash
docker-compose restart
```

4. Для повного перезапуску з очищенням даних:
```bash
docker-compose down -v
docker-compose up -d
```

**Якщо cqlsh не підключається:**

```bash
# Зачекайте поки нода повністю запуститься
docker exec -it cassandra-node1 nodetool status

# Спробуйте підключитися знову
docker exec -it cassandra-node1 cqlsh
```

### Моніторинг кластера

```bash
# Інформація про кільця (token ranges)
docker exec -it cassandra-node1 nodetool ring

# Статистика по keyspace
docker exec -it cassandra-node1 nodetool tablestats shop

# Інформація про компакцію
docker exec -it cassandra-node1 nodetool compactionstats
```

### Зупинка кластера

```bash
docker-compose down
```

### Зупинка та видалення даних

```bash
docker-compose down -v
```

### Перегляд логів

```bash
docker logs cassandra-node1
docker logs cassandra-node2
docker logs cassandra-node3
```

### Підключення до різних нод

```bash
docker exec -it cassandra-node1 cqlsh
docker exec -it cassandra-node2 cqlsh cassandra-node2
docker exec -it cassandra-node3 cqlsh cassandra-node3
```

---

## Нові можливості Cassandra 5.0

### UUID v7 (опціонально)

Cassandra 5.0 підтримує UUID version 7, який включає timestamp:

```cql
-- Замість uuid() можна використовувати
INSERT INTO items (category, price, item_id, name, producer, properties)
VALUES ('electronics', 299.99, now(), 'Smartphone X1', 'TechCorp', {'color': 'black'});
```

### Покращена продуктивність

- Швидші операції читання завдяки оптимізації SSTable
- Покращена компакція даних
- Ефективніше використання пам'яті

### Storage Attached Index (SAI) - нова альтернатива SASI

У Cassandra 5.0 з'явилися покращені індекси SAI, які є більш ефективними:

```cql
-- Замість звичайного CREATE INDEX можна використовувати SAI
CREATE CUSTOM INDEX items_name_sai ON items (name) 
USING 'org.apache.cassandra.index.sai.StorageAttachedIndex';
```

**Примітка:** Для цієї лабораторної роботи достатньо використовувати стандартні індекси, але SAI може бути корисним для продакшн систем.

---

## Структура проекту

```
cassandra-lab/
├── docker-compose.yaml          # Конфігурація 3-нодового кластера Cassandra 5.0
├── README.md                    # Основна інструкція (цей файл)
├── QUICKSTART.md               # Швидкий старт для початківців
├── CASSANDRA_5_NOTES.md        # Детальна інформація про Cassandra 5.0
├── CHANGELOG.md                # Історія змін та міграція з 4.x
├── check-cluster.sh            # Скрипт для перевірки стану кластера
├── Makefile                    # Команди для управління кластером
├── init.cql                    # Скрипт автоматичної ініціалізації
└── .env.example                # Приклад конфігурації змінних середовища
```

### Опис файлів:

**docker-compose.yaml**
- Налаштування кластера з 3 нод
- Оптимізовані healthcheck для Cassandra 5.0
- Persistent volumes для збереження даних
- Налаштування портів та мережі

**README.md**
- Покрокові інструкції по налаштуванню
- Всі CQL запити для виконання завдання
- Шаблони для заповнення результатів

**QUICKSTART.md**
- Мінімальна інструкція для новачків
- 5 простих кроків до запуску
- Базові команди без деталей
- Швидкий troubleshooting

**CASSANDRA_5_NOTES.md**
- Основні відмінності від Cassandra 4.x
- Нові можливості (SAI, UUID v7)
- Типові проблеми та рішення
- Рекомендації по налаштуванню

**CHANGELOG.md**
- Історія змін проекту
- Детальна інформація про міграцію з Cassandra 4.x
- Breaking changes та нові фічі

**check-cluster.sh**
- Автоматична перевірка стану кластера
- Діагностика проблем
- Корисні команди для роботи з кластером

**Makefile**
- Команди для управління кластером
- Автоматизація типових операцій
- Швидкі alias для частих команд
- Використання: `make help` для списку команд

**init.cql**
- Автоматична ініціалізація keyspace та таблиць
- Створення всіх індексів
- Завантаження тестових даних
- Використання: `make init` або `cqlsh < init.cql`

**.env.example**
- Налаштування параметрів кластера
- Опції JVM та пам'яті
- Коментарі та рекомендації

---

## Швидкі команди через Makefile

Якщо ви використовуєте Makefile, доступні наступні команди:

```bash
make help           # Показати всі доступні команди
make start          # Запустити кластер з автоматичною перевіркою
make stop           # Зупинити кластер
make restart        # Перезапустити кластер
make status         # Показати статус кластера
make check          # Перевірити стан кластера
make cqlsh          # Підключитися до CQL shell
make init           # Ініціалізувати keyspace та таблиці
make logs           # Показати логи першої ноди
make logs-all       # Показати логи всіх нод
make ps             # Показати запущені контейнери
make clean          # Видалити кластер та дані
make info           # Показати інформацію про кластер
make stats          # Статистика використання ресурсів
make ring           # Інформація про token ring
make tablestats     # Статистика таблиць
```

Приклад використання:
```bash
# Запустити все одною командою
make start

# Підключитися до CQL
make cqlsh

# Ініціалізувати базу
make init

# Перевірити статус
make status
```

---

## Додаткова інформація

### Версії ПЗ
- **Apache Cassandra:** 5.0
- **Docker:** 20.10+
- **Docker Compose:** 2.0+

### Порти
- **Node 1:** 9042 (CQL), 7000 (inter-node)
- **Node 2:** 9043 (CQL)
- **Node 3:** 9044 (CQL)

### Keyspace та таблиці
- **Keyspace:** shop (SimpleStrategy, RF=3)
- **Таблиці:** items, orders

### Контакти та допомога
- [Apache Cassandra Documentation](https://cassandra.apache.org/doc/latest/)
- [Docker Hub - Cassandra](https://hub.docker.com/_/cassandra)
- [CQL Reference](https://cassandra.apache.org/doc/latest/cql/)

---

**Успіхів у виконанні лабораторної роботи! 🚀**
